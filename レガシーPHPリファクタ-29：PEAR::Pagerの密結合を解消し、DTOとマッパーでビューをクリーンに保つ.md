2007年に執筆した『Smarty動的Webサイト構築入門』のサンプルコードリポジトリのメンテナンスを行っています。本連載では、レガシーなPHPとSmartyで書かれたコードを、現代的なPHPの設計思想や機能を使ってどのようにリファクタリングしていくかを実践形式で紹介しています。

今回は、ページネーションライブラリとして広く使われていた **PEAR::Pager** のテンプレートおよびコントローラー周りのリファクタリングを取り上げます。

---

## 4.6章 スクリーンショット

[画面のプレビュー](https://www.ninton.co.jp/wordpress/wp-content/uploads/2026/11/Screenshot-From-2026-11-06-17-27-29.png)

---

## 修正前の状態と課題

修正前は、テンプレートやコントローラーで PEAR::Pager の固有メソッドや動的プロパティに強く依存していました。

### 修正前のテンプレート (`index.tpl`)

```html
全{$Pager->numItems()}件中 {$Pager->ExOffsetFrom}件目～{$Pager->ExOffsetTo}件目 | 
全{$Pager->numPages()}ページ中 {$Pager->getCurrentPageID()}ページ目 | 
表示件数{$Pager->getPerPageSelectBox(1, 20, 1, true, $perpage_params)}

{if not $Pager->isFirstPage()}
<a href="{$Pager->ExFirstPageLink}">&lt;&lt;先頭へ</a>
{else}
&lt;&lt;先頭へ
{/if}

{if $Pager->getPreviousPageID()}
<a href="{$Pager->ExPreviousPageLink}">&lt;前へ</a>
{else}
&lt;前へ
{/if}

{$Pager->getPageSelectBox($popup_params)}
{$Pager->ExLinks}

{if $Pager->getNextPageID()}
<a href="{$Pager->ExNextPageLink}">次へ&gt;</a>
{else}
次へ&gt;
{/if}

{if not $Pager->isLastPage()}
<a href="{$Pager->ExLastPageLink}">最後へ&gt;&gt;</a>
{else}
最後へ&gt;&gt;
{/if}

{$Pager->getCurrentPageID()}/{$Pager->numPages()}ページ

```

- https://github.com/ninton/smartybook/blob/493da7923edce0d6653e53f263bdc8f75b6c815c/smartybook/chapter4_6/templates/index.tpl#L24-L26
- https://github.com/ninton/smartybook/blob/493da7923edce0d6653e53f263bdc8f75b6c815c/smartybook/chapter4_6/templates/index.tpl#L56-L84

### 修正前のコントローラー (`index.php`)

```php
$pager = Pager::factory($params);

// Pagerクラスにプロパティを追加する
$pager->ExOffsetFrom   = $from;
$pager->ExOffsetTo     = $to;
$links = $pager->getLinks();
$pager->ExLinks = $links['pages'];
$pager->ExFirstPageLink    = '';
$pager->ExLastPageLink     = '';
$pager->ExPreviousPageLink = '';
$pager->ExNextPageLink     = '';

if (preg_match('/href="(.*?)"/', $links['first'], $matches)) {
    $pager->ExFirstPageLink    = $matches[1];
}
if (preg_match('/href="(.*?)"/', $links['last'], $matches)) {
    $pager->ExLastPageLink    = $matches[1];
}
if (preg_match('/href="(.*?)"/', $links['back'], $matches)) {
    $pager->ExPreviousPageLink    = $matches[1];
}
if (preg_match('/href="(.*?)"/', $links['next'], $matches)) {
    $pager->ExNextPageLink    = $matches[1];
}

```

- https://github.com/ninton/smartybook/blob/493da7923edce0d6653e53f263bdc8f75b6c815c/smartybook/chapter4_6/index.php#L51-L72

### 抱えていた主な問題点

1. **ライブラリへの過度な依存:** テンプレート内で `$Pager->getPerPageSelectBox()` や `$Pager->getPageSelectBox()` といった PEAR::Pager 特有のメソッドを直接呼び出していた。
2. **動的プロパティの多用:** Pager インスタンスに `ExOffsetFrom` などのカスタムプロパティを動的に生やしていた。
3. **密結合による移行の困難さ:** テンプレートがライブラリの内部構造に依存しているため、将来的に別のページネーションライブラリへ置き換えることが極めて困難な状態だった。

---

## リファクタリング方針

* 1ページあたりの表示件数の selectbox を Smarty 標準の `{html_options}` に置き換える。
* 現在のページ番号の selectbox も同様に Smarty 標準の `{html_options}` に置き換える。
* 軽量な **`PagerDto`** クラスを用意し、PEAR::Pager のインスタンスからマッパー経由で DTO を生成するようにする。
* Smarty テンプレートへは PEAR::Pager オブジェクトではなく、プレーンな `PagerDto` を渡す。

---

## 修正後の実装

### 1. 修正後のテンプレート (`index.tpl`)

```html
全{$pagerDto->numItems}件中 {$pagerDto->offsetFrom}件目～{$pagerDto->offsetTo}件目 | 
全{$pagerDto->numPages}ページ中 {$pagerDto->currentPageID}ページ目 | 
表示件数{html_options
    name="setPerPage"
    options=$perPageOptions
    selected=$currentPerPage
    onchange='document.forms["perPage"].submit()'
}

{if $pagerDto->firstPageHref}
<a href="{$pagerDto->firstPageHref}">&lt;&lt;先頭へ</a>
{else}
&lt;&lt;先頭へ
{/if}

{if $pagerDto->previousPageHref}
<a href="{$pagerDto->previousPageHref}">&lt;前へ</a>
{else}
&lt;前へ
{/if}

{html_options
    name="pageID"
    options=$pageOptions
    selected=$pagerDto->currentPageID
    onchange="let url = new window.URL(document.location.href); url.searchParams.set('pageID', this.value); document.location.href = url.href;"
}
{$pagerDto->links}

{if $pagerDto->nextPageHref}
<a href="{$pagerDto->nextPageHref}">次へ&gt;</a>
{else}
次へ&gt;
{/if}

{if $pagerDto->lastPageHref}
<a href="{$pagerDto->lastPageHref}">最後へ&gt;&gt;</a>
{else}
最後へ&gt;&gt;
{/if}

{$pagerDto->currentPageID}/{$pagerDto->numPages}ページ

```

- https://github.com/ninton/smartybook/blob/ae7cd26b1982604adb4a74e93cd2798b07605068/templates/pages/chapter4_6/index.tpl#L10-L17
- https://github.com/ninton/smartybook/blob/ae7cd26b1982604adb4a74e93cd2798b07605068/templates/pages/chapter4_6/index.tpl#L78-L111

### 2. 修正後のコントローラー (`index.php`)

```php
$pager = Pager::factory($params);

$pagerDto = PearPagerMapper::toDto($pager);

```

- https://github.com/ninton/smartybook/blob/ae7cd26b1982604adb4a74e93cd2798b07605068/smartybook/chapter4_6/index.php#L55-L57

### 3. PagerDto (`PagerDto.php`)

```php
final readonly class PagerDto
{
    public function __construct(
        public int $currentPageID = 0,
        public int $numPages = 0,
        public int $numItems = 0,
        public int $offsetFrom = 0,
        public int $offsetTo = 0,
        public string $links = '',
        public string $firstPageHref = '',
        public string $lastPageHref = '',
        public string $previousPageHref = '',
        public string $nextPageHref = '',
    ) {
    }
}

```

- https://github.com/ninton/smartybook/blob/main/app/Pager/PagerDto.php

### 4. マッパークラス (`PearPagerMapper.php`)

```php
final class PearPagerMapper
{
    public static function toDto(Pager $pager): PagerDto
    {
        list($offsetFrom, $offsetTo) = $pager->getOffsetByPageId();
        $links = $pager->getLinks();

        return new PagerDto(
            currentPageID: $pager->getCurrentPageID(),
            numPages: $pager->numPages(),
            numItems: $pager->numItems(),
            offsetFrom:       $offsetFrom,
            offsetTo:         $offsetTo,
            links:            $links['pages'] ?? '',
            firstPageHref:    self::extractHref($links['first'] ?? ''),
            lastPageHref:     self::extractHref($links['last'] ?? ''),
            previousPageHref: self::extractHref($links['back'] ?? ''),
            nextPageHref:     self::extractHref($links['next'] ?? ''),
        );
    }

    private static function extractHref(string $html): string
    {
        if (preg_match('/href="(.*?)"/', $html, $matches)) {
            return $matches[1];
        }
        return '';
    }
}

```

- https://github.com/ninton/smartybook/blob/main/app/PearStub/PearPagerMapper.php

---

## 今回のリファクタリングにおける主なメリット

今回のリファクタリングにおける最大のメリットは、**「PEAR::Pager というレガシーな外部ライブラリへの密結合を解消し、DTO（Data Transfer Object）とマッパーパターンによって関心事の分離（Separation of Concerns）を徹底したこと」** です。

1. **テンプレートからレガシーライブラリの依存を完全排除**
ビュー層がプレゼンテーションの責務に専念できるようになり、テンプレートが依存するのはプレーンなプロパティを持つ `PagerDto` と Smarty 標準の `{html_options}` のみとなりました。
2. **データ変換・抽出ロジックのカプセル化**
コントローラーに散在していた動的プロパティの付与や `preg_match` による正規表現抽出処理が、すべて `PearPagerMapper` に隠蔽されました。
3. **`final readonly class` による不変性と型安全性の確保**
PHPのモダンな機能を活用することで、意図せぬプロパティの書き換えを防ぎ、IDEの補完や静的解析の恩恵を最大限に受けられます。
4. **描画処理の標準化（`{html_options}` の活用）**
独自のセレクトボックス生成メソッドへの依存をなくしました。

---

## 本質的な考察：なぜ「自分たちの DTO」に変換するのか？

本質は **「PagerDto が自分たちの制御下にあるプレーンなデータ構造であること」** にあります。

* **anti-corruption レイヤーとしてのマッパー:** 外部ライブラリの独自の仕様や泥臭い実装がアプリケーションやビューに直接漏れ出すのを防ぐ防壁となります。
* **将来の捨てやすさの担保:** もし将来別のライブラリや自前ロジックへ移行したくなった場合でも、修正が必要なのは `PearPagerMapper` の1箇所だけで済みます。

サードパーティ製ライブラリのオブジェクトをそのままビューに渡さず、自分たちのドメインに馴染んだ綺麗な DTO にマッピングしてコントロール下に置くアプローチは、レガシーシステムのモダナイゼーションにおいて極めて強力なプラクティスです。

---

## 追記：`PearPagerMapper` を `AntiCorruption/` に配置しなかった理由

`PagerDto` を導入するにあたり、「レガシーの都合を内側に漏らさない防壁（Anti-Corruption Layer）」として `AntiCorruption/` ディレクトリを切る案も検討しましたが、今回のリファクタリングではあえて切り出さず、`PearStub/` 配下に留めました。

主な理由は以下の4点です。

1. **関連ファイル同士の「物理的な近さ」を優先したため**
`PearPagerMapper` は `PagerStub`（および PEAR::Pager の仕様）に強く依存しています。関連するクラスが同じディレクトリに隣り合っている方が、メンテナンスや将来的な整理の際に目に入りやすく、見通しが良くなります。

2. **「早すぎる抽象化」と重装備化を避けるため**
`AntiCorruption/` を設けて境界を意識しすぎると、「別ライブラリに差し替えても呼び出し側を変えないようにしよう」という発想から、次のような連鎖が起きやすくなります。
* 汎用的な名前（`PagerMapper`）にしたくなる
* 差し替え用の `interface` を用意したくなる
* モックやDIのために `static` メソッドでは済まなくなり、構造が大げさになる

今回はすでに自前の `PagerDto` を用意できており、素朴な `static` メソッドで十分役割を果たせるため、過度な抽象化の足場を作る必要はないと判断しました。

3. **名前と実態を一致させるため**
`PearPagerMapper` という具体的な名前でレガシー側に置いておくことで、「PEAR::Pager の仕様を `PagerDto` に変換するための専用マッパーである」という前提がそのまま読み取れます。

4. **現在のメンタルモデルとの一致を重視したため**
`AntiCorruption` の概念や使いどころをさらに噛みしめていく段階では、理想形に合わせてディレクトリを分割するよりも、今の頭の中の地図と一致するシンプルな配置を選ぶ方が無理なく進められます。他の箇所でも同様の変換パターンが増えて理解が深まったタイミングで、改めて切り出しを検討すれば十分と考えています。
