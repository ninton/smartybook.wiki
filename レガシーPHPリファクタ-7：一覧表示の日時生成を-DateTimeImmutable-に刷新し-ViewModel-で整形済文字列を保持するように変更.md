レガシーPHPのコードをモダンで安全な設計にリファクタリングする過程を、ブログ記事風に整理しました。

---

## 【レガシーPHPリファクタ】一覧表示の日時生成を DateTimeImmutable に刷新し ViewModel で整形済文字列を保持するように変更

こんにちは！今回は、レガシーPHPアプリケーションの一覧表示画面（`02_03.php`）における**日時表示処理のリファクタリング**についてお届けします。

従来のコードでは、HTMLテンプレートのなかで直接 `date()` 関数を呼び出して日時を生成していました。これを、**データ準備フェーズで `DateTimeImmutable` を使って安全にフォーマットし、ViewModel（配列）側で保持する構成**へと刷新しました。

学習や教材としてのポイントも交えて、具体的な変更内容と設計の意図を解説します。

---

## 1. 変更内容のまとめ

今回のリファクタリングの主なポイントは以下の3点です。

1. **日時の整形ロジックの移動**
* ビュー（HTML）側での `date()` 呼び出しを廃止し、データ準備層（PHP）で事前にフォーマット済み文字列を用意するようにしました。
* ビュー側では、生成された `$item['createdAtFormatted']` をエスケープして出力するだけのシンプルな記述にしています。


2. **`DateTimeImmutable` および `DateTimeZone` の採用**
* サーバーや `php.ini` のタイムゾーン設定への依存を排除するため、`Asia/Tokyo` を明示的に指定して日時オブジェクトを生成しています。


3. **CSVループ処理内での型キャストの明確化**
* CSVから取得したタイムスタンプ値（文字列）を `(int)` に確実にキャストして `setTimestamp()` に渡すように改善しました。



---

## 2. 修正前後のコード比較

### 修正前

ビューの中で `date()` を直接呼び出し、環境のタイムゾーン設定に依存していました。

```php
// 対象カテゴリの記事データを抽出
$items = [];
if (($fileHandle = fopen($csvFilePath, 'r')) !== false) {
    while (($arr = fgetcsv($fileHandle, 5000, escape: '')) !== false) {
        if ($selectedCategory === $arr[1]) {
            $items[] = [
                'id'        => $arr[0],
                'title'     => $arr[2],
                'body'      => $arr[3],
                'createdAt' => (int)$arr[4],
                'imagePath' => $arr[5],
            ];
        }
    }
}

// 描画部分（View）
foreach ($items as $item):
?>
    記事ID：<?php echo htmlspecialchars($item['id'], ENT_QUOTES, 'UTF-8'); ?><br>
    <h2><?php echo htmlspecialchars($item['title'], ENT_QUOTES, 'UTF-8'); ?></h2>
    <?php echo htmlspecialchars($item['body'], ENT_QUOTES, 'UTF-8'); ?><br>
    <?php echo date('Y-m-d H:i:s', $item['createdAt']); ?><br>
    <img src="<?php echo htmlspecialchars($item['imagePath'], ENT_QUOTES, 'UTF-8'); ?>" alt=""><br>
    <hr>
<?php endforeach; ?>

```

### 修正後

データ準備フェーズで `DateTimeImmutable` を使用し、フォーマット済みの文字列を ViewModel に持たせています。

```php
// タイムゾーンの明示設定
$timezone = new DateTimeZone('Asia/Tokyo');

// 対象カテゴリの記事データを抽出
$items = [];
if (($fileHandle = fopen($csvFilePath, 'r')) !== false) {
    while (($arr = fgetcsv($fileHandle, 5000, escape: '')) !== false) {
        // UNIXタイムスタンプから DateTimeImmutable を生成し、JSTで整形
        $createdAt = (new DateTimeImmutable())
            ->setTimezone($timezone)
            ->setTimestamp((int)$arr[4]);

        if ($selectedCategory === $arr[1]) {
            $items[] = [
                'id'                 => $arr[0],
                'title'              => $arr[2],
                'body'               => $arr[3],
                'createdAtFormatted' => $createdAt->format('Y-m-d H:i:s'),
                'imagePath'          => $arr[5],
            ];
        }
    }
}

// 描画部分（View）
foreach ($items as $item):
?>
    記事ID：<?php echo htmlspecialchars($item['id'], ENT_QUOTES, 'UTF-8'); ?><br>
    <h2><?php echo htmlspecialchars($item['title'], ENT_QUOTES, 'UTF-8'); ?></h2>
    <?php echo htmlspecialchars($item['body'], ENT_QUOTES, 'UTF-8'); ?><br>
    <?php echo htmlspecialchars($item['createdAtFormatted'], ENT_QUOTES, 'UTF-8'); ?><br>
    <img src="<?php echo htmlspecialchars($item['imagePath'], ENT_QUOTES, 'UTF-8'); ?>" alt=""><br>
    <hr>
<?php endforeach; ?>

```

---

## 3. なぜこの変更が必要なのか？（学習・設計のポイント）

### ① なぜ `date()` から変えるべきか？

`date()` や `strtotime()` などの従来型関数は、サーバーのデフォルトタイムゾーン設定（`php.ini` など）に暗黙的に依存します。そのため、ローカル環境、Docker環境、本番サーバー、CI/CD環境などで設定が異なっていた場合に、**「時間がずれる」「テスト結果が変わってしまう」といった予期せぬバグ**を生みやすくなります。

### ② なぜ `DateTimeImmutable` なのか？

標準の `DateTime` クラスはミュータブル（破壊的変更あり）なため、メソッドチェーンや関数の引数で渡した際に、意図せず元の値が書き換わってしまうリスクがあります。
`DateTimeImmutable` をデフォルトで採用することで、オブジェクトの状態が勝手に変わらない安全な設計（イミュータブル）を担保できます。

> 💡 **PHP界隈の日時におけるデファクトスタンダード**
> 実務やモダンなフレームワーク（Laravelなど）では、日時操作のライブラリとして **Carbon** がよく使われます。Carbonは `DateTime` を拡張したライブラリで、より直感的なメソッドチェーンや日本語ロケールの処理などが簡単に扱えます。基本的な概念（イミュータブル性やタイムゾーンの意識）は今回の `DateTimeImmutable` と同じなので、まずは標準機能から押さえておくのがおすすめです！

---

## 4. 別のアプローチについての考察

設計を進める中で、「日時のフォーマットをどこで行うべきか」については、いくつかのアプローチが考えられます。それぞれのメリット・デメリットを整理してみました。

### 別の方法1：View に `DateTimeImmutable` インスタンスを渡す

```php
// 配列にはインスタンスをそのまま持たせる
'createdAt' => $createdAt,

```

```php
<!-- View側で format を呼び出す -->
<?php echo htmlspecialchars($item['createdAt']->format('Y-m-d H:i:s'), ENT_QUOTES, 'UTF-8'); ?><br>

```

* **メリット**: View側で表示形式（フォーマット）を自由に変更できる柔軟性がある。
* **デメリット**: 「どのように日時を文字列にするか」という**フォーマットのドメイン知識がViewに漏れてしまう**。

### 別の方法2：DDDで推奨される値オブジェクト（Value Object）の活用

ドメイン駆動設計（DDD）の文脈で、専用のクラス（例: `CreatedAt` クラス）を用意するという方法です。

```php
'createdAt' => new CreatedAt((int)$arr[4], $timezone),

```

```php
<?php echo htmlspecialchars($item['createdAt']->format(), ENT_QUOTES, 'UTF-8'); ?><br>

```

1. ドメインオブジェクトに format() を持たせる場合
   - 懸念される点: ご指摘の通り、Y-m-d H:i:s のような「画面表示用のフォーマット形式」という知識は本来プレゼンテーション層（View）のものです。これがドメイン層（CreatedAtクラス）に漏れ出してしまうと、例えば「API用にはISO-8601で返し、画面用には別の形式で表示したい」といった要件が出てきたときにドメイン側が汚染される原因になります。

   - 一般的なアプローチ: ドメインオブジェクトは生の値やタイムスタンプ、あるいはドメイン固有の意味を持つメソッド（例: isAfter() など）だけを提供し、具体的なUI向け文字列への変換は Presenter層 や ViewModel変換クラス に任せるのがクリーンな分離とされています。

2. View専用の VO を用意する場合
   - 懸念される点: 単に DateTimeImmutable のラッパーとして format() しか持たないクラスを View のために量産すると、「ただのボイラープレート（冗長なコード）が増えただけで、恩恵がほとんどない」という本末転倒な状態になってしまいます。

### 今回の選択

「PHP側であらかじめフォーマット済みの文字列（ViewModel）を作成し、View側はただ文字列を受け取ってエスケープして表示するだけ」というアプローチは、小規模〜中規模のスクリプトにおいて、以下のメリットを最もスマートに両立でると考えました。

   - View 側はロジック（format() の呼び出し）から完全に解放され、純粋にエスケープして出力するだけに集中できる。

   - 大げさな専用クラスを作らずに済むため、コードの可読性とメンテンス性が保たれる。

---

「日時の表示」という、誰もが書くような小さな処理。そこにこだわる理由は、私たちが書くコードが**「未来の読み手へのメッセージ（コミュニケーション）」**だからです。

ビジネスロジックとプレゼンテーションの境界線を引き、どこに何の責務を持たせるのかを意識する。その積み重ねが、変化に強く、長く愛されるアプリケーションを支えてくれます。

保守性の高いコードとは、きれいに整頓されただけのコードではなく、チーム全員が未来への不安なく読み解けるコードなのだと思います。

---

### 参考PR

- 参考PR https://github.com/ninton/smartybook/pull/740

