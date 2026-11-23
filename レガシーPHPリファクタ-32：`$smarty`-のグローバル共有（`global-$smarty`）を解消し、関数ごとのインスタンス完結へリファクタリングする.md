『速習Webテクニック Smarty動的Webサイト構築入門』（2008年出版）のサンプルコードリポジトリで、気になっていたコードの改善を行いました。

今回は、複数ファイルにまたがって `$smarty` インスタンスをグローバル共有していた設計を改め、「各コンテキスト（関数）内で独立したSmartyインスタンスを生成・完結させる」方針へのリファクタリングの記録です。

---

## 1. 修正前コードの構造と問題点

5.5章の管理画面 (`admin.php`) と初期化スクリプト (`ini.php`) では、次のようなコードになっていました。

### 修正前の `admin.php`

```php
<?php

use App\Smarty\AppSmarty as Smarty;
use Lib\PearStub\AuthStub as Auth;

require_once dirname(__DIR__, 2) . '/bootstrap/app.php';
require_once __DIR__ . '/ini.php';
require_once __DIR__ . '/plugins/function.login_form.php';

$smarty = new Smarty();
$smarty->registerPlugin('function', 'login_form', smarty_function_login_form(...));

$smarty->assign('siteName', $siteName);
// ... 各種アサイン ...

// 認証開始
$oAuth->start();
if ($oAuth->getAuth()) {
    $smarty->display('pages/chapter5_5/admin.tpl');
}

```

### 修正前の `ini.php`（抜粋）

```php
// 認証方法を決定
$oAuth = new Auth('Array', $params, 'displayLogin');

// 認証時に実行するコールバック関数
function displayLogin(string $username, int $status): void
{
    $self = $_SERVER['PHP_SELF'];
    global $smarty; // ★ admin.php で生成されたインスタンスをグローバル参照

    $errmsg = ($status == -3) ? 'ユーザー名もしくはパスワードが違います' : '';

    $smarty->assign('self', $self);
    $smarty->assign('username', $username);
    $smarty->assign('errormsg', $errmsg);

    $smarty->display('pages/chapter5_5/login.tpl');
}

```

### ここに潜んでいた問題

1. **`global $smarty` による暗黙的な結合**
`admin.php` で生成したインスタンスを、認証失敗時に呼ばれる `ini.php` 内の関数 `displayLogin()` が `global` 経由で依存していました。ファイル間の依存関係の方向がねじれ、コードの追跡が非常に難しくなっていました。
2. **使われていないプラグインの登録**
`admin.php` でカスタムプラグイン `login_form` を登録していましたが、肝心の `admin.tpl` では使用されておらず、実際に使われるのはログイン画面（`login.tpl`）側でした。

---

## 2. なぜ当時、このような実装になったのか？（背景）

2008年の執筆当時、このようなコードを書いた背景には、次のような「当時の懸念」がありました。

* **「1リクエスト＝1インスタンス」の制約という思い込み**
Smartyは単なるテンプレートエンジンに留まらず、プラグインや設定、アサイン状態を抱える「準フレームワーク的巨大インスタンス」のように感じられていました。そのため、「何回も `new Smarty()` を呼ぶとパフォーマンスが悪くなるのではないか」「プラグインの多重登録や意図しない汚染が起きるのではないか」という懸念がありました。
* **入門書としての配慮の裏返し**
「変な書き方（アンチパターン）を読者に真似させてはいけない」という意識が働き、「1リクエスト＝複数インスタンス」を避けました。結果として `global $smarty` という、PHPのアンチパターンで実装していました。

---

## 3. リファクタリングの方針

今回のリファクタリングでは、認証失敗時の仕様（リダイレクトを行わない）は維持しつつ、設計をモダンな基準へと改めました。

* **インスタンスの局所化（カプセル化）**
`global $smarty` を廃止し、`admin.php` と `displayLogin()` 関数それぞれで必要に応じた `new Smarty()` を行う形に変更しました。現代のハードウェアやPHPのパフォーマンスにおいて、軽量なビューインスタンスを1回余分に生成することのデメリットよりも、「スコープが明確で、グローバル汚染のないコード」のメリットの方が圧倒的に大きいためです。
* **責務の適切な配置**
ログイン画面専用のプラグイン登録（`login_form`）は、実際に利用する `displayLogin()` 関数側へと移動させました。

---

## 4. 修正後コード

### 修正後の `admin.php`

```php
<?php

use App\Smarty\AppSmarty as Smarty;
use Lib\PearStub\AuthStub as Auth;

require_once dirname(__DIR__, 2) . '/bootstrap/app.php';
require_once __DIR__ . '/ini.php';

// 認証開始
$oAuth->start();
if (!$oAuth->getAuth()) {
    // 認証失敗時は ini.php 側のコールバックが処理するためここでは終了
    return;
}

$smarty = new Smarty();
$smarty->assign('siteName', $siteName);
$smarty->assign('home', $home);
$smarty->assign('admin', $admin);
$smarty->assign('categories', $categories);
$smarty->display('pages/chapter5_5/admin.tpl');

```

### 修正後の `ini.php`（抜粋）

```php
// 認証方法を決定
$oAuth = new Auth('Array', $params, 'displayLogin');

// 認証時に実行する関数
function displayLogin(string $username, int $status): void
{
    global $siteName, $admin, $home;

    $self = $_SERVER['PHP_SELF'];
    $errmsg = ($status == -3) ? 'ユーザー名もしくはパスワードが違います' : '';

    // 関数内でインスタンスを完結させる
    $smarty = new Smarty();
    $smarty->registerPlugin('function', 'login_form', smarty_function_login_form(...));
    $smarty->assign('siteName', $siteName);
    $smarty->assign('admin', $admin);
    $smarty->assign('home', $home);
    $smarty->assign('self', $self);
    $smarty->assign('username', $username);
    $smarty->assign('errormsg', $errmsg);

    $smarty->display('pages/chapter5_5/login.tpl');
}

```

---

## 5. 今回のリファクタを通じた感想

今回の箇所は、既存コードの意図とグローバルな依存関係が入り組んでおり、コードを理解するのに何度も読み返す必要がありました。

ここでふと思ったのが、「人間が既存コードを読むのが難しいということは、AIがコードベース全体をコンテキストとして理解するのも難しいのではないか」ということです。

「既存コードを読むのが面倒だから、丸ごとAIに書き直させよう」というアプローチもよく耳にしますが、人間がコードの意図を把握しきれない状態でAIに丸投げすると、予期せぬバグや仕様漏れを見落とすリスクが高まります。

まずは「人間が読める程度に構造を整理・改善し、小さなリファクタを重ねる」ことの重要性を改めて実感した一件でした。

---

## 参考PR

- https://github.com/ninton/smartybook/pull/417

