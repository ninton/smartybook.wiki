こんにちは！レガシーなPHPアプリケーションやSmartyテンプレートの保守・改修に直面しているエンジニアの皆さん、日々のメンテナンスお疲れ様です。

今回は、**PHP 8のモダンな機能を取り入れてレガシーなルーティング処理を安全にリファクタリングする実践例**をご紹介します。

単に文法を新しくするだけでなく、HTTPプロトコルに則ったバリデーション（400/405）を組み込むことで、AIフレンドリーで堅牢なコードへ生まれ変わらせます。

---

## 1. 修正前のレガシーコード

まずは、よくあるレガシーなルーティング処理です。

```php
$requestMethod = strtoupper($_SERVER['REQUEST_METHOD']) === 'POST' ? 'POST' : 'GET';
$action = $_REQUEST['action'] ?? '';
if (!is_string($action)) {
    die();
}

switch ("$requestMethod.$action") {
    case 'GET.':
        form($META);
        break;
    case 'GET.form':
        form($META, $_SESSION[APPID]['form'] ?? []);
        break;
    case 'POST.confirm':
        confirm($META, $_POST);
        break;
    case 'POST.submit':
        submit($META, $_SESSION[APPID]['form'] ?? []);
        break;
    default:
        die();
}

```

### 課題

* `$requestMethod.$action` のように文字列を結合して `switch` で分岐させており、可読性が低い。
* `GET.` のようにアクションが空の場合の挙動が直感的ではない。
* 不正なメソッドやアクションが渡された際、適切なHTTPステータスコード（405 / 400）を返さず単に `die()` で終了している。

---

## 2. リファクタリング後のモダンコード

PHP 8の `match` 式を活用し、事前バリデーションを挟んだコードがこちらです。

```php
/**
 * ルーティングの定義
 * - GET, action=index (未設定含む): 新規フォーム
 * - GET, action=form: セッションから入力データを復元して入力フォーム
 * - POST, action=confirm: 確認画面
 * - POST, action=submit: 送信完了画面
 */
$httpMethod = strtoupper($_SERVER['REQUEST_METHOD'] ?? 'GET');

// 1. HTTPメソッドの取得とバリデーション（不正なメソッドは405）
if (!in_array($httpMethod, ['GET', 'POST'], true)) {
    header('HTTP/1.1 405 Method Not Allowed');
    header('Allow: GET, POST');
    die();
}

// 2. アクションの取得と正規化・単体バリデーション（不正なアクションは400）
$action = $_REQUEST['action'] ?? 'index';
if ($action === '') {
    $action = 'index';
}

$allowedActions = ['index', 'form', 'confirm', 'submit'];
if (!in_array($action, $allowedActions, true)) {
    header('HTTP/1.1 400 Bad Request');
    die();
}

// 3. 配列パターンマッチングによるルーティング（すでに個別バリデーション済み）
match ([$httpMethod, $action]) {
    ['GET', 'index'] => form($config, $META),
    ['GET', 'form'] => form($config, $META, $_SESSION[$appId]['form'] ?? []),
    ['POST', 'confirm'] => confirm($config, $META, $_POST),
    ['POST', 'submit'] => submit($config, $META, $_SESSION[$appId]['form'] ?? [], $_POST),
    default => die('Unexpected routing error')
};

```

---

## 3. リファクタリングのポイント解説

### ① `requestMethod` を AIフレンドリーな `httpMethod` へ変更

変数名をより一般的で命名規則に則った `httpMethod` に変更し、コードの意図を明確にしました。

### ② `switch` から `match` 式（配列パターンマッチ）への置き換え

PHP 8で導入された `match` 式を採用。`[$httpMethod, $action]` という配列として評価することで、昔ながらの文字列結合ハックを廃止し、安全で読みやすい分岐に改善しました。

### ③ アクションのデフォルト値を `index` に統一

「空文字＝デフォルト（index）」という暗黙の了解をコード上で明示し、曖昧さを排除しました。

### ④ HTTPメソッドのバリデーション（405 Method Not Allowed）

想定外のメソッド（PUTやDELETE等）でアクセスされた場合、適切なHTTPステータス `405` と `Allow` ヘッダーを返して正しく拒否します。

### ⑤ アクションのバリデーション（400 Bad Request）

ホワイトリスト (`$allowedActions`) を用意し、存在しないアクションが指定された場合は `400 Bad Request` を返します。

---

## まとめ：`switch` 文から `match` 式への移行で得られるメリット

今回のリファクタリングを通して、レガシーな `switch` 文から PHP 8の `match` 式へ移行することの価値が見えてきました。

それぞれの特徴を改めて比較し、なぜ `match` 式をおすすめするのかを整理します。

### `switch` 文の特徴

* **メリット**
   * **互換性の高さ**: PHP 7以前の古い環境でも動作する。
   * **フォールスルー**: `break` を書かずに複数の `case` で同じ処理を共有できる（使い方によってはメリットになる）。

* **デメリット**
   * **`break` の書き忘れリスク**: 書き忘れると意図しない処理が実行される（バグの温床）。
   * **緩やかな型比較（`==`）**: 暗黙の型変換により、予期せぬ型の一致が起きやすい。
   * （※配列を使った分岐も書けるものの）古いコードベースでは文字列結合などのアドホックな書き方が使われがち。

### `match` 式の特徴

* **メリット**
   * **厳格な型比較（`===`）**: 暗黙の型変換が行われないため、安全で堅牢。
   * **フォールスルーなし**: 自動的に `break` されるため、書き忘れによるバグがない。
   * **式として扱える**: 値を直接変数に代入できるため、コードが簡潔になる。

* **デメリット**
   * **動作環境の制限**: PHP 8以降が必須となるため、古いレガシー環境（PHP 7系以前）ではそのままでは導入できない。
   * 右側に「式」しか書けない: 複数の文や複雑な手続きをその場で連続して書きたい場合、そのままでは書けないため、IIFE（即時実行関数）にするか、処理を別関数に切り出す必要がある。

* **視点の転換（メリットの側面も）**
   * 「右側に「式」しか書けない」という制約があるからこそ「肥大化した処理を1つの枝に詰め込むのをやめ、小さな関数やクリーンなロジックに分割せざるを得なくなる」という意味では、関数型プログラニング的な設計への良い強制力（メリット）とも捉えられます。

### 結論：PHP 8環境なら、迷わず `match` 式を選ぼう

古いコードベースでは「動いているから触らないでおこう」となりがちですが、PHP 8へアップグレードされている（あるいはこれからしていく）環境であれば、**選べるなら迷わず `match` 式を使うべき**です。

`match` 式を導入することで、コードの安全性とAIフレンドリーな可読性が劇的に向上し、今後の保守・改修コストを大きく減らすことができます。レガシーコードの近代化の第一歩として、ぜひ取り入れてみてください！

---
## 参考ファイル

- https://github.com/ninton/smartybook/blob/0f96a3c043427188b7ffb742b2012b1618668236/smartybook/chapter4_7/index.php#L173-L207


