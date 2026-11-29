今回はクライアント案件の Smarty テンプレートに対する静的解析（Lint）導入の話です。

Smarty テンプレートの Lint ツールとして、`smarty/smarty-lint`（リポジトリ：`umakantp/SmartyLint`）を導入しました。一定のダウンロード数があり、メンテナンス・アップデートも続いているため、導入することにしました。

* [https://github.com/umakantp/SmartyLint](https://github.com/umakantp/SmartyLint)
* [https://packagist.org/packages/smarty/smarty-lint](https://packagist.org/packages/smarty/smarty-lint)

```bash
composer require --dev smarty/smarty-lint

```

---

## 導入と実行環境の整備

既存テンプレート全体には大量のエラーが存在するため、最初から全ファイル・全ルールを厳しく当てると対応が破綻します。まずは **変更された `.tpl` ファイルだけを対象に CI で実行する** 形にし、ローカルからは `Makefile` 経由で叩けるようにしました。

### GitHub Actions ワークフロー（初期：変更ファイル対象）

`dorny/paths-filter@v4` で `templates/**/*.tpl` の追加・変更を検知し、対象ファイルがある場合のみ `smarty-lint` を実行します。

```yaml
    # ========================================
    # ファイル変更検出系
    # ========================================
- name: Detect changed files
      uses: dorny/paths-filter@v4
      id: paths_filter
      with:
        # 追加・変更されたファイルのリストをスペース区切りで取得する
        list-files: shell
        filters: |
          tpl:
- added|modified: 'templates/**/*.tpl'

    # ========================================
    # Smarty テンプレート Lint系
    # ========================================
- name: Run smarty-lint
      if: ${{ steps.paths_filter.outputs.tpl == 'true' }}
      shell: bash
      run: composer run-script smarty-lint ${{ steps.paths_filter.outputs.tpl_files }}

```

### `composer.json` と `Makefile`

`composer.json` にスクリプトを定義し、`Makefile` から PHP コンテナ経由で実行できるようにします。

```json
{
  "scripts": {
    "smarty-lint": "php vendor/smarty/smarty-lint/smartyl --rules=smarty-lint.rules.xml"
  }
}

```

```makefile
.PHONY: smarty-lint
smarty-lint:
	docker compose run --rm php-web composer run-script smarty-lint templates

```

---

## 初期ルール設定（`smarty-lint.rules.xml`）

まずは設定ファイル `smarty-lint.rules.xml` を用意しました。運用方針に合わないルールや、現場のコメント文化と衝突するルールは `<ignore>` で除外しています。

```xml
<?xml version="1.0" ?>
<rules>
  <conf>
    <leftDelimiter>{</leftDelimiter>
    <rightDelimiter>}</rightDelimiter>
    <autoLiteral>true</autoLiteral>
    <extensions>
      <extension>tpl</extension>
    </extensions>
  </conf>
  <ignore>
    <rule name="Commenting.FileComment" />
    <rule name="Commenting.FileNoComment" />
    <rule name="Commenting.Fixme.TaskFound" />
    <rule name="Commenting.Todo.TaskFound" />
  </ignore>
</rules>

```

### 除外したルールの理由

* **`Commenting.FileComment` / `Commenting.FileNoComment**`
作者リポジトリのサンプル（`demo/good_file.tpl`）にあるようなファイルヘッダ・`@param` コメントを要求するルールです。ドキュメントとしては望ましいものの、`@param` の型や変数名が実際のテンプレートと一致しているかまでは検証されないため、今回は無効化して担当者の裁量に委ねます。
[https://github.com/umakantp/SmartyLint/blob/master/demo/good_file.tpl](https://github.com/umakantp/SmartyLint/blob/master/demo/good_file.tpl)

```tpl
{**
 * Display's user information.
 *
 * @param string $name    Name of user.
 * @param string $school  School name of user.
 * @param string $school2 School name of user.
 *}
Name : {$name} <br>
Company : SmartyLint <br>
School : {$school} <br>

```

* **`Commenting.Fixme.TaskFound` / `Commenting.Todo.TaskFound**`
コメント内の `TODO` や `FIXME` を検出するルールです。リファクタリングや調査中のメモを気軽に書き残しにくくなるため、除外しています。

---

## 段階的なルール有効化とAIによる修正フロー

「最初から全ルールを有効化して一括修正」ではなく、**一度 `<ignore>` に入れてから、1ルールずつ解除してAIに修正させ、PR化する** 進め方をとりました。

まず、AIに現状のエラー一覧を作ってもらいます。

```text
`make smarty-lint` を実行して、エラー一覧を作ってください

```

そのうえで、コミット対象外（ローカル検証用）として `smarty-lint.rules.xml` の `<ignore>` に次のルールを追加し、段階的に外していきました。

```xml
    <rule name="Files.EndFileNewline.NoneFound" />
    <rule name="Files.EndFileNewline.TooMany" />
    <rule name="Indent.DisallowTabIndent.TabsUsed" />
    <rule name="Whitespace.SuperfluousWhitespace.EmptyLines" />
    <rule name="Whitespace.TagsWhitespace.Smarty" />

```

### なぜ「プロンプトで絞る」より「設定で1ルールに絞る」ほうがぶれにくいのか

大量のエラーが出力される状態で「このルールだけ拾って直して」とAIに指示するよりも、**設定側で対象ルールだけに絞ったうえで「出たエラーを修正して」とシンプルに指示する** ほうが、AIの挙動がぶれにくくなります。

* **ノイズが減り、対象箇所に集中しやすい**：関係のないルールのエラー行が大量に混ざっていると、見落としや余計な修正が起きやすくなります。出力を1ルール分に絞れば、対象ファイルと行番号に集中できます。
* **指示が単純になり、判断ミスが減る**：「特定ルールを抽出して修正」という条件分岐をプロンプトから外し、「`make smarty-lint` の指摘を解消する」という単一ゴールにできます。
* **差分確認もしやすい**：1ルール分の修正だけがPRやdiffに現れるため、意図しない変更が混ざっていないかを確認しやすくなります。

### 1. `Whitespace.TagsWhitespace.Smarty` の解消（HTML出力への影響なし）

`smarty-lint.rules.xml` から `Whitespace.TagsWhitespace.Smarty` を削除します。
`make smarty-lint` を実行すると、エラーは `Whitespace.TagsWhitespace.Smarty` だけのはずです。

たとえば、単一行の Smarty タグの閉じカッコ `}` 直前に不要なスペースがあると、次のように検出されます。

```text
----------------------------------------------------------------------
FOUND 1 ERROR(S) AFFECTING 1 LINE(S)
----------------------------------------------------------------------
 6 | ERROR | Whitespace found before end of one line smarty tag
   |       | (Whitespace.TagsWhitespace.Smarty)

```

修正前（閉じカッコ直前のスペースが不要）：

```smarty
{if $value }

```

修正後（期待するコード）：

```smarty
{if $value}

```

具体的な進め方は次の通りです。

1. AIに `make smarty-lint` を実行させ、対象ファイルパス・行番号・エラー内容を把握させる
2. AIに修正を指示する
3. Smartyタグ内の空白整理はレンダリング結果（HTML）に影響しない想定のため、Golden Master テストを実行して検証する

```text
`make php-test-golden-master` を実行してください

```

問題なければ変更差分（diff）を確認し、コミット・PR作成・レビューを行います。

### 2. `Files.EndFileNewline.NoneFound` の解消（Golden Master 更新あり）

`Files.EndFileNewline.NoneFound` を `<ignore>` から外し、同様にエラー把握と修正をAIに依頼します。

末尾改行の追加は出力HTMLの末尾にも変化が出るため、Golden Master の期待値を更新します。

```text
`make php-test-golden-master-update` を実行してください

```

差分確認やPRレビュー時は、GitHub の **Files changed** で **Hide whitespace**（White space 無視）を有効にすると、末尾に `+` 行が増えただけの差分を素早く確認できます。

### 3. `Indent.DisallowTabIndent.TabsUsed` の解消（Golden Master 更新あり）

続いて `Indent.DisallowTabIndent.TabsUsed` を `<ignore>` から外し、エラー把握→AI修正→`make php-test-golden-master-update`→コミット・PR作成の流れで進めます。

こちらもレンダリング結果に影響が出る可能性があるため Golden Master を更新します。GitHub の Files changed で **Hide whitespace** を有効にすると、インデント変更分のノイズが消え、実質的な差分があるかどうかの確認がしやすくなります。

---

## 残りのルール解消と `FIXME` の整理、そして固定ターゲット化

`Files.EndFileNewline.TooMany` や `Whitespace.SuperfluousWhitespace.EmptyLines` といった残りのルールも、同様に1つずつ解除して解消しました。

また、`Commenting.Fixme.TaskFound` は無視ルールに残したままですが、実際には `FIXME` も解消しています。中には不要なコードになっていたものもあり、思い切って削除しました。

ルールの解消が進んだことで、変更ファイルではなく、固定ターゲット(templates)で走らせられる状態になったため、GitHub Actions のワークフローも次のようにシンプル化しました。

```yaml
    # ========================================
    # ファイル変更検出系
    # ========================================
    # ========================================
    # Smarty テンプレート Lint系
    # ========================================
- name: Run smarty-lint
      shell: bash
      run: composer run-script smarty-lint templates

```

ツール側の設定で出力を1ルールずつ絞り込み、Golden Master で出力を担保しながら進めたことで、AIの修正精度を保ちつつ既存テンプレート群に Lint 基盤を定着させることができました。
