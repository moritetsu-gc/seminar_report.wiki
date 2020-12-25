# Front-End Study #2「Performance Tuning in depth」

2020.12.15.(Tue.) 19:30〜22:05

オンライン開催

進行：potato4d氏 ( [@potato4d](https://twitter.com/potato4d) / LINE )

https://forkwell.connpass.com/event/194828/

## 基調講演「メタ・パフォーマンスチューニング」
古川 陽介 氏（[@yosuke_furukawa](https://twitter.com/yosuke_furukawa)）

株式会社リクルート シニアソフトウェアエンジニア

Node.js 日本ユーザーグループ代表

https://speakerdeck.com/yosuke_furukawa/metapahuomansutiyuningu

### 概要
* 一口に「パフォーマンス」といってもいろいろある、そして基準も変わっていく
* 前半はGoogleの提唱する「Web Vitals」について
* 後半は何のためにパフォーマンスが大事か、そしてどうしていけばよいかについて

### セッション後のQA
* これからチューニングしていく場合、まずどこから改善すべきか
  * 見える化が一番早い
  * Lighthouse/PSI
  * 当然そればかりでは良くないが最初の一歩としては良い
* 上司の理解を得るには
  * 草の根活動的に盛り上げる
  * SEOをダシにする
  * 競合を指標にする
* 立ち上げ時、価値検証時の意識は
  * 本当は立ち上げ初期から意識したほうがいい
  * 下げるのは簡単、上げるのは難しい
  * 開発者としては常に磨いていく、事業側はバランスを取っていく
 
## セッション1「Web フロントエンドのパフォーマンスと、WebAssembly。期待できることと、できないこと。」
chikoski 氏（[@chikoski](https://twitter.com/chikoski)）

WebAssembly Night の主催者

https://speakerdeck.com/chikoski/festudy02-wasm

### 概要
* WebAssemblyの簡単な紹介と事例
* WebAssemblyでパフォーマンスが改善できるのか
  * パフォーマンスが改善するケース、しないケースの紹介
  * 単純なJavaScriptとWebAssemblyの比較
  * 使用上の注意

### セッション後のQA
* 実際に使う場面は身近なところでもあるか
  * 既にある多言語のライブラリの機能を使いたい場合
  * gzip圧縮、画像変換
  * 工数短縮
  * きれいなコードを速くしたい時に
  * エコシステム寄り
* 画像処理で使われがちなのはライブラリの豊富さ、CPU/GPU選定なども影響しているのか
  * 演算処理でCPUを使ったほうが速い場合
  * GPU処理とのトレードオフ
* WebAssembly.instantiateStreamingが有効なシチュエーションは？
  * 初回起動時

## セッション2「高速なメディアを実現させるための戦略と戦術」
Ryoma Abe 氏（[@arayaryoma](https://twitter.com/arayaryoma)）

日本経済新聞社 日経電子版フロントエンドチーム

https://docs.google.com/presentation/d/1ZE_95-mflu2yhzEdnYLorXLD2xK_ncjS3DSC6T_d8jc/edit#slide=id.ga7eaabf21f_2_67

### 概要
* 日経電子版のパフォーマンス改善で取り組んだことについての事例紹介
  * 特にCDN(fastly)での取り組みについての内容が多かった
  * fastly以外の取り組み(lazy-load、SSR)についても少々

### セッション後のQA
* ダイナミックなコンテンツのキャッシュ戦略は事故が怖いが、fastlyの使い方が上手いと感じた
  * クライアントサイドからcookieがfastlyに送られる
  * varyヘッダをつけてキャッシュが有効か判断
* 記事の追記が入ったときなど
  * 以前記者から指摘もあったが編集時にfastlyへのソフトパージなどを自動で行うようにするなど工夫している

## 所感
* 普段の開発ではなかなかパフォーマンスを考えた開発に手を回せていないので、今回の内容はいずれも今後パフォーマンスを考えながらの開発をしていく上で参考になりました。
* 基調講演
  * これまではPageSpeed Insightsやlighthouseを中心にパフォーマンスを計測していましたが、それだけではダメ、今後基準は変わっていくということを痛感しました。
  * 「ユーザーのためのパフォーマンス」という言葉がズシリと響いています。
* セッション1
  * WebAssemblyはこれまでSPAIAチームでは採用しておらず(←してないですよね？)今後も採用するケースは少ないかと思います。あるとすれば外部との連携でバイナリファイルを活用する場合でしょうか。
  * JSとの比較では平均的に速くなるわけではないものの、ばらつきが少ないというのは注目すべき点です。
* セッション2
  * SPAIAもメディアということもあり、このセッションは個人的に注目していました。
  * が、結局は「CDNすごいね」的な内容が大半でした。もちろんパフォーマンス向上にCDNの設計は重要ではありますが。
* 今回の内容も踏まえつつ「ユーザーのためのパフォーマンス」を心がけて開発を進めていきます。

## 次回
Front-End Study #3「『当たり前』をつくりだすWebアクセシビリティ」

https://forkwell.connpass.com/event/198726/

2021.1.13(Wed.)
