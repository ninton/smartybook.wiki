2007年に執筆した書籍『Smarty動的Webサイト構築入門』のサンプルコードリポジトリを、現代の視点でメンテナンスしています。

今回は **4.8章「ツリーメニューの実装」** のリファクタリング実践例です。

4.8章 スクリーンショット
https://www.ninton.co.jp/wordpress/wp-content/uploads/2026/11/Screenshot-From-2026-11-15-09-35-54.png

## 執筆当時の背景：なぜこんな複雑なコードになったのか？

執筆当時、4.8章の担当者がかなり頭を抱えていたのを覚えています。

階層構造を持つツリーメニューの開閉や現在地表示を、テンプレートエンジンである Smarty だけで完結させるのは本来かなり無理があり、JavaScript を使ったほうがずっと自然です。しかし当時は「JSなし・すべてSmartyで実装する」という縛りで迷いに迷った結果、Smarty の機能を総動員したかなり複雑なコードになってしまいました。

---

## 修正前のコードと抱えていた問題点

当時のテンプレート（`templates/partials/chapter4_8/menubox.tpl`）がこちらです。

```smarty
{* メニュー項目がアクティブのときのスタイル *}
{capture assign=active}class="active"{/capture}

{* ページとメニューIDの対応表、メニューIDは階層構造を反映している *}
{assign var=u value=$smarty.server.REQUEST_URI}
{if     preg_match('/\bindex\.php\b/',$u)}{assign var=menu_id value='1'}
{elseif preg_match('/\/$/'           ,$u)}{assign var=menu_id value='1'}
{elseif preg_match('/\bcate1\.php\b/',$u)}{assign var=menu_id value='1-1'}
{elseif preg_match('/\bpage1\.php\b/',$u)}{assign var=menu_id value='1-1-1'}
{elseif preg_match('/\bpage2\.php\b/',$u)}{assign var=menu_id value='1-1-2'}
{elseif preg_match('/\bcate2\.php\b/',$u)}{assign var=menu_id value='1-2'}
{elseif preg_match('/\bpage3\.php\b/',$u)}{assign var=menu_id value='1-2-1'}
{elseif preg_match('/\bpage4\.php\b/',$u)}{assign var=menu_id value='1-2-2'}
{/if}

<div id="menuBox">
<h4>MENU</h4>

{* メニューhtml。現在アクセスしているメニューIDによって、アクティブ表示やサブメニュー展開する *}
{capture name=menubox}
<ul>
<li><a href="index.php" {if $menu_id == '1'}{$active}{/if}>INDEX</a>
  <ul>
  <li><a href="cate1.php" {if $menu_id == '1-1'}{$active}{/if}>PRESS TRICK</a>
    {if preg_match('/^1-1\b/',$menu_id)}
      <ul>
      <li><a href="page1.php" {if $menu_id == '1-1-1'}{$active}{/if}>NOSE PRESS</a></li>
      <li><a href="page2.php" {if $menu_id == '1-1-2'}{$active}{/if}>TAIL PRESS</a></li>
      </ul>
    {/if}
  </li>

  <li><a href="cate2.php" {if $menu_id == '1-2'}{$active}{/if}>SPIN TRICK</a>
    {if preg_match('/^1-2\b/',$menu_id)}
      <ul>
      <li><a href="page3.php" {if $menu_id == '1-2-1'}{$active}{/if}>FRONTSIDE 180</a></li>
      <li><a href="page4.php" {if $menu_id == '1-2-2'}{$active}{/if}>BACKSIDE 180</a></li>
      </ul>
    {/if}
  </li>
  </ul>
</li>
</ul>
{/capture}
{* 現在地のメニューのリンクをはずすための正規表現 *}
{$smarty.capture.menubox|regex_replace:"/<a(.*?)href=\".*?\"(.*?$active.*?)>(.*?)<\/a>/":'<a$1$2>$3</a>'}

</div>

```

### 主な問題点

1. **修正箇所が分散している:** メニュー項目を1つ追加・削除するたびに、テンプレート上部の `preg_match` 対応表と、下部の固定HTML構造の両方を同期して書き換える必要があります。
2. **テンプレートへのルーティング漏れ:** URL判定（`$smarty.server.REQUEST_URI` に対する正規表現）がテンプレート内に直書きされています。
3. **HTMLに対する「黒魔術」的な正規表現置換:** `{capture}` で一度変数に溜め込んだHTML文字列から、`regex_replace` で `href` 属性を削り取っています。当時のWebユーザビリティの定石（「現在地のリンクは外すべき」）に従った結果ですが、属性の順番や空白が少し変わるだけで壊れる非常に脆い実装です。

---

## リファクタリングの方針

既存のCSSセレクタ（`#menuBox` など）はなるべく維持しつつ、以下のゴールに向けて3段階でリファクタリングを進めます。

* **PHP:** メニューの階層データ（ツリー配列）と現在地情報を提供する
* **Smarty:** 渡されたツリーデータをもとにHTMLを描画する（解説書としての主題は残す）
* **JavaScript:** メニューの折りたたみ制御や親階層の自動展開を担当する

---

## 実践：3ステップでのリファクタリング

### ステップ1：Smarty側のロジックを剥がし、制御をJSへ移す

まずはテンプレート内の複雑な条件分岐と `{capture}` + `regex_replace` を取り除き、素直なリスト構造のHTMLに戻します。
また、現在地のリンクを無理やり削る代わりに、WAI-ARIA に準拠した `aria-current="page"` を付与する形へ変更しました。

**`templates/partials/chapter4_8/menubox.tpl`**

```smarty
<div id="menuBox">
<h4>MENU</h4>

<ul>
<li><a href="index.php" {if $currentPage == 'index'}aria-current="page" class="active"{/if}>INDEX</a>
  <ul>
  <li><a href="cate1.php" {if $currentPage == 'cate1'}aria-current="page" class="active"{/if}>PRESS TRICK</a>
      <ul>
      <li><a href="page1.php" {if $currentPage == 'page1'}aria-current="page" class="active"{/if}>NOSE PRESS</a></li>
      <li><a href="page2.php" {if $currentPage == 'page2'}aria-current="page" class="active"{/if}>TAIL PRESS</a></li>
      </ul>
  </li>

  <li><a href="cate2.php" {if $currentPage == 'cate2'}aria-current="page" class="active"{/if}>SPIN TRICK</a>
      <ul>
      <li><a href="page3.php" {if $currentPage == 'page3'}aria-current="page" class="active"{/if}>FRONTSIDE 180</a></li>
      <li><a href="page4.php" {if $currentPage == 'page4'}aria-current="page" class="active"{/if}>BACKSIDE 180</a></li>
      </ul>
  </li>
  </ul>
</li>
</ul>

</div>

```

サブメニューの判定と現在地に至る親階層の自動展開は、JavaScript に任せます。

**`smartybook/chapter4_8/js/main.js`**

```javascript
const menuBox = document.getElementById('menuBox');

if (menuBox) {
  // 1. サブメニューを持つ li にクラスを付与
  const parentItems = menuBox.querySelectorAll('li:has(> ul)');
  parentItems.forEach((li) => {
    li.classList.add('has-children');
  });

  // 2. カレント要素が存在する場合、その親階層（祖先要素）をすべて自動展開
  const activeLink = menuBox.querySelector('a[aria-current="page"]');
  if (activeLink) {
    let current = activeLink.parentElement; // <li>
    while (current && current !== menuBox) {
      if (current.tagName === 'LI') {
        current.classList.add('is-expanded');
      }
      current = current.parentElement;
    }
  }
}

```

---

### ステップ2：PHP側でツリーデータを用意する

次に、ハードコードされていたメニューの階層構造を PHP 側の連想配列（`$menuTree`）として定義します。現在アクセスされているファイル名も `basename($_SERVER['SCRIPT_NAME'])` で安全に取得して渡します。

**`smartybook/chapter4_8/src/common_render.php`**

```php
// ----- アクセスされた公開スクリプト名から現在ページを特定 -----
$scriptName = basename($_SERVER['SCRIPT_NAME'] ?? 'index.php');

$menuTree = [
    [
        'title' => 'INDEX',
        'url'   => 'index.php',
        'children' => [
            [
                'title' => 'PRESS TRICK',
                'url'   => 'cate1.php',
                'children' => [
                    ['title' => 'NOSE PRESS', 'url' => 'page1.php'],
                    ['title' => 'TAIL PRESS', 'url' => 'page2.php'],
                ],
            ],
            [
                'title' => 'SPIN TRICK',
                'url'   => 'cate2.php',
                'children' => [
                    ['title' => 'FRONTSIDE 180', 'url' => 'page3.php'],
                    ['title' => 'BACKSIDE 180',  'url' => 'page4.php'],
                ],
            ],
        ],
    ],
];

// ----- Smarty 初期化 & レンダリング -----
$smarty = new Smarty();
$smarty->assign('menuTree', $menuTree);
$smarty->assign('currentPage', $scriptName);

```

---

### ステップ3：Smartyの再帰関数（`{function}`）でツリーを描画する

仕上げに、Smarty 側で受け取った `$menuTree` を `{function}` による再帰呼び出しで描画します。
なお、書籍を執筆した2007年当時の Smarty 2 には {function} タグはありませんでした。Smarty 3（2010年リリース）から {function} が導入されたことで、現在の Smarty 5 に至るまで、こうした階層データの描画がテンプレート側だけで驚くほどスッキリ書けるようになっています。

**`templates/partials/chapter4_8/menu_box.tpl`**

```smarty
{* 再帰レンダリング用の Smarty 関数定義 *}
{function name=render_menu items=[]}
  <ul>
  {foreach $items as $item}
    {assign var="is_current" value=($item.url == $currentPage)}
    <li>
      <a href="{$item.url|escape}" {if $is_current}aria-current="page" class="active"{/if}>{$item.title|escape}</a>

    {* 子要素が存在する場合は再帰呼び出し *}
    {if !empty($item.children)}
      {render_menu items=$item.children}
    {/if}
    </li>
  {/foreach}
  </ul>
{/function}

<div id="menuBox">
  <h4>MENU</h4>

  {* ルートの呼び出し *}
  {render_menu items=$menuTree}
</div>

```

---

## このリファクタリングで得られた5つのメリット

今回の改修は、単なるコードの短縮にとどまらず、保守性・安全性・教材としての価値を大きく引き上げています。

### 1. 修正箇所が1箇所に集約（SSOTの実現）

メニュー構造の定義が PHP 側の `$menuTree` 配列の1箇所だけ（Single Source of Truth）になりました。テンプレート側は再帰処理になったため、**今後メニュー項目が増減したり、階層が3段・4段と深くなったりしても、Smarty 側のコードは一切触る必要がありません。**

### 2. 黒魔術的な正規表現の排除

テンプレートに漏れ出していた URL判定の `preg_match` と、HTML文字列を直接書き換える壊れやすい `regex_replace` を完全に撤去できました。現在地判定も単純な文字列一致（`$item.url == $currentPage`）になり、誰が読んでも意図が一目で分かります。

### 3. PHP・Smarty・JavaScript の適切な責務分離

テンプレートエンジンにすべてを背負わせていた状態から、それぞれの技術が得意な領域だけを分担する健全な構造になりました。

| 層 | 修正前の役割 | リファクタ後の役割 |
| --- | --- | --- |
| **PHP** | （ほぼ関与せず） | メニューの階層データと現在地情報の提供 |
| **Smarty** | ルーティング・HTML・開閉・文字列置換 | 渡されたツリーデータを再帰的にHTMLへ描画する |
| **JavaScript** | なし | DOM走査による親階層の自動展開（`.is-expanded` 付与） |

また、`aria-current="page"` を採用したことで、アクセシビリティが向上し、CSS や JS からも現在地を自然に扱えるようになっています。

### 4. セキュリティの向上（XSS対策の徹底）

データ駆動（配列からの出力）へ移行するにあたり、`{$item.url|escape}` と `{$item.title|escape}` によるエスケープ処理を明示的に組み込みました。将来的に `$menuTree` の取得元をデータベースや外部設定ファイルへ差し替えても、そのまま安全に運用できます。

### 5. 「Smartyの解説本」としての教材価値の向上

修正前のコードは「Smartyの機能（`capture` や `regex_replace`）を駆使して無理やり実現したワークアラウンド」の色合いが濃く、読者が実務に持ち込むとアンチパターンになりかねない側面がありました。

リファクタ後は、「PHP で連想配列のツリーを作り、Smarty の `{function}` を使った再帰呼び出しでスッキリ描画する」という、**Smarty ならではの強みと正しい使い方をストレートに学べるコード**に生まれ変わっています。

## 関連PR

- https://github.com/ninton/smartybook/pull/699
- https://github.com/ninton/smartybook/pull/721
- https://github.com/ninton/smartybook/pull/722

