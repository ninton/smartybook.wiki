今回はクライアント案件の Smarty ネタです。
既存の Smarty プロジェクトに `escape_html = true`（Smarty の `escape_html` 設定）を導入し、既存画面の出力を壊さずに安全側へ倒していく作業を記録します。

---

## なぜ今、少しずつでもXSS対策を進めておくのか

セキュリティや脆弱性対策って、どうしても後回しや放置になりがちですよね。「コード上はXSSの穴があっても、運用上はまず問題にならない」「万が一突かれても被害は限定的だろう」「対策に工数をかけても直接売上が上がるわけではないし、予算が取りにくい」——現場感覚として、そうなるのは自然なことだと思います。

ただ、最近はAIを活用した探索や攻撃の動きも激しくなっていて、「今まで大丈夫だったから」という前提が少しずつ揺らぎつつあります。もし脆弱性を突かれてシステム停止や情報漏洩につながってしまうと、復旧の手間だけでなく、対外的な信頼の低下という形で思わぬダメージになることもあります。

だからこそ、大がかりな改修を一気にやるというよりは、今回のように既存挙動を確認しながら `escape_html = true` の土台を少しずつ整えておくくらいの進め方が、現実的でちょうどいいのかなと感じています。

テンプレート側で毎回 `|escape:'html'` を書き漏らすリスクを減らせる一方、「これまでエスケープされずにHTMLとして出ていたもの」**や**「修飾子の適用順・URLパラメータの扱い・`nl2br` との組み合わせ」で差分が出ます。そのため、Golden Master（出力スナップショットの突合）を軸に段階的に進めました。

---

## ステップ1：HTMLとして出力したい箇所に `nofilter` を付与する

`escape_html = true` を有効にすると、意図的にHTMLタグや改行タグを出したい箇所までエスケープされてしまいます。まずはそうした箇所に `nofilter` をつけて、意図通りの出力を維持します。

※ 外部入力や信頼できない文字列が混ざる可能性がある箇所には `nofilter` を付けないよう、元データの出所やエスケープ状態を確認したうえで適用します。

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

* `escape_html = false` で Golden Master（基準出力との一致）を確認
* `escape_html = true` で、対象箇所の意図した出力・差分を確認

---

## ステップ2：`escape_html = true` で出た Golden Master 不一致をつぶす

ここからが本番です。`escape_html = true` を有効にした状態で Golden Master を走らせ、出力差分が出た箇所を1件ずつ原因調査して直していきます。

### パターンA：修飾子の順番違いで `&amp;amp;` になるケース

画像サムネイル表示のために、パスを置換しているコードがありました。

```smarty
<img src="{$img_src|escape:html|replace:"/images/":"/thumbnail.php?w=300&amp;path="}">

```

`/images/path/to/image.jpg` を `/thumbnail.php?w=300&amp;path=/images/path/to/image.jpg` に置き換えていますが、`escape_html = true` にすると出力がこうなります。

```text
/thumbnail.php?w=300&amp;amp;path=/images/path/to/image.jpg

```

`&amp;` をさらにHTMLエスケープしてしまい、`&amp;amp;` になってしまいました。

#### 対応

置換（`replace`）を行ってからエスケープが効くように整えます。Smarty の修飾子は左から順に評価されるため、置換後の文字列に対して `escape:html`（または設定上の自動エスケープ）が適用されるよう順番や記述を整えます。

```smarty
{* 例：置換後に escape:html を適用する *}
<img src="{$img_src|replace:"/images/":"/thumbnail.php?w=300&amp;path="|escape:html}">

```

※ 実際のテンプレートや Smarty バージョンの修飾子解釈に合わせて、意図した文字列になるか出力結果で必ず確認します。

### パターンB：URLクエリパラメータに `escape:url` を明示するケース

別のサムネイル表示パターンです。

```smarty
<img src="/thumbnail.php?w=300&amp;path={$img_src}">

```

`escape_html = true` にしただけでは Golden Master 上の違いが出ないケースもありますが、クエリ値に `&` や `?`、空白や記号が含まれる可能性を考えると、URLパラメータとして `escape:url` を明示しておくと安心です。

```smarty
<img src="/thumbnail.php?w=300&amp;path={$img_src|escape:url}">

```

※ パス全体を `escape:url` にすると `/` まで `%2F` にエンコードされるため、クエリパラメータとして渡すのか、パス構造を維持する必要があるのかを確認してから適用します。

### パターンC：HTMLタグを含まない複数行で `escape:html|nl2br` を使っている場合

HTMLタグを含まない複数行データに対して、`escape:html` の後に `nl2br` 修飾子を使っているケースです。

```smarty
{$lines|escape:html|nl2br}
↓
{$lines|escape:html|nl2br nofilter}

```

`escape:html|nl2br` の後に、`escape_html = true` によるHTMLエスケープが適用されて、`<br />` タグがエスケープされてしまうため、`nofilter` をつけます（元データがエスケープ済みであることを前提とします）。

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

改行が `<br />`（または `<br>`）で出力されるよう `nl2br` と `nofilter` をつけ、Golden Master の基準データ側も意図した出力に合わせて更新・確認します。

---

## ステップ3：二段階リリースで安全に切り替える

一通りの修正を終えたら、両方の設定モードで Golden Master の確認を行ったうえで、段階的にリリースします。

1. **`escape_html = false` で Golden Master 合格を確認**
2. **`escape_html = true` で Golden Master（意図した変更・基準更新を含む）を確認**
3. **`escape_html = false` のまま、マージ、リリース**
4. **`escape_html = true` にして、マージ、リリース**
5. **リリース後、`templates_c/*.php` の削除など、環境に合わせてコンパイル済みキャッシュのクリア・再コンパイルを促す**（サブディレクトリ構成や複数台構成がある場合は対象範囲もあわせて確認）

---

## まとめ

* 脆弱性対策は後回しになりがちだが、無理のない範囲で自動エスケープの土台を作っておくと安心につながる
* 既存 Smarty プロジェクトに `escape_html = true` を導入する際は、まず `nofilter` で意図したHTML出力（単一行・`nl2br`・設定値）を守る
* Golden Master の差分を見ながら、修飾子の適用順、`escape:url` の適用範囲（`/` の扱い）、`nl2br` の要否・`nofilter` 付与を整える
* `false` / `true` 両方のモードで確認したあと、`false` リリース → `true` リリース → コンパイル済みキャッシュのクリア（`templates_c/*.php` 削除など）で安全に切り替える