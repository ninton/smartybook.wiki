2007年刊行の『Smarty動的Webサイト構築入門』のサンプルコードをモダンにリファクタリングするシリーズ。今回は、各チャプターに散在していたテンプレートディレクトリの整理と、`SmartyFactory`の導入によるインスタンス生成の一元化について解説します。

---

## 1. 修正前の課題と見直しのきっかけ

修正前のサンプルコードでは、チャプターごとに独立したディレクトリを切っており、それぞれの配下に `templates` や `templates_c`、そして `index.php` が配置されていました。

```
./
├── smartybook
│   ├── chapter4_1
│   │   ├── templates
│   │   │   └── index.tpl
│   │   ├── templates_c
│   │   └── index.php
│   └── chapter5_6
│       ├── templates
│       │   └── index.tpl
│       ├── templates_c
│       └── index.php

```

エンドポイントのPHPでも、以下のように個別に Smarty をインスタンス化してパスを設定していました。

```php
$smarty = new Smarty();
$smarty->setTemplateDir('templates');
$smarty->setCompileDir('templates_c');
$smarty->assign('siteName', $siteName);
// 略
$smarty->display('index.tpl');

```

### なぜ集約しようと考えたのか

リファクタリングを進める中で、**一番最初に気になったのは各チャプター配下に `templates_c` が散在していること**でした。まずはコンパイル済みのファイルが集まる `templates_c` をプロジェクトルートへ集約しようと考えたのが始まりです。

さらにAIと壁打ち（対話）しながら構造を吟味していたところ、**「せっかくなら `templates` 自体もプロジェクトルート側に集約したほうが、現代的なディレクトリ設計（Pages / Components の分離など）に適合していてスマートだ」** という結論に至りました。そこで、コンパイル先だけでなくテンプレートそのものの置き場所もルート直下に集約することを決めました。

---

## 2. 修正後のディレクトリ構造とコード

集約後は、テンプレートおよびコンパイルディレクトリをルート直下に配置し、`templates` 内を `components`（共通部品）と `pages`（画面・チャプターごと）に整理しました。

```
./
└── smartybook
    ├── chapter4_1
    │   └── index.php
    ├── chapter4_2_1
    │   └── index.php
    ├── templates
    │   ├── components
    │   └── pages
    │       ├── chapter4_1
    │       │   └── index.tpl
    │       └── chapter4_2_1
    │           └── index.tpl
    └── templates_c

```

### 設定と初期化のモダン化

設定定数を `bootstrap/app.php` にまとめ、Smarty のインスタンス生成を `SmartyFactory` クラスにカプセル化しました。

**`bootstrap/app.php`**
https://github.com/ninton/smartybook/blob/main/bootstrap/app.php

```php
define('SMARTY_CACHE_DIR', PROJECT_ROOT . '/cache');
define('SMARTY_COMPILE_DIR', PROJECT_ROOT . '/templates_c');
define('SMARTY_TEMPLATE_DIR', PROJECT_ROOT . '/templates');

```

**`app/Smarty/SmartyFactory.php`**
https://github.com/ninton/smartybook/blob/main/app/Smarty/SmartyFactory.php

```php
final readonly class SmartyFactory
{
    public static function create(): Smarty
    {
        $smarty = new Smarty();

        $smarty->setTemplateDir(SMARTY_TEMPLATE_DIR);
        $smarty->setCompileDir(SMARTY_COMPILE_DIR);
        $smarty->setCacheDir(SMARTY_CACHE_DIR);

        return $smarty;
    }
}

```

**エンドポイントPHPでの呼び出し**
例 https://github.com/ninton/smartybook/blob/main/smartybook/chapter4_1/index.php

```php
use App\Smarty\SmartyFactory;

require_once dirname(__DIR__, 2) . '/bootstrap/app.php';

// 略

// テンプレートエンジン初期化・変数アサイン・描画
$smarty = SmartyFactory::create();
$smarty->assign('siteName', $siteName);
// 略
$smarty->display('pages/chapter4_1/index.tpl');

```
---

## 3. コラム：Smarty初期化の設計アプローチ比較

（`SmartyFactory::create()` vs `AppSmarty extends Smarty`）

Smartyの設定を共通化する際、Smarty界隈でよく見られるアプローチとして **`AppSmarty extends Smarty`（継承クラス）** というスタイルもあります。今回のリファクタリングで採用した `SmartyFactory`（ファクトリーパターン）と比較してみましょう。

### ① `AppSmarty extends Smarty` （継承アプローチ）

```php
class AppSmarty extends Smarty
{
    public function __construct()
    {
        parent::__construct();
        $this->setTemplateDir(SMARTY_TEMPLATE_DIR);
        $this->setCompileDir(SMARTY_COMPILE_DIR);
        $this->setCacheDir(SMARTY_CACHE_DIR);
    }
}

// 呼び出し側: new AppSmarty()

```

* **メリット**: `new AppSmarty()` とするだけで設定済みのインスタンスが取得でき、コードが直感的で手軽。
* **デメリット（懸念点）**: サードパーティ製の巨大なライブラリクラスを「継承（extends）」すると、内部実装（コンストラクタの挙動やマジックメソッドなど）に強く結合してしまいます。将来的な Smarty のバージョンアップ時に予期せぬ不具合を踏みやすくなる（壊れやすい基底クラス問題）リスクがあります。

### ② `SmartyFactory::create()` （ファクトリー・コンポジションアプローチ）

* **メリット**: 「継承よりコンポジション（Composition over Inheritance）」の原則に則り、サードパーティの具象クラスへの依存を切り離せます。インスタンスの生成手順を一箇所に閉じ込めつつ、型ヒントは常に本家の `Smarty` を維持できるため、拡張性やメンテナンス性に優れます。

サードパーティ製ライブラリを拡張・設定する際は、継承でラップするよりも**ファクトリーやコンポジションによってオブジェクトを組み立てる手法**のほうが、長期的なコードの健康度を保ちやすくなります。


---

## 4. このリファクタリングのメリット

1. **ディレクトリ構造の集約と関心事の分離 (保守性の向上)**
* **修正前**: チャプターごとに `templates` や `templates_c` が散在しており、共通パーツの置き場所がなく、ファイルの重複や管理コスト増を招いていました。また公開ディレクトリ配下であり、ディレクトリごとに `.htaccess` を置いてアクセス拒否を書く必要があるので、設定ミスのリスクが増えます。
* **修正後**: ルート直下に `templates` と `templates_c` を集約し、さらに `components`（共通部品）と `pages`（画面ごと）に明確に階層分離されました。どこに何のファイルがあるかが一目でわかり、共通テンプレートの再利用が容易になります。


2. **設定の一元化と DRY 原則の徹底**
* **修正前**: 各エンドポイントのPHPファイルで個別に Smarty のインスタンス化やパス設定を行っていました。設定変更時に修正するファイルが多いため、修正漏れのリスクがありました。
* **修正後**: `bootstrap/app.php` でパス定数を一元定義し、共通設定として切り出したことで、ボイラープレートコード（重複コード）が削減されました。


3. **SmartyFactory によるカプセル化と拡張性の向上**
* **修正前**: インスタンス生成のロジックが各エンドポイントに直書きされていました。
* **修正後**: ファクトリーパターン（`SmartyFactory::create()`）を導入したことで、インスタンスの初期化手順が一箇所に集約されています。今後、カスタムプラグインの登録やキャッシュ設定などを追加したい場合も、ファクトリー側を修正するだけで全エンドポイントに一括適用できます。



---

## まとめ

プラシーボ効果（気分的なもの）も多少はあるかもしれませんが、**「`templates` と `templates_c` をチャプター外に追い出して集約する」というたったこれだけの作業で、各 `chapter` ディレクトリの見通しが劇的に良くなりました。**

各チャプターはエンドポイントPHPが目立つようになり、コードを読む際も「どの画面の処理か」「どのテンプレートを描画しているか」に集中できるようになります。レガシーコードの改善において、ファイルを整理して視覚的なノイズを減らすことのインパクトを改めて実感したリファクタリングでした。

## 参考コード

- https://github.com/ninton/smartybook/blob/main/bootstrap/app.php
- https://github.com/ninton/smartybook/blob/main/app/Smarty/SmartyFactory.php
- https://github.com/ninton/smartybook/blob/main/smartybook/chapter4_1/index.php
