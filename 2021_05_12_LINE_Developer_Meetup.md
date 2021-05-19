# LINE Developer Meetup #72 - Vue.js

![LINE Developer Meetup](https://connpass-tokyo.s3.amazonaws.com/thumbs/2b/85/2b85817d7194423a2699dddc9d045849.png)

* 2021.05.12.(Wed.) 18:00〜20:10
* オンライン開催
* 進行：joohoun songさん
* https://line.connpass.com/event/210163/

## Vue.js 日本ユーザーグループ取り組みについて紹介
Vue.js Community - Kazupon / 土屋浩平 / nal / kia king

### 概要
* Vue.js 日本ユーザーグループが最近取り組んでいる活動についての紹介
* 最近はイベント班 / ワークショップ班 / 翻訳版の各班ごとに活動している

#### イベント班
* 月1のオンラインMTG
* v-tokyoの企画
* v-tokyoオンラインMeetuo #13
  * 6/16(水)19:00〜21:00
  * Vite特集
  * 参加費無料(メドピア様ご支援)

#### ワークショップ班
* Vue.js初学者、デザイナー向けハンズオン
  * 手軽さを広めたい
  * 現場に近い開発環境のチュートリアルがほしい
* 作っているもの
  * 環境構築ドキュメント
  * サンプルアプリ
* 最終的にはインタラクティブなコンテンツにしたい

#### 翻訳班
* Vue.jsエコシステム全体の翻訳活動
* 翻訳活動改善のための開発
  * 差分検知「che-tsumi」

#### 共通
* 協力者絶賛募集中

## How to development library to Vue 3
花谷 拓磨さん / LINE株式会社

https://speakerdeck.com/line_developers/how-to-development-library-for-vue-3

### 概要
* Vue3.0がリリースされて半年以上経つが、いまだに2.xと3.xが混在する状況
  * 現状では8割以上がv2ベース
* どちらをサポートしていくべきか？
  * 今後開発していく場合のおすすめ方針、選択肢
  * 両立/移行していくための方法、注意点および考慮すべき点

## Ready for Nuxt.js 3
Changjoo Parkさん / Vue.js-Korea

https://docs.google.com/presentation/d/1ZIzCC4_xE6N4yBDD4jnVZVOIUa7LGmtMPo_S8f3blFc/edit#slide=id.p

### 概要
* Nuxt.jsの概要および利点
* Nuxt.js3の紹介
  * 新エンジンNitro
  * 利点
  * 課題点
  * 先行して3の機能を使う方法

## Vue.js 向けピボットテーブルライブラリ「vue-pivot-table-plus」

坂口 達彦さん / LINE株式会社

https://speakerdeck.com/line_developers/vue-pivot-table-plus

### 概要
* Vue.js向けのピボットテーブルコンポーネントであるvue-pivot-tableをforkして開発したvue-pivot-table-plusの事例紹介
* 現在はLINE社内のデータ分析ツールへの導入で利用しているが、OSSとしてgithub公開
* 開発の過程、課題点、公開後の反響、今後どうしていくかの展望について

実際のソースコードは下記からダウンロード可能  
https://github.com/line/vue-pivot-table-plus

元となったvue-pivot-tableはこちら  
https://github.com/Click2Buy/vue-pivot-table

## Vue with Vite
Kazupon / Vue.js-Japan

https://speakerdeck.com/kazupon/vue-with-vite

### 概要
* Vue.jsを開発したEvan You氏が新たに開発したフロントエンド開発ツール「Vite」(読み方：ヴィート)の紹介
* Viteの特徴
* 正式リリース(ver.2)で新しくなった点
* Vue CLIとの違いを以下の観点から解説
  * プロジェクト作成
  * Dev server立ち上げ
  * ビルド
  * プラグイン
  * 開発環境
  * ライブラリビルド→出力

## 所感
* LINEやVue.jsコミュニティで活躍されているエンジニアの話を聞くことができ、またVue.js3に関する最新技術の情報を知ることができて有意義な勉強会でした。
* Vue3に移行していきたいとも考えていましたがまずIE11切る方を先にしないといけないのでそこをどう進めていくかが検討課題です(Vue3はIE11非対応)。
* Viteは基本Vue3ベースですがVue2やレガシー環境にはプラグインで対応可能なので余裕ができたときに試すのもありかと思います。
  - ただしサポート環境が整備されていないのでまだまだこれからといったところです。
* Changjooさんによる韓国語のセッションは日本語同時通訳のクオリティがものすごく高くて驚きました。