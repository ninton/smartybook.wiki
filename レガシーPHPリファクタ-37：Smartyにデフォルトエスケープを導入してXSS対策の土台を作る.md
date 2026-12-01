今回はクライアント案件の Smarty ネタです。
既存の Smarty プロジェクトにデフォルトエスケープ `escape_html = true`（Smarty の `escape_html` 設定）を導入し、既存画面の出力を壊さずに安全側へ倒していく作業を記録します。

---

## なぜ今、少しずつでもXSS対策を進めておくのか

セキュリティや脆弱性対策って、どうしても後回しや放置になりがちですよね。「コード上はXSSの穴があっても、運用上はまず問題にならない」「万が一突かれても被害は限定的だろう」「対策に工数をかけても直接売上が上がるわけではないし、予算が取りにくい」——現場感覚として、そうなるのは自然なことだと思います。

ただ、最近はAIを活用した探索や攻撃の動きも激しくなっていて、「今まで大丈夫だったから」という前提が少しずつ揺らぎつつあります。もし脆弱性を突かれてシステム停止や情報漏洩につながってしまうと、復旧の手間だけでなく、対外的な信頼の低下という形で思わぬダメージになることもあります。

だからこそ、大がかりな改修を一気にやるというよりは、今回のように既存挙動を確認しながら `escape_html = true` の土台を少しずつ整えておくくらいの進め方が、現実的でちょうどいいのかなと感じています。

テンプレート側で `|escape:'html'` を書き漏らすリスクを減らせる一方、**「これまでエスケープされずにHTMLとして出ていたもの」** や **「修飾子の適用順・URLパラメータの扱い・`nl2br` との組み合わせ・Smarty のバージョン差」**で差分が出ます。そのため、Golden Master（出力スナップショットの突合）を軸に段階的に進めました。

---

## レビューの割り切り

`escape_html = true` 周りの修飾子挙動は細かい部分もありますが、運用上のレビューは次のように割り切るとシンプルになります。

* **`nofilter` がついている箇所を重点レビュー：** 自動エスケープが外れるため、信頼できる値か・意図した出力になっているかを優先的に確認します。
* **`nofilter` がついていない箇所：** 原則として何らかのエスケープがかかります（ただし修飾子の順番違いやバージョン差による想定外の挙動は、Golden Master で差分を拾います）。

---

## Smarty v5.4.0（PR #1030）の自動エスケープ仕様を押さえておく

Smarty **v5.4.0（PR #1030）** で自動エスケープの仕組みが整理され、次の挙動になっています。

* **`escape_html = true` 有効時、`|escape` や `|escape:html` は無効化される：** 二重エスケープを防ぐため、自動エスケープ有効時は `|escape:html` が効きません。
* **強制的にエスケープしたい場合は `|escape:force`：** 明示的にエスケープを走らせたい場合は `escape:force` を使います。
* **式単位で自動エスケープを一時無効化する `|raw` も追加：** v5.4.0 以降では `|raw` も導入されています（`nofilter` との使い分けや対象範囲はプロジェクトのバージョンとあわせて確認します）。
* **`nofilter` と `|escape:html` の併用に注意：** `{$str|escape:html nofilter}` のように書くと、`escape_html = true` 時には `|escape:html` が効かず、さらに `nofilter` で自動エスケープ自体も止まるため、エスケープが素通りになるリスクがあります。

---

## 修正パターンまとめ

読者が自分のテンプレートに当てはめやすいよう、出力データの性質ごとに修正パターンを整理します。

| パターン | 修正前 | 修正後 |
| --- | --- | --- |
| HTMLを含まない・単一行 | `{$message\|escape:html}` | 修正不要（不要な nl2br があれば削除） |
| HTMLを含まない・複数行 | `{$message\|escape:html\|nl2br}` | `{$message\|escape:force\|nl2br nofilter}` |
| HTMLを含む・単一行 / HTMLを含む・`<br>` による複数行 | `{$message}` | `{$message nofilter}` |
| HTMLを含む・改行コードによる複数行 | `{$message\|nl2br}` | `{$message\|nl2br nofilter}`  |
| URLエンコード、しかし `escape:url` がついていない場合 | `<img src="/thumbnail.php?w=300&amp;path={$img_src}">` | `<img src="/thumbnail.php?w=300&amp;path={$img_src\|escape:url}">` |
| 設定ファイル（`.conf`）の値 | `{#STYLE_SHEET#}` | `{#STYLE_SHEET# nofilter}` |
| 修飾子の適用順による二重エスケープ | `<img src="{$img_src\|escape:html\|replace:"/images/":"/thumbnail.php?w=300&amp;path="}">` | `<img src="{$img_src\|replace:"/images/":"/thumbnail.php?w=300&amp;path="\|escape:html}">` |
| 空文字列のときの `&nbsp;` | `{$str\|escape:html\|default:"&nbsp;"}` | `{$str\|escape:html}` |


### HTMLを含まない・単一行

#### 修正前

```tpl
{$message|escape:html}

```

#### 修正後（修正不要）

このまま維持します。ただし、単一行にもかかわらず不要な `nl2br` 修飾子がついている場合は削除します。

---

### HTMLを含まない・複数行

#### 修正前

```tpl
{$message|escape:html|nl2br}

```

#### 修正後

`nl2br` 修飾子による `<br />` がデフォルトエスケープでHTMLエスケープされてしまうため、`nofilter` をつけます。また `escape_html = true` の場合、個別の `escape:html` は無効化されてしまうため、`escape:force` に置き換えます。

```tpl
{$message|escape:force|nl2br nofilter}

```

---

### HTMLを含む・単一行 / HTMLを含む・`<br>` による複数行

#### 修正前

```tpl
{$message}

```

#### 修正後

デフォルトエスケープでHTMLエスケープされてしまうため、`nofilter` をつけます（外部入力や信頼できない文字列が混ざる可能性がある箇所には付けないよう確認します）。

```tpl
{$message nofilter}

```

---

### HTMLを含む・改行コードによる複数行

（改行は `<br>` ではなく、改行コード）

もともとは「HTMLを含まない・複数行」だったところ、Aタグを入れたい、一部を太字にしたいなどの要望に応えてきた結果、「HTMLを含む・改行コードによる複数行」になったケースです。

#### 修正前

```tpl
{$message|nl2br}

```

#### 修正後

デフォルトエスケープでHTMLエスケープされてしまうため、`nofilter` をつけます。

```tpl
{$message|nl2br nofilter}

```

---

### URLエンコード、しかし `escape:url` がついていない場合

#### 修正前

```tpl
<img src="/thumbnail.php?w=300&amp;path={$img_src}">

```

`escape_html = true` の影響はありませんが、エスケープ有無の調査のノイズになります。明示的にURLエンコードしておくと安心です。

#### 修正後

```tpl
<img src="/thumbnail.php?w=300&amp;path={$img_src|escape:url}">

```

※ パス全体を `escape:url` にすると `/` まで `%2F` にエンコードされるため、クエリパラメータとして渡すのか、パス構造を維持する必要があるのかを確認してから適用します。

---

### その他のエッジケース

#### 設定ファイル（`.conf`）の値

`<link>` タグなどのHTML断片を設定値として持っている場合は、参照側にも `nofilter` を付けます。

```ini
STYLE_SHEET	= '<link href="css/main.css" rel="stylesheet" type="text/css">'

```

#### 修正前

```tpl
{#STYLE_SHEET#}

```

#### 修正後

```tpl
{#STYLE_SHEET# nofilter}

```

#### テンプレート構造のリファクタ（`extends` / `block`）

テンプレート構造としては Smarty 3 以降の `extends` と `block` で整理したほうがきれいな箇所もありますが、今回の目的は振る舞いを変えずに安全性を上げることなので、構造リファクタは別の機会に回します。

#### 修飾子の適用順による二重エスケープ

画像サムネイル表示のためにパスを置換しているコードがありました。

#### 修正前

```tpl
<img src="{$img_src|escape:html|replace:"/images/":"/thumbnail.php?w=300&amp;path="}">

```

`/images/path/to/image.jpg` を `/thumbnail.php?w=300&amp;path=/images/path/to/image.jpg` に置き換えていますが、`escape_html = true` にすると出力がこうなります。

```text
/thumbnail.php?w=300&amp;amp;path=/images/path/to/image.jpg

```

`&amp;` をさらにHTMLエスケープしてしまい、`&amp;amp;` になってしまいました。

#### 修正後

Smarty の修飾子は左から順に評価されるため、置換後にエスケープが効くよう順番や記述を整えます。

```tpl
{* 例：置換後に escape:html を適用する *}
<img src="{$img_src|replace:"/images/":"/thumbnail.php?w=300&amp;path="|escape:html}">

```

※ テンプレート側で `replace` 修飾子を使って文字列置換を頑張りすぎると、修飾子の順序や二重エスケープの罠にハマりやすくなります。
可能であれば、PHP側で文字列置換・整形してからテンプレートに渡すほうがシンプルで安全です。
すぐに直さなくても**「ここはコピペ元にしてはいけないパターンだ」と気づいていること自体が重要**です。

#### 空文字列のときの `&nbsp;`

かつて、テーブルのセルが空の場合にレイアウトが崩れないように `&nbsp;` を出力する回避策がありました。

#### 修正前

```tpl
{$str|escape:html|default:"&nbsp;"}

```

#### 修正後

モダンブラウザでは、空のセルでもレイアウトが崩れにくくなっているため、`&nbsp;` を出力する必要はほとんどありません。`|default:"&nbsp;"` を削除しても問題ありません。

```tpl
{$str|escape:html}

```

---

## 二段階リリースで安全に切り替える

修正と Golden Master の確認を終えたら、段階的にリリースします。

1. **`escape_html = false` で Golden Master 合格を確認**
2. **`escape_html = true` で Golden Master（意図した変更・基準更新を含む）を確認**
3. **`escape_html = false` のまま、マージ、リリース**
4. **`escape_html = true` にして、マージ、リリース**
5. **リリース後、`templates_c/*.php` の削除など、環境に合わせてコンパイル済みキャッシュのクリア・再コンパイルを促す**（サブディレクトリ構成や複数台構成がある場合は対象範囲もあわせて確認）

---

## まとめ

* 脆弱性対策は後回しになりがちだが、無理のない範囲で自動エスケープの土台を作っておくと安心につながる
* `nofilter` がついている箇所を重点レビューしつつ、既存コードをすぐにリファクタしなくても「次回修正時にアンチパターンをコピペしない」意識を持つことが大切
* Smarty v5.4.0（PR #1030）以降では `escape_html = true` 時に `|escape:html` が無効化されるため、強制したい場合は `|escape:force`、`nofilter` との併用によるエスケープ抜け、v5.4.0+ の `|raw` なども押さえておく
* テンプレートでの文字列置換に頼りすぎず、PHP側で整形して渡す形に寄せていくと追いやすくなる
   * すぐにリファクタしなくても、**「ここはコピペ元にしてはいけないパターンだ」と気づいていること自体が重要**です。
* `false` / `true` 両方のモードで Golden Master を確認したあと、`false` リリース → `true` リリース → コンパイル済みキャッシュのクリア（`templates_c/*.php` 削除など）で安全に切り替える
