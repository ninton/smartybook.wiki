2007年執筆『Smarty動的Webサイト構築入門』のサンプルコードリポジトリ（[ninton/smartybook PR #822](https://github.com/ninton/smartybook/pull/822)）をもとに、Smartyの `escape` 修飾子に関する整理とまとめです。

3章の 03_09 のリファクタリングでは、**出力文脈に応じたサンプルデータの用意**と、**テンプレート側への挙動・用途・実装参照（`EscapeModifierCompiler.php`）の明文化**を行い、現代のWeb開発の視点でも判断しやすい形に整えました。

Smarty修飾子は種類が多くあり、出力イメージはわかっていても、用途を理解していないものもあるので、実務に役立つように整理しました。また、`html` と `htmlall` の違い、`url` と `urlpathinfo` の違いを調べました。

---

## 1. リファクタリングのポイント

### PHP側（`smartybook/chapter3/03_09.php`）の整理

* **用途ごとの入力変数を分離**：HTMLエスケープ向け（`$text`）、クエリ文字列向け（`$keyword`）、URLパス向け（`$fileName`）、および用途が限定的な修飾子向け（`$email`、`$quoteText`、`$jsText`、`$hexText`）に分け、各修飾子の狙いを明確にしました。
* **`SmartyFactory::create()` の利用**：テンプレートエンジンの初期化や設定をファクトリ経由に統一し、サンプルコードとしての見通しを良くしています。

```php
<?php

use App\Smarty\SmartyFactory;

require_once dirname(__DIR__, 2) . '/bootstrap/app.php';

/**
 * @see https://smarty-php.github.io/smarty/stable/designers/language-modifiers/language-modifier-escape/
 */

// escape:html, escape:htmlall 用
$text = 'A & B <tag> "quote" \'single\' café © 日本語';
// escape:url 用
$keyword = 'PHP Smarty';
// escape:urlpathinfo 用
$fileName = 'sample report.pdf';

// その他の修飾子の用途は限定的
// escape:mail, escape:quotes, escape:javascript, escape:hex, escape:hexentity 用
$email = 'user@example.com';
$quoteText = "It's a \"test\"";
$jsText = "Line1\nLine2 'quote' </script>";
$hexText = 'AB';

// テンプレートエンジン初期化・変数アサイン・描画
$smarty = SmartyFactory::create();
$smarty->assign('text', $text);
$smarty->assign('keyword', $keyword);
$smarty->assign('fileName', $fileName);
$smarty->assign('email', $email);
$smarty->assign('quoteText', $quoteText);
$smarty->assign('jsText', $jsText);
$smarty->assign('hexText', $hexText);
$smarty->display('pages/chapter3/03_09.tpl');

```

### テンプレート側（`templates/pages/chapter3/03_09.tpl`）の整理

* **Smartyコメント（`{* ... *}`）で仕様と注意点を併記**：画面描画には影響しないコメントブロックに、「何が変換されるか」「どの文脈で使うべきか」「現代的な代替案・注意点」を記述しました。
* **普段使いと限定的用途の区切り**：`<hr>` やコメントで整理し、日常的に使う修飾子と、レガシー互換や特定用途向けの修飾子を区別しやすくしています。

```smarty
オリジナル：{$text}<br>

{*
- html: <&>"'はエンティティ化、café・©・日本語はそのまま
- 主な用途: HTMLエスケープ
- 出力イメージ: htmlspecialchars
- @see https://github.com/smarty-php/smarty/blob/37cf86ab808ece0551c2bec285e7162c9a236f31/src/Compile/Modifier/EscapeModifierCompiler.php#L26-L33
 *}
パラメータなし：{$text|escape}<br>
html：{$text|escape:"html"}<br>

{*
- htmlall: <&>"'に加えて café(é) や © などもHTMLエンティティ化
- 主な用途: 文字コードや出力仕様の都合で、記号・アクセント文字までエンティティ化したいとき
- 使い分け: 通常は html（または escape_html = true）で十分。文字コード不整合や出力肥大化を避けるため、明確な理由がない限り htmlall は使わない
- 出力イメージ: htmlentities
- @see https://github.com/smarty-php/smarty/blob/37cf86ab808ece0551c2bec285e7162c9a236f31/src/Compile/Modifier/EscapeModifierCompiler.php#L35-L39
 *}
htmlall：{$text|escape:"htmlall"}<br>

<hr>

{*
- url: 半角スペースは %20 に変換
- 主な用途: クエリパラメータ
- 出力イメージ: rawurlencode
- @see https://github.com/smarty-php/smarty/blob/37cf86ab808ece0551c2bec285e7162c9a236f31/src/Compile/Modifier/EscapeModifierCompiler.php#L41-L43
 *}
url：<a href="/search?q={$keyword|escape:"url"}">{$keyword|escape:"html"}</a><br>

{*
- urlpathinfo: 半角スペースは %20 に変換
- 主な用途: URLパスセグメント
- 出力イメージ: rawurlencode後に `%2F` を `/` に戻す
- @see https://github.com/smarty-php/smarty/blob/37cf86ab808ece0551c2bec285e7162c9a236f31/src/Compile/Modifier/EscapeModifierCompiler.php#L44-L46
 *}
urlpathinfo：<a href="/files/{$fileName|escape:"urlpathinfo"}">{$fileName|escape:"html"}</a><br>

<hr>
{* 以下、実際の利用場面は限定的 *}

{*
- mail: @ や . を [AT] / [DOT] などに置換して簡易難読化
- 主な用途: メールアドレスの簡易難読化
- 出力イメージ: user [AT] example [DOT] com になり、そのまま mailto: 等には使いにくい形式
 *}
mail：{$email|escape:"mail"}<br>

{*
- quotes: クォーテーション文字中心の簡易エスケープ（改行などは対象外）
- 主な用途: クォート文字の簡易エスケープ
- 出力イメージ: クォート崩れは抑えられるが、改行や制御文字を含むJS文字列には不向き
 *}
quotes：{$quoteText|escape:"quotes"}<br>

{*
- javascript: JS文字列リテラル向けにクォート・改行・記号などをエスケープ
- 主な用途: JS文字列リテラルへの安全な埋め込み
- 出力イメージ: \n や ' や </script> による構文破壊を防ぎつつJS文字列へ渡せる（構造化データは json_encode も検討）
- 現在は、HTMLタグのデータ属性にjson_encode化して埋め込むか、API経由で渡すほうが主流です
 *}
javascript：<script>const jsText = '{$jsText|escape:"javascript"}';</script><br>

{*
- hex: 文字を16進数文字列に変換
- 主な用途: 文字列の16進数化（用途は限定的）
- 出力イメージ: `%41%42` のような16進文字列の並びになる（そのまま表示すると16進数が見える）
- JSまたは受け取った側で 16進数をデコード／パースすることを想定している（実際の利用場面はかなり限定的）
 *}
hex：{$hexText|escape:"hex"}<br>

{*
- hexentity: 文字列を16進数値文字参照（&#x...;）に変換する修飾子。
- 主な用途: メールアドレス等の難読化・エンティティ化。
- 出力イメージ: &#x41; のような16進数値文字参照になる
- XSS対策としての成立条件・文脈依存性（hrefのjavascript:やJS文脈など）は escape:"html" と同じ。
- 通常のHTMLエスケープ目的では escape:"html"（または escape_html = true）を使う。
 *}
hexentity：{$email|escape:"hexentity"}<br>

```

---

## 2. 出力結果の確認（ブラウザ表示・HTMLソース）

### ブラウザ上の見た目

```text
オリジナル：A & B "quote" 'single' café © 日本語
パラメータなし：A & B <tag> "quote" 'single' café © 日本語
html：A & B <tag> "quote" 'single' café © 日本語
htmlall：A & B <tag> "quote" 'single' café © 日本語
url：PHP Smarty
urlpathinfo：sample report.pdf
mail：user [AT] example [DOT] com
quotes：It\'s a "test"
javascript：
hex：%41%42
hexentity：A&B

```

### 生成されるHTMLソース

```html
オリジナル：A & B <tag> "quote" 'single' café © 日本語<br>
パラメータなし：A &amp; B &lt;tag&gt; &quot;quote&quot; &#039;single&#039; café © 日本語<br>
html：A &amp; B &lt;tag&gt; &quot;quote&quot; &#039;single&#039; café © 日本語<br>
htmlall：A &amp; B &lt;tag&gt; &quot;quote&quot; &#039;single&#039; caf&eacute; &copy; 日本語<br>
<hr>
url：<a href="/search?q=PHP%20Smarty">PHP Smarty</a><br>
urlpathinfo：<a href="/files/sample%20report.pdf">sample report.pdf</a><br>
<hr>

mail：user [AT] example [DOT] com<br>

quotes：It\'s a "test"<br>

javascript：<script>const jsText = 'Line1\nLine2 \'quote\' <\/script>';</script><br>

hex：%41%42<br>

hexentity：&#x41;&#x26;&#x42;<br>

```

---

## 3. `escape` 修飾子の主な違いと使い分け

### `html` と `htmlall` の違い

* **`escape` / `escape:"html"`（`htmlspecialchars` 相当）**：`<`、`>`、`&`、`"`、`'` などの主要特殊文字をHTMLエンティティ化し、`café`、`©`、日本語はそのまま残します。通常のHTML出力や属性値のエスケープでは第一候補になります。
* **`escape:"htmlall"`（`htmlentities` 相当）**：`html` に加えて、アクセント付き文字（`é` → `&eacute;`）や特殊記号（`©` → `&copy;`）なども名前付きエンティティに変換します。出力が肥大化しやすく、文字コードや出力仕様の明確な理由がない限り `html`（または `escape_html = true`）で十分です。

### `url` と `urlpathinfo` の違い

* **`escape:"url"`（`rawurlencode` 相当）**：主にURLのクエリパラメータ（`?q=...`）向けに値をエンコードします。半角スペースは `%20` に変換されます。
* **`escape:"urlpathinfo"`**：主にURLのパスセグメント（`/files/...`）向けに値をエンコードし、`rawurlencode` 相当の処理後に `%2F` を `/` に戻します。半角スペースは `%20` に変換されます。
* どちらもURLスキーム（`javascript:` など）の安全性やHTML属性の囲みには別途注意が必要です。

### 用途が限定的な修飾子（`mail` / `quotes` / `javascript` / `hex` / `hexentity`）

* **`escape:"mail"`**：`@` や `.` を `[AT]` / `[DOT]` などに置換する簡易難読化向けで、そのまま `mailto:` 等には使いにくい形式になります。
* **`escape:"quotes"`**：クォーテーション文字中心の簡易エスケープであり、改行や制御文字を含むJS文字列には不向きです。
* **`escape:"javascript"`**：クォート・改行・バックスラッシュ・`</script>` などをJS文字列リテラル向けにエスケープします。現代的な実装では `data-*` 属性に `json_encode` した値を渡す形やAPI経由も検討されます。
* **`escape:"hex"`**：文字を16進数文字列（例：`%41%42`）に変換するもので、受け取り側やJSでのデコード前提となり利用場面はかなり限定的です。
* **`escape:"hexentity"`**：16進数値文字参照（`&#x41;` など）に変換するもので、難読化・エンティティ化向けです。XSS対策としての文脈依存性は `escape:"html"` と同じです。

---

## 4. Smarty 3 の `$escape_html` とエスケープ制御（Smarty 2・Blade・Twig との比較）

`escape` 修飾子をテンプレートごとに設定していると、凡ミスで書き忘れてしまい、XSS脆弱性の原因になりやすくなります。
そのため、デフォルトでHTMLエスケープを効かせる仕組みと、**意図的にエスケープを無効化する構文**を理解しておくことが重要です。

### Smarty 2 と Smarty 3 の違い

* **Smarty 2（`$default_modifiers` + `smarty:nodefaults`）**：全変数に暗黙の修飾子を適用する `$default_modifiers` に `escape:"html"`（または `"htmlall"`）を指定してデフォルトエスケープを実現していました。個別に無効化する際は **`smarty:nodefaults`** 修飾子を付けます。
* **Smarty 3（`$escape_html = true` + `nofilter`）**：コンパイル時のオプションとして **`$escape_html = true`** を用意し、デフォルトのHTMLエスケープをスマートに扱えるようになりました。個別に無効化する際は、修飾子ではなくタグの属性・フラグとして **`nofilter`** を指定します。

> **補足（コンパイル時オプションの注意）**：`$escape_html` はコンパイル時の挙動に影響するため、設定を変更した際はテンプレートの再コンパイル（コンパイル済みキャッシュのクリアや更新）を確実に行う必要があります。

---

### Smarty 3 の `$escape_html` と `nofilter` の例

```php
<?php
// Smarty 3 初期化例
$smarty = new Smarty();
$smarty->escape_html = true; // 変数出力をデフォルトでHTMLエスケープ

$smarty->assign('plainText', '<script>alert("xss")</script> & A');
$smarty->assign('trustedHtml', '<strong>太字テキスト</strong>');
$smarty->assign('rawValue', 'A & B');

```

```smarty
{* $escape_html = true の場合：そのまま書くと自動でHTMLエスケープされる *}
通常出力：{$plainText}

{* 個別にエスケープを無効化したい場合は nofilter を指定 *}
HTMLとして出力：{$trustedHtml nofilter}

{* 修飾子と組み合わせる場合も nofilter を末尾に指定 *}
加工＋非エスケープ：{$rawValue|upper nofilter}

{* 参考：Smarty 2 時代の書き方（$default_modifiers 利用時） *}
{* {$trustedHtml|smarty:nodefaults} *}

```

`nofilter` を付ける箇所は、**信頼できるHTML（サニタイズ済み、またはシステム側で生成した安全なマークアップ）に限る**のが鉄則です。

---

### Blade や Twig との比較例

現代のテンプレートエンジンでは、「**デフォルトでエスケープあり、生出力は明示的な構文で行う**」という設計が主流です。Smarty 3 の `$escape_html = true` ＋ `nofilter` は、この考え方に近づけるための仕組みと言えます。

| テンプレートエンジン | デフォルト出力（エスケープあり） | エスケープ無効化（生HTML出力） |
| --- | --- | --- |
| **Smarty 3**（`$escape_html = true`） | `{$var}` | `{$var nofilter}` |
| **Laravel Blade** | `{{ $var }}` | `{!! $var !!}` |
| **Twig** | `{{ var }}` | `{{ var|raw }}` |

```blade
{{-- Blade の例 --}}
通常出力：{{ $plainText }}
HTMLとして出力：{!! $trustedHtml !!}

```

```twig
{# Twig の例 #}
通常出力：{{ plainText }}
HTMLとして出力：{{ trustedHtml|raw }}

```

レガシーなSmartyコードの改修では、いきなり全テンプレートの挙動を変えると既存画面の表示崩れや二重エスケープが起きることもあるため、まずは現状の `escape` 使われ方を把握しつつ、段階的に安全側へ寄せていく進め方が現実的です。「`$escape_html = true` 化」の実践例は別記事で説明したいと思います。

---

## まとめ

* Smarty修飾子は種類が多くありますが、普段使いは **`html`、`url`、`urlpathinfo` の3つだけ**、ということに整理できたのが収穫でした。
* 出力文脈に合わせて使い分けつつ、デフォルトエスケープと `nofilter` の位置づけを押さえておくことで、レガシーテンプレートの保守や改修を安全に進めやすくなります。
