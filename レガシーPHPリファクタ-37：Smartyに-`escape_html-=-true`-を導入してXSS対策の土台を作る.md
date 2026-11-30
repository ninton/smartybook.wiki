今回はクライアント案件の Smarty ネタです。
既存の Smarty プロジェクトに `Smarty::$escape_html = true`（設定上の `escape_html = true`）を導入し、既存画面の出力を壊さずに安全側へ倒していく作業を記録します。

---

## なぜ今、少しずつでもXSS対策を進めておくのか

セキュリティや脆弱性対策って、どうしても後回しや放置になりがちですよね。「コード上はXSSの穴があっても、運用上はまず問題にならない」「万が一突かれても被害は限定的だろう」「対策に工数をかけても直接売上が上がるわけではないし、予算が取りにくい」——現場感覚として、そうなるのは自然なことだと思います。

ただ、最近はAIを活用した探索や攻撃の動きも激しくなっていて、「今まで大丈夫だったから」という前提が少しずつ揺らぎつつあります。もし脆弱性を突かれてシステム停止や情報漏洩につながってしまうと、復旧の手間だけでなく、対外的な信頼の低下という形で思わぬダメージになることもあります。

だからこそ、大がかりな改修を一気にやるというよりは、今回のように既存挙動を確認しながら `escape_html = true` の土台を少しずつ整えておくくらいの進め方が、現実的でちょうどいいのかなと感じています。

テンプレート側で毎回 `|escape:'html'` を書き漏らすリスクを減らせる一方、「これまでエスケープされずにHTMLとして出ていたもの」**や**「修飾子の適用順・URLパラメータの扱い・`nl2br` との組み合わせ」で差分が出ます。そのため、Golden Master（出力スナップショットの突合）を軸に段階的に進めました。

---

## ステップ1：HTMLとして出力したい箇所に `nofilter` を付与する

`escape_html = true` を有効にすると、意図的にHTMLタグや改行タグを出したい箇所までエスケープされてしまいます。まずはそうした箇所に `nofilter` をつけて、意図通りの出力を維持します。

### 単一行のHTML変数

```smarty
{$message}
↓
{$message nofilter}

```

### 複数行で `nl2br` 修飾子を使っている場合

`nl2br` で改行タグを生成したあとにエスケープされないよう、`nofilter` を指定します。

```smarty
{$lines|nl2br}
↓
{$lines|nl2br nofilter}

```

### 設定ファイル（`.conf`）の値

スタイルシートの `<link>` タグなどを設定値として持っているケースです。

```ini
STYLE_SHEET	= '<link href="css/main.css" rel="stylesheet" type="text/css">'

```

```smarty
{#STYLE_SHEET#}
↓
{#STYLE_SHEET# nofilter}

```

> ※ テンプレート構造としては Smarty 3 以降の `extends` と `block` で整理したほうがきれいな箇所もありますが、今回の目的は振る舞いを変えずに安全性を上げることなので、構造リファクタは別の機会に回します。

### ステップ1の確認ポイント

* `Smarty::escape_html = false` で Golden Master 合格
* `Smarty::escape_html = true` で（修正箇所の）Golden Master 合格

---

## ステップ2：`escape_html = true` で出た Golden Master 不一致をつぶす

ここからが本番です。`Smarty::escape_html = true` を有効にした状態で Golden Master を走らせ、出力差分が出た箇所を1件ずつ原因調査して直していきます。

### パターンA：修飾子の順番違いで `&amp;amp;` になるケース

画像サムネイル表示のために、パスを置換しているコードがありました。

```smarty
<img src="{$img_src|escape:html|replace:"/images/":"/thumbnail.php?w=300&amp;path="}">

```

`/images/path/to/image.jpg` を `/thumbnail.php?w=300&amp;path=/images/path/to/image.jpg` に置き換えていますが、`Smarty::escape_html = true` にすると出力がこうなります。

```text
/thumbnail.php?w=300&amp;amp;path=/images/path/to/image.jpg

```

`&amp;` をさらにHTMLエスケープしてしまい、`&amp;amp;` になってしまいました。

#### 対応

`escape:html` を最後に適用するように修正します。

```smarty
<img src="{$img_src|replace:"/images/":"/thumbnail.php?w=300&amp;path=|escape:html"}">

```

### パターンB：URLクエリパラメータに `escape:url` を明示するケース

別のサムネイル表示パターンです。

```smarty
<img src="/thumbnail.php?w=300&amp;path={$img_src}">

```

`Smarty::escape_html = true` にしても Golden Master 上の違いは出ませんが、明示的に `escape:url` を適用するように修正しておくと安心です。

```smarty
<img src="/thumbnail.php?w=300&amp;path={$img_src|escape:url}">

```

### パターンC：HTMLタグを含まない複数行で `escape:html|nl2br` を使っている場合

HTMLタグを含まない複数行データに対して、`escape:html` の後に `nl2br` 修飾子を使っているケースです。

```smarty
{$lines|escape:html|nl2br}
↓
{$lines|escape:html|nl2br nofilter}

```

`escape:html|nl2br` の後に、`Smarty::escape_html = true` の `escape:html` が適用されて、`<br />` タグがHTMLエスケープされてしまうので、`nofilter` をつけます。

### パターンD：改行を含まないはずの変数で `nl2br` を使っている場合

改行を含まないはずの変数で `nl2br` 修飾子を使っているケースです。

```smarty
{$str|escape:html|nl2br}
↓
{$str|escape:html}

```

紛らわしいので、`nl2br` 修飾子は削除します。

### パターンE：改行を含むことがある変数で `nl2br` を使っていない場合

改行を含むことがある変数なのに `nl2br` 修飾子を使っていないケースです。

```smarty
{$str|escape:html}
↓
{$str|escape:html|nl2br nofilter}

```

Golden Master の基準データに改行を追加して、`nl2br` 修飾子と `nofilter` をつけます。

---

## ステップ3：二段階リリースで安全に切り替える

一通りの修正を終えたら、両方の設定モードで Golden Master の合格を確認したうえで、段階的にリリースします。

1. **`Smarty::escape_html = false` で Golden Master 合格を確認**
2. **`Smarty::escape_html = true` で Golden Master 合格を確認**
3. **`Smarty::escape_html = false` のまま、マージ、リリース**
4. **`Smarty::escape_html = true` にして、マージ、リリース**
5. **リリース後、`templates_c/*.php` を削除して、再コンパイルを促す**

---

## まとめ

* 脆弱性対策は後回しになりがちだが、無理のない範囲で自動エスケープの土台を作っておくと安心につながる
* 既存 Smarty プロジェクトに `Smarty::escape_html = true` を導入する際は、まず `nofilter` で意図したHTML出力（単一行・`nl2br`・設定値）を守る
* Golden Master の差分を見ながら、修飾子の適用順（`escape:html` の位置）、`escape:url` の明示、`nl2br` の要否・`nofilter` 付与を整える
* `false` / `true` 両方の Golden Master 合格を確認し、`false` リリース → `true` リリース → `templates_c/*.php` 削除による再コンパイルで安全に切り替える
