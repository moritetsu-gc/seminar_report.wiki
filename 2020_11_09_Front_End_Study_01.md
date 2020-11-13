# Front-End Study #1「Cloud Native時代のフロントエンド」

2020.11.9.(Mon.) 19:30〜22:15
オンライン開催

https://forkwell.connpass.com/event/190313/

進行：poteto4d氏 ( [@poteto4d](https://twitter.com/poteto4d) / LINE )

## 基調講演「『フロントエンド領域』を再定義する」

mizchi 氏（[@mizchi](https://twitter.com/mizchi)）
株式会社PLAID フロントエンドエンジニア

https://speakerdeck.com/mizchi/hurontoendoling-yu-wozai-ding-yi-suru

### 概要

* フロントエンドの進化と最近の流行
  * 特にNode.js、Next.js、CDN Edge Workerへフォーカスした内容
* フロントエンドの領域の変化、拡がり
* Cloudflare workersの紹介、それによって何ができるか

### セッション後のQA

* Denoは使えるか？
  * まだメモリリークなどあって時間がかかりそう
* OGPのためのSSRは？
  * 動的に生成すれば最小コストで作れるようになることを期待できるかも
* GraphQLどう？
  * オーバーキルな感も
  * でかいpayloadの一部転送には向いているが……
* Rustの使い方
  * エンドユーザーが使うことは想定していない
  * CPU heavyなところが置き換えられていくのでは
* SSG、GatsbyとNextどっち？
  * Gatsby嫌いになった
  * プラグイン作るのがめんどくさい
* GraphQLとTSが若干カニバっているところもある



## スポンサーLT(1)

Forkwell 重本 湧気さん

* ソニーと協力して行っているコミュニティ支援活動の紹介



## セッション1「フロントエンド開発者も知っておきたい AWS Lambda とサーバーレス」

西谷 圭介 氏（[@Keisuke69](https://twitter.com/Keisuke69)）
Manager, Specialist Solutions Architect
Amazon Web Service Japan K.K.

https://speakerdeck.com/keisuke69/serverless-for-frontend-developers

### 概要

* AWS Lambdaを使ってフロントエンドエンジニア向けのサーバーレス
* AWSの各サービスと連携した活用法

### セッション後のQA

* AmplifyでCodeXXX系でのCI/CDが楽になるか？
  * なるケースも多い
* AppSyncを使うメリット
  * Amplifyとの組み合わせで使いやすくはなる
* SPAでアセット配信時のメンテナンスモード切替の場合おすすめ方法は？
  * ちょっとすぐに思いつかない、ごめんなさい
* Amplify、Appsyncなどで負荷の限界の感覚値は？
  * アプリの状況や実装によって変わってくるので自分で計測することをおすすめする
  * セーフガードとして制限はかかっているが設定可能



## スポンサーLT(2)

###  「CloudNative×デザインで日本のDXを推進」

伊藤忠テクノソリューションズ(CTC) Buildサービス推進チーム：チーム長
神原 宏行氏

* Buildサービス推進チームの取り組みの紹介

* ただ、mmhmmを使って登壇者が喋りながらカーソルとして移動していたのでセッションに集中できない人が続出でした(笑)



## セッション2「STUDIOのデザインツールとホスティングの仕組み」

甲斐 啓真 氏（[@keimakai1993](https://twitter.com/keimakai1993)）
STUDIO Inc. CPO / Founder

https://docs.google.com/presentation/d/1w-fKrIEraOtqWIvUpj_wasevoymvWvEwnF3pKxGnVP8/edit#slide=id.p

## 概要

* STUDIO( https://studio.design/ja )の紹介
  * デモ
  * これまでの歩み
* フロントエンドとインフラ構成(GCP)
* 将来搭載予定の機能

### セッション後のQA

* Lighthouseの変遷：最初からスナップショットを取ろうとしていたのか？
  * ちょっとずつ点を上げていこうと考えながらキャプチャ取っていた
* Travis CI以外で社内で他のCIへ移行する話はあるか？
  * ある
* headだけSSRはOGPのためか？
  * yes
* CMS の共同編集インフラは
  * Firestore
* multitenancyを一つのFirebaseテーブルで管理しているか、それともいくつかに分割か？
  * 基本的には1つ
* 将来的に複雑なアプリケーションを作れるようにしたいなどあるか
  * データを扱ったり編集できるようにしたい
  * APIからのデータを表示したり返したり



## アフタートーク

* Firebase/Firestoreで実験したがリアルタイム性はいいが応答性が悪かった。どこで使うのが良いか(mizchi氏)
  * 単体のサイトとしては辛い共同編集ツールとしては便利(甲斐氏)
  * プロトタイピング的なものは使う(poteto4d氏)
  * 処理時間と滞在時間次第(poteto4d氏)
* AWSではでかい管理画面でSPAばかり需要が上がっているがどうしている(mizchi氏)
  * マイクロサービスなのでそれを踏まえた管理画面をつくっている(西谷氏)
  * 細かい修正が毎日入って地味に変わり続けている



## 所感

* フロントエンドを謳っていたものの、内容はCloudの話が中心でした。
* ただ、基調講演でmizchi氏も触れていたようにフロントエンドの領域がどんどん拡がっているので、Cloudの技術についても積極的に触れて考えてないといけないことを痛感しました。
* セッション2つはAWSとGCP。いまSPAIAがAWS、SiTestがGCPを使っていますが、今後もAWS/GCPはさまざまなサービスで活用されていくであろうことを感じさせる内容でした。
* なお、Front-End Studyは今後も月1回ペースで開催予定とのことです。第2回は12/15にパフォーマンスをテーマにして開催されます。
  https://forkwell.connpass.com/event/194828/

