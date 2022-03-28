# UIT Meetup vol.15 『Relearn Modern Web Standard』

![UIT Meetup vol.15 『Relearn Modern Web Standard』](https://connpass-tokyo.s3.amazonaws.com/thumbs/de/d2/ded2433cedf2ec25d0db79dcf3df5f37.png)

* 2022/03/25(Fri.) 19:00〜20:50
* オンライン開催
* 進行：potato4d氏([@potato4d](https://twitter.com/potato4d) / LINE株式会社)
* https://uit.connpass.com/event/242359/

---

## 今までああ書いてたアレ、これからはこう書けそう
よしこさん([@yoshiko_pg](https://twitter.com/yoshiko_pg)) 株式会社ナレッジワーク

### 概要
* ここ数年でブラウザに実装されて使えるようになったHTML/CSS/JavaScriptの新仕様/新機能を使えば今までよりもシンプルなコードになるものを実際の実例(コード)のbefore/afterを交えつつ紹介

### 資料
https://yoshiko-pg.github.io/slides/20220325-uit/uit-meetup.pdf

### 最新モダンブラウザ使えそうなもの
#### CSS
* gap
* aspect-ratio
* Scroll Snap
* accent-color
* :focus-visible

#### HTML
* \<dialog\>要素

#### WebAPI
* .scrollIntoView()

#### JS
* Optional Chaining
* Nullish Coalescing
* .replaceAll()
* .at()

### 今後使えるようになりそうなもの
* translate, scale, rotate
    * 今まではtransformの値指定だったものがプロパティとして独立する
* overscroll-behavior
    * スクロール可能領域が重なっている場合、後ろの領域までスクロールされる問題をCSSで解消できる
* userAgentData
    * UserAgentをobject形式で取得可能
    * 文字列のUserAgentは縮小方針(非推奨化？)
        * Chromeは101から縮小へ

---

## デザインシステムのa11y対応に役立つ新しいWeb Standard
Alan Dávalosさん ([@AlanGDavalos](https://twitter.com/AlanGDavalos)) LINE株式会社

### 概要
* 新たなWeb standardsの仕様の中からアクセシビリティー(a11y)対応に役立つものを紹介

### 資料
https://speakerdeck.com/line_developers/useful-new-web-standards-for-a11y-in-design-systems

### a11yの重要性
* 10億人以上が何かの障害を持っている
* a11y = UX
    * 障害を持っていない人も恩恵を受ける
* 法律問題
    * 国によっては正しく対応しないと訴えられる
    * 日本も数年後には……？

### デザインシステムでのa11y
* 様々な状況で使われることを想定
* ページのa11yは一番弱いところで決められる

### a11yの対応に役立つ新しいwebスタンダード
* prefers-reduced-motion
    * 激しい動きに敏感な人のためのmediaフィーチャー
    * 激しさを減らすのが目的
* :focus-visible
* \<dialog\>
    * この要素がなかったらダイアログ、モーダルはroleやキーボード操作などでのa11y対応が大変
* color-contrast()
    * 色のリストの中からベースとなる色とコントラストするものを選ぶ関数
* @conteiner
    * Media query の container版
    * まだEditor Draft

---

## JavaScriptの進化で変わる身近なコーディング習慣
uhyoさん([@uhyo_](https://twitter.com/uhyo_)) LINE株式会社

### 概要
* JavaScriptのベストプラクティスも変化していく
* 今後導入されそうな新機能を使って常識を更新しよう

### 資料
https://speakerdeck.com/line_developers/how-your-familiar-javascript-coding-techniques-will-change-in-the-near-future

### Temporal(日時処理)
* Dateは扱いにくい
* moment.jsはでかい
* day.jsなど軽量ライブラリが現在広く使われている
* 将来的にはTemporalが使われる……？
    * 現在 Stage 3 プロポーザル
    * 用途別にobjectが分けられている
* 公式Polyfillあり
    * ただしサイズでかい(moment並)

### Iterator Helpers
* ES2015以降のAPIの多くはイテレータを返す
    * とりあえずArray.formで配列に変換してから操作
* 将来はIterator Helpersでイテレータのまま操作できるように
    * 現在 Stage 2 プロポーザル
* 今後イテレータの地位が向上するので、今のうちにイテレータに慣れ親しんでおこう
    * function* ジェネレータ関数を積極的に使う etc.

### Change Array by copy
* 配列メソットの一部は破壊的なものしかないので使うときはコピー
* 将来的には非破壊的メソッドも？
    * 現在 Stage 2 プロポーザル
* 「先にコピー」はいつの間にか古くなっている可能性が高いので最新情報をウオッチしよう

### String.cooked
* テンプレートタグ関数
    * 文字列の連結を自前で実装するのは大変
* Stage 1 プロポーザル
* 「何もしない」タグ関数
* タグ関数を実装するときは連結部分を手書きしがちだがいつの間にか不要になる可能性が高い

### まとめ
* JSの進化に伴って常識は変化する
* 今の「仕方ない」は未来の「古い」
* [TC39](https://tc39.es/ja/)は注目

---

## フリートーク
※以下発言者名は敬称略

* 今日のセッションでcolor-contrastは衝撃的だった(uhyo)
    * フロントエンドエンジニアの知識の「質」も問われていきそう(uhyo)
* 今このブラウザで使える/使えないが重要視されているが、一部のブラウザだけの機能でも突っ込むことはあるか？(uhyo)
    * 個人的には実行できる環境ではどんどん入れていきたい(よしこ)
* 統一的な環境よりも開発側の環境が影響しそう(potato4d)
* dialogタグはアニメーションはJSのみでしかできない？
    * CSSアニメーションでもできるはず(Alan)
* translate, scale, rotateのプロパティ化 → 順番によって変わるか？
    * わからない(よしこ)
    * 試してみても変わらなかった。仕様を別途確認する(よしこ)
* CSS用にもPolyfill入れてますか？
    * 使っていない(よしこ)
    * 普通のフォールバックでいけるものはそれでいく、それ以外は使わない(Alan)
    * パフォーマンスで問題がありそうなので使わない(uhyo)
* iOS Safariのサポート基準はどうしている？
    * 2年位サポート必要というのはある(Alan)
    * Analyticsを見つつ全体にマッチしているかを考えながら調整(Alan)
* :focus-visibleのsupportサンプルはめっちゃいいなと感じた(よしこ)
    * このケースならすぐ対応できるのでぜひやってほしい(A)
* :focus-withinも便利だが :focus-visible-withinがほしい(よしこ)
    * :hasでできるようになるのでは(Alan)
* 配列の非破壊系は早く来てほしいですね(potato4d)
* explicit-resource-managementに注目している(uhyo)
* 全く実装されるかどうかもわからないCSSで気になる機能があれば
    * css-exclusions-module(uhyo)
        * ただし2015年で(ドラフトのまま)止まっている
    * :hasは来ないと思っていた(が来た)ので意外と来るものかも(potato4d)

---

## 所感
* 今回の勉強会では
    * これから使っていけそうなもの
    * 将来使えるようになっていきそうなもの
    * 将来使えるようになればおもしろいもの

  があったのですが、どれも面白そうなものばかりで使ってみたいと感じました。

* 特に、よしこさんのセッションで出てきたものについては(gapなど)すぐ使えるものもあるので積極的に活用していきたいと思います。
* また、この資料だけだと使い方がわからないというスタッフも多いかと思うので、(今回取り上げたものに限らず新しいものについては)実際に使う段になったら勉強会/説明会などを開いていこうかと思います。
