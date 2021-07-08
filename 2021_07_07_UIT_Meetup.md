# UIT Meetup vol. 13 『知っておきたいFront-end Toolingの今』

![UIT Meetup vol.13](https://connpass-tokyo.s3.amazonaws.com/thumbs/8c/61/8c61aa59db034843e8105e4e58c86757.png)

2021.07.07.(Wed.) 19:00〜21:00  
オンライン開催

https://uit.connpass.com/event/216043/

進行： 玉田晃寛さん（LINE）

## アイスブレイク (おさらい Front-end Tooling)
玉田晃寛さん  
LINE 株式会社 Front-End Dev 6 チーム

https://speakerdeck.com/line_developers/review-of-front-end-tooling

### 概要
* 事前アンケートの結果
    + Vite/Snowpackについて → 知っているが使ったことはない
    + toolingで得られる利点 → 開発環境
    + toolingで問題になる点 → 周りにアドバイスしてくれる人がいない
        - このイベントがアドバイスになれば嬉しい
    + toolingでを使いたいか → イベントを見て判断したい
* Webpack以降のさまざまなビルド/バンドルツール、ライブラリについてざっくりと紹介
    + Webpackの功罪
    + esbuildの衝撃
    + SWC
    + Sucrase
    + Vite：Rollupとの連携
    + Snowpack：Webpackの流れ
    + ESM
    + Deno
    + ESM CDN

## 15分でわかった気になるVite
慶島亜門さん  
LINE Growth Technology UIT1チーム

https://speakerdeck.com/line_developers/explain-vite-in-15-minutes

### 概要
* vitejs.dev をベースにしつつViteを超ざっくりと紹介
    + 15分でわかった気にさせる
* Viteとは
* Viteは何をしているのか
    + Dependency Pre-bundling
    + Bare module importを書き換える
    + TypeScriptのトランスパイル(ただし型チェックなし)
    + Buildの最適化
    + etc...
* 他のバンドラーと比べると
    + Snowpackとの比較
    + Webpackとの比較
* FAQ(現状と課題)
    + まだまだ発展途上という印象
    + vue-cliとの両立

## JSモジュールの歴史とSnowpack
三好康介さん  
LINE 株式会社 Front-End Dev 10 チーム

https://speakerdeck.com/line_developers/history-of-js-module-and-snowpack

### 概要
* JavaScriptのモジュール形式、バンドラの歴史
* Snowpackの紹介
    + npmライブラリをESM形式に変換する「ビルドツール」
* メリットとデメリット
    + 設定がシンプル、キャッシュが効きやすい
    + 一方でまだまだ採用実績が少ない、現在はまだ移行が難しい
* 現状、まとめ
    + 改良が速いピッチで進んでいる(ついて行けないくらい)
    + 現状ではSnowpackでビルド時間を短縮しつつ、プロダクト環境では一つにバンドルという出力
    + 将来どれほど有力なツールになるかは未知数

## ツールの成長の歴史とこれから求められるもの
hiroppyさん(@about_hiroppy)  
株式会社ソウゾウ

https://slides.hiroppy.me/tools-history-and-future

### 概要
* これまでのフロントエンドツールの歴史、そして今後
* Node.jsは12歳になりました
    + 12年間の間に2度の分裂あり
    + 今後はweb platformへの親和性を高める、ESM対応など？
* Package manager
    + yarnができるまで
    + node_modulesの肥大化
* Bundlers
    + 10年で変化が大きかった
    + webpackが2014年に登場
    + バンドル以外の機能も求められている
    + 早くするための工夫
* Frontend Build Tools
* Toolchain
    + linter + formatter + transpiler + bundler
    + romeが流行る未来はあるのか？
* deno
    + rome + node.js のようなもの
    + 今後どれだけ流行るかが鍵 
* 安定性は上がってきた
* 今後はUXがよくならないと定着しない

## 所感
* 今回のセッションから受けた印象として以下を感じました。
    + 脱Webpack
    + node_modulesの肥大化を何とかしたい
    + ESMが定着していくか？
* もちろん今の業務ではWebpackやnode_modulesががっつり定着してしまっているので脱却は難しいですが、新しいプロジェクトなどで試していく価値はありそうです。
* 個人的にはViteを試したいところですが、これもVue3がデフォルトなのでちょっと導入までのハードルは高いかもしれません。
* 今後の開発環境をどうしていくかを考えるきっかけとなり、有意義な勉強会でした。