# Nuxt.js 公式ドキュメント日本語翻訳ガイド

ようこそ！このリポジトリは Nuxt.js 公式ドキュメントを日本語に翻訳するための TODO を管理しているリポジトリです。

翻訳プロジェクトに貢献してくださる方は、以下の内容をご一読ください。

## 貢献方法

### Step 1. 翻訳対象 Issue を選択する

1. GitHub Issues から [`help wanted` ラベルが付いている Issue](https://github.com/vuejs-jp/ja.nuxtjs.org/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)（= アサインされていない Issue です）を選択します。
1. 選択した Issue で「翻訳やります！」的なコメントで宣言します :raising_hand:（[`vuejs-jp/ja.nuxtjs.org` のメンテナ](https://github.com/vuejs-jp/ja.nuxtjs.org/wiki#vuejs-jpjanuxtjsorg-%E3%81%AE%E3%83%A1%E3%83%B3%E3%83%86%E3%83%8A)は、GitHub の assign 機能で self assign で OK）

### Step 2. 翻訳する

1. [nuxt/nuxtjs.org](https://github.com/nuxt/nuxtjs.org) リポジトリをフォークします
1. master ブランチからトピックブランチを作成します
1. 翻訳します
1. コミットして
1. フォークした自分のリポジトリに Push します
1. `nuxt/nuxtjs.org:master` ブランチに対してプルリクエストを送ります
1. レビューで指摘事項があれば修正等の対応をします
1. レビューで OK ならばマージされて内容がデプロイされてドキュメントに反映されます :tada:

翻訳で分からないことがあれば遠慮なくメンテナに聞いてください

### 翻訳について

- 基本的に [JTF日本語標準スタイルガイド（翻訳用）](https://www.jtf.jp/tips/styleguide) に準拠しています。
- ただし [Vue.js 公式サイト日本語翻訳ガイド](https://github.com/vuejs/jp.vuejs.org/blob/lang-ja/CONTRIBUTING.md) に合わせて一部変更します。
  - [翻訳のゆらぎ & トーン](https://github.com/vuejs/jp.vuejs.org/blob/lang-ja/CONTRIBUTING.md#%E7%BF%BB%E8%A8%B3%E3%81%AE%E3%82%86%E3%82%89%E3%81%8E--%E3%83%88%E3%83%BC%E3%83%B3) の項を参照してください。

### コミットについて

- 一ファイル丸ごと翻訳する場合や翻訳範囲が広い場合は、翻訳対象の原文のみのコミットをまず作成いただけると助かります。
- 原文のままになっているドキュメントは原文が最新かどうか確認いただけると助かります。

### プルリクエストの作成について

- プルリクエストのタイトルにプレフィックス `docs(ja):` を付けてください
- プルリクエスト冒頭でメンテナ @inouetakuya @aytdm @53able にメンションを飛ばしてください
- `resolve https://github.com/vuejs-jp/ja.nuxtjs.org/issues/xxx` といった形式で該当する Issue へのリンクを記載してください
  - このような形式でリンクを記載すると GitHub の機能により、プルリクエストがマージされたときに、対応する Issue がクローズされて助かります :pray:

## vuejs-jp/ja.nuxtjs.org のメンテナ

* @inouetakuya
* @aytdm
* @53able

## 参考

このドキュメントは [Vue.js 公式サイト日本語翻訳ガイド](https://github.com/vuejs/jp.vuejs.org/blob/lang-ja/CONTRIBUTING.md) を参考に作成しました。
