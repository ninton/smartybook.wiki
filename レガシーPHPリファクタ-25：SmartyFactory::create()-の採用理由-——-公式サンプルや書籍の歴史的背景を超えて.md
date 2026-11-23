2007年に共著として執筆した『速習Webテクニック Smarty動的Webサイト構築入門』のサンプルコードリポジトリ（`ninton/smartybook`）では、PHP 5.2 / Smarty 2 から PHP 8.5 / Smarty 5 への現代化を進めています。

前回の記事で、各チャプタのエンドポイントPHPにおける Smarty の初期化処理を `SmartyFactory::create()` へ一元化しました。本記事では、Smarty界隈で長年普及している「`AppSmarty`（継承アプローチ）」ではなく、なぜあえて「`SmartyFactory::create()`（ファクトリーアプローチ）」を採用したのか、その設計上の理由を歴史的背景とともに解説します。

---

## 1. 2つのアプローチの比較

Smartyのインスタンス生成と初期化において、代表的な2つのアプローチを比較します。

### (A) `AppSmarty`（継承アプローチ）

Smarty界隈でよく見られる伝統的な書き方です。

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

// 呼び出し側
$smarty = new AppSmarty();

```

### (B) `SmartyFactory::create()`（ファクトリーアプローチ）

オブジェクト指向の原則である「継承よりコンポジション（委譲）」やSOLID原則に沿ったモダンなアプローチです。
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

// 呼び出し側
$smarty = SmartyFactory::create();

```

### (C) `SmartyHelper::init`（初期化ヘルパーアプローチ）

呼び出し側で生成した `Smarty` インスタンスを受け取り、ディレクトリやプラグインなどの初期化処理を適用するアプローチです。

```php
final class SmartyHelper
{
    public static function init(Smarty $smarty): Smarty
    {
        $smarty->setTemplateDir(SMARTY_TEMPLATE_DIR);
        $smarty->setCompileDir(SMARTY_COMPILE_DIR);
        $smarty->setCacheDir(SMARTY_CACHE_DIR);
        return $smarty;
    }
}

// 呼び出し側
$smarty = new Smarty();
SmartyHelper::init($smarty);
// または戻り値を利用する書き方
$smarty = SmartyHelper::init(new Smarty());

```




---

## 2. 比較表

| 評価項目 | (A) `AppSmarty` (継承) | (B) `SmartyFactory::create()` (ファクトリー) | (C) `SmartyHelper::init` (初期化ヘルパー) |
| --- | --- | --- | --- |
| **デザインパターン** | 継承 (Inheritance) | ファクトリー / コンポジション (Delegation) | 初期化ヘルパー / ミューテーション適用 |
| **クラスの結合度** | **高い** (Smartyの内部構造に強く依存) | **低い** (インスタンスを生成して返すだけ) | **中〜低** (呼び出し側で `new Smarty()` を行う) |
| **インスタンスの型** | `AppSmarty` (独自のサブタイプになる) | `Smarty` (本家Smartyの純粋なインスタンス) | `Smarty` (本家Smartyの純粋なインスタンス) |
| **状態変更（イミュータブル性）** | コンストラクタ内で自前オブジェクトを初期化 | 生成〜初期化を閉じ込め、完成品として返す | 渡されたインスタンスの中身を書き換える（可変） |
| **LSP（置換原則）の懸念** | あり（Smartyの仕様変更リスクを背負う） | **なし**（本家クラスをそのまま返すため問題にならない） | **なし**（本家クラスをそのまま扱うため問題にならない） |
| **モダンPHPへの適合** | 普通 | **非常に高い** (`final readonly class` を活用可能) | 普通（既存コードの差分を抑えた移行には向く） |

---

## 3. なぜ「AppSmarty（継承）」が選ばれてきたのか？

当時のPHP界隈で継承アプローチが主流だったのは、**Smarty公式のサンプルアプリケーションや、当時の代表的な解説書において、継承パターンが標準的なプラクティスとして紹介されていたから**です。

* **公式サンプルの存在**
Smarty公式のサンプルアプリケーション（`Guestbook_Smarty`）では、次のように `Smarty` を継承したクラス定義が公式の作法として示されていました。
https://www.smarty.net/sampleapp2

```php
class Guestbook_Smarty extends Smarty {
    function __construct() {
      parent::__construct();
      $this->setTemplateDir(GUESTBOOK_DIR . 'templates');
      // ...
    }
}

```


- 2005年 『Smarty入門』
   - 同様のアプローチが一般化され、`MySmarty` クラスで説明されていました。
   - https://www.shoeisha.co.jp/book/detail/9784798108834

- 2006年 『XOOPS+Smartyカスタマイズガイド ～SmartyでひろがるXOOPSリデザイン～』
   - `XoopsTpl` クラスが Smarty を extends していました。
   - `class XoopsTpl extends Smarty`
   - https://www.shuwasystem.co.jp/book/4798013064.html

- 2008年『Smarty動的Webサイト構築入門』
   - 5.6章で `AppSmarty` クラスが Smarty を extends していました。
   - https://gihyo.jp/book/2008/978-4-7741-3630-1

親クラスを拡張してコンストラクタでディレクトリを一括設定する手法は、当時においては「公式に推奨された正しいお作法」でした。

---

## 4. モダンな視点における「継承」や「ヘルパー」の懸念と「ファクトリー」の優位性

それから約20年が経過し、PHPの言語仕様（PHP 8の `final readonly` やファクトリーパターン）やオブジェクト指向設計のベストプラクティスは大きく進化しました。長期にわたる保守・運用を見据えたとき、継承やヘルパーにはそれぞれ異なる設計上の特徴と懸念が見えてきます。

### (A) 継承（`AppSmarty`）の罠：LSPとサードパーティ依存

「設定済みのSmartyが欲しいだけ」であるにもかかわらず、わざわざサブクラス（`AppSmarty`）を作ってしまうと、**「親クラス（Smarty）の契約を本当に完璧に満たせているか」という余計な設計上の検証コストとリスク**を背負うことになります。サードパーティ製ライブラリの内部仕様がバージョンアップによって変わった際、予期せぬ挙動を引き起こす原因にもなり得ます。

### (C) 初期化ヘルパー（`SmartyHelper::init`）の安心感とミューテーションの懸念

初期化ヘルパーには、「入ってくるものも `Smarty`、出てくるものも `Smarty`」という型と流れの一貫性があり、既存の `new Smarty()` を目に見える形で残せる安心感があります。

一方で、現代の設計基準からすると気になる点もあります。

* **オブジェクトの状態変更（ミューテーション）**：PHPではオブジェクトはハンドル経由で同一インスタンスを指すため、参照渡し（`&`）の有無や戻り値の利用有無に関わらず、渡されたインスタンスの中身を後から書き換える形になります。レガシーPHPで完全なイミュータブル設計を貫くのが難しい事情はあっても、状態変更を外部へ広げる形は避けたいところです。
* **重ね合わせの罠**：`SmartyHelper::init($smarty); SmartyHelper::init2($smarty);` のように差分を関数呼び出しの重ね合わせで足していくと、呼び出し順への暗黙の依存が生まれ、`class AppSmarty2 extends AppSmarty` と派生クラスを増やしたときと同じ懸念に行き着きます。

### (B) ファクトリー（`SmartyFactory::create()`）の強さ：生成の集約と疎結合

`SmartyFactory::create()` はクラスを拡張（継承）せず、ただ「設定を施した本家のインスタンスを組み立てて返す」だけです。

* 生成されるインスタンスは常に純粋な `Smarty` そのものであるため、LSP違反の懸念が構造的に発生しません。
* 状態変更をファクトリー内部に閉じ込めたうえで完成品を渡せるため、呼び出し側の見通しがよくなります。
* PHP 8以降の `final readonly class` や静的メソッドを組み合わせることで、「インスタンス化させないための、生成専用の責任を持つクラス」として安全に設計できます。


---

## 5. まとめ —— 「ムズムズ感」の正体とファクトリーへの移行判断

実は、今回のリファクタリングでも最初は `AppSmarty` を使って実装を進めていました。しかし、どうにもコードに「ムズムズする感覚」が拭えませんでした。

そのムズムズの正体は、「`AppSmarty` と少しだけ違う設定をしたいケースに出くわしたとき、過去の経験則から `class AppSmarty2 extends AppSmarty` とさらに派生クラスを増やしてしまいがちであり、実際にそれをやったことがあったから」でした。

そこで AI と壁打ちを行い、思い切ってファクトリーパターン（`SmartyFactory::create()`）へとリファクタリングを行いました。

### ファクトリーへの移行は、やるべきか？

エンドポイントで 素の `Smarty` を `new` しているなら、ファクトリーに集約したほうがすっきりします。

すでに `AppSmarty` を使っている場合は、ファクトリーへの移行は、「やったほうが望ましいが、絶対に must（必須）というほどではない」と考えています。

動いているコードを無理にすべて書き換える必要はありません。しかし、次のような兆候がある場合は話が別です。

* `class AppSmarty2 extends AppSmarty` のような、**継承の多重化・派生クラスがコードベース内に散見される**

もしこのような状態に陥っているなら、カオスになりかけた継承関係を一度きれいに解きほぐし、`SmartyFactory` によるコンポジション（委譲）へ寄せ直す価値は十分にあるといえます。過去のベストプラクティスを、今のコードベースの健康状態に合わせて適切にアップデートしていきましょう。
