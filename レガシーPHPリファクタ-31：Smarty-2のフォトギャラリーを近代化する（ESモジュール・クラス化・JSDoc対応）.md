2007年に執筆した技術書『速習Webテクニック Smarty動的Webサイト構築入門』のサンプルコードリポジトリ（`ninton/smartybook`）のメンテナンスを行っています。

今回は、第5.2章で取り上げた「フォトギャラリー」のサンプルコードを取り上げます。

5.2章 スクリーンショット
https://www.ninton.co.jp/wordpress/wp-content/uploads/2026/11/Screenshot-From-2026-11-16-10-05-09.png

---

## 1. 当時の課題と設計判断：なぜ「JSをSmartyで返す」構成にしたのか？

本書の一つの章として「Smartyタグのデリミタ（`{` と `}`）の変更方法」を解説したいという要望がありました。

しかし、そもそも「テンプレートエンジンでデリミタを変更したいユースケースとは何を想定すべきか？」という点について、当時はかなり頭を悩ませました。

そこで「JavaScriptのコードや、JSで使われるコードブロックがSmartyのデリミタと競合するケース」を題材にすることにしました。ただ、固定のJSファイルをそのまま返すだけではSmartyを使う意味がありません。

「JavaScriptに動的なデータを渡す」を軸に考えた結果、テーマに選んだのが「フォトギャラリー」でした。

本来であれば、画像URLのデータはJSON API等で非同期に受け取り、JavaScript側だけでUIを動的に制御するのが自然です。しかし、本書の文脈やデリミタ変更の解説という目的を優先し、「Smartyのテンプレート内に、画像URL配列などのデータやUI制御用JSを埋め込み、テンプレートからまとめて出力する」という設計を採用しました。

この「テンプレート内のJSとSmartyデリミタの競合」を回避しつつ動的データを扱うというアプローチが、第5.2章の肝となりました。

---

## 2. 修正前のコードと抱えていた問題点

当時のコードは以下の通りです。

```php
$slideFlag = 'on';
$slideTerm = '5000';

$smarty->assign('slideFlag', $slideFlag);
$smarty->assign('slideTerm', $slideTerm);

```

```tpl
// SmartyPGオブジェクトの作成
function createSmartyPG() {
    // 画像ファイルの配列をSmartyを使って生成
    var imgs = new Array(
        {{foreach from=$images item="item" name="images"}}
            "{{$item}}"
            {{if !$smarty.foreach.images.last}},{{/if}}
        {{/foreach}}
        );
    var slideFlag = "{{$slideFlag}}";
    var slideTerm = {{$slideTerm}};
    mySmartyPG = new SmartyPG(imgs, slideFlag, slideTerm);
}
//------------------------------------------------------
/**
 * フォトギャラリークラス
 */
var SmartyPG = function(imgs, slideFlag, slideTerm) {
  // ...
}

```

### 当時の実装における整理すべきポイント

1. **テンプレートとロジックの混在:** Smartyテンプレートの大部分が固定のJavaScriptコードで構成されており、テンプレート変数を参照している箇所と純粋なJSロジックの見極めが必要でした。
   - 当時は複数のJSファイルを分割して読み込ませると、ネットワークの応答速度によるダウンロード順序の逆転や、ブラウザごとの実装差異・タイミング依存の不具合などにより、`<script src="a.js"></script><script src="b.js"></script>` と並べても、b.js → a.js の順に実行してしまうリスクがありました。そこで安全なアプローチとして、1つのテンプレート内にデータ構築のJSコードと固定のJSコードを集約しました。
2. **配列展開のスマート化:** 配列をループで展開しつつ最後の要素にカンマを付与しない制御を行っていますが、近年のSmarty（v4以降など）であれば `json_encode` 修飾子が利用でき、よりシンプルな記述が可能です。
3. **設定値の命名と可読性:** `$slideFlag` や `$slideTerm` といった命名は当時の軽量スクリプトで一般的でしたが、現代的な視点ではフラグの真偽値や単位（ミリ秒）をより明確にすると意図が伝わりやすくなります。

---

## 3. 「AIに作り直させる」か、「当時の設計を尊重してリファクタする」か

今回のフォトギャラリーは、サーバーサイドから渡るデータが「画像URLの配列」というシンプルな構成であり、実質的な処理のほとんどはブラウザ上のJavaScriptで完結しています。

そのため、現代であれば「AIに同じ要件を伝えて、モダンな実装でイチから作り直してもらう」ことは容易でしょう。

もちろん、単純な機能要件を満たすだけであればAIに新規作成してもらうアプローチは非常に効率的です。しかし、「なぜそのコードが存在し、どのような歴史的背景や設計上の制約があったのか」を紐解くことが重要な場合もあります。

当時の設計思想（Smartyテンプレート内でJSデータを扱う構成）の輪郭を残したまま、ESモジュール化やJSDocによる型付け、命名のモダン化を施すことで、「レガシーコードがどのように現代のコードベースへと進化し得るか」という具体的な移行プロセスをサンプルコードの歴史として残すことができます。

---

## 4. 段階的なリファクタリングのステップ

今回のリファクタリングでは、以下のステップで構造をアップデートしました。

### ステップ1：UIロジックの外部ファイル化（ESM化の準備）

テンプレート内に記述されていたJavaScriptコードを、独立したJSファイル（`smarty-pg.js`）へと切り出し、ESモジュールとして読み込む形に整理しました。

また、画像配列の受け渡しには、Smartyの修飾子を使って安全かつシンプルにJSON化する方式に変更しています。

```tpl
import SmartyPG from './js/smarty-pg.js';

// 画像ファイルの配列をSmartyでJSON文字列化して安全に渡す
const images = {{$images|json_encode}};
const slideFlag = "{{$slideFlag}}";
const slideTerm = {{$slideTerm}};

new SmartyPG(images, slideFlag, slideTerm);

```

### ステップ2：変数名のリネームによる意図の明確化

設定値の命名を、より直感的でわかりやすいものへリファクタリングしました。

* `$slideFlag`（'on' で自動スライド再生） $\rightarrow$ `isAutoPlay`（真偽値ベースへ）
* `$slideTerm`（自動スライドの間隔） $\rightarrow$ `slideIntervalMilliseconds`（単位を明記）

### ステップ3：クラス化と JSDoc / `//@ts-check` による静的解析対応

従来のプロトタイプベースの記述を ES2015+ の `class` 構文に書き換え、JSDocによる型アノテーションを付与しました。これにより、バニラJavaScriptでありながら、IDEでのコード補完や静的解析（ESLint / type-check）による安全性・保守性を高めています。

実際のコード（一部抜粋）は以下の通りです。

```js
// noinspection JSUnusedGlobalSymbols tplでimportしています
/**
 * スライドショーギャラリー管理クラス
 */
export default class SmartyPG {
  /**
   * @param {string[]} images 画像パスの配列
   * @param {string} slideFlag スライドショー初期状態 ('on' | 'off')
   * @param {number} slideTerm 切り替え間隔（ミリ秒）
   */
  constructor(images, slideFlag, slideTerm) {
    /** @type {HTMLElement | null} */
    this.mainDiv = document.getElementById('pg_main');
    /** @type {HTMLElement | null} */
    this.thumbDiv = document.getElementById('pg_thumb');
    /** @type {HTMLElement | null} */
    this.controllerDiv = document.getElementById('pg_controller');
    // ...
  }

  /** 画像のプリロード */
  preloadImg() {
    // ...
  }

  /** 透明度変更（スタティックメソッド）
   * @param {HTMLElement | string | null} e
   * @param {number} opacity
   */
  static changeOpacity(e, opacity) {
    if (!e) return;
    /** @type {CSSStyleDeclaration | null} */
    let style = null;

    if (typeof e === 'string') {
      const elem = document.getElementById(e);
      if (elem) style = elem.style;
    } else if (typeof e === 'object' && 'style' in e) {
      style = e.style;
    }

    if (style) {
      style.opacity = String(opacity / 100);
    }
  }
}

```

---

## 5. まとめ

1. **責務の分離:** HTML/SmartyテンプレートとUI制御ロジック（JavaScript）が完全に分離され、見通しが大幅に向上しました。
2. **ESモジュール化:** グローバル変数の汚染を防ぎ、依存関係を明確にしています。
3. **JSDocによる型安全性:** 当時の自由度の高いJS構造に対し、静的解析やIDE補完の恩恵を受けられるようにしました。
4. **命名のブラッシュアップ:** 変数名から意図や単位（ミリ秒など）が明確に読み取れるようになり、コードの認知負荷を軽減しています。

すべてを新しく作り直すことも一つの選択肢ですが、「なぜそのコードが存在し、どのような歴史的背景や設計上の制約があったのか」を紐解きながら段階的に磨き上げていくこともまた、レガシーコードに向き合う上での大切なアプローチだと感じています。

---

## 参考コード

- https://github.com/ninton/smartybook/blob/main/smartybook/chapter5_2/index.html
- https://github.com/ninton/smartybook/blob/main/smartybook/chapter5_2/js/smarty-pg.js
- https://github.com/ninton/smartybook/blob/main/smartybook/chapter5_2/photo_gallery.php
- https://github.com/ninton/smartybook/blob/main/templates/pages/chapter5_2/photo_gallery.tpl