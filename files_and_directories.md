# ファイルとディレクトリ構成について
Mackun WebはViewにReactを利用しており、Flux実装としてReduxを使っているためReduxの機能別にディレクトリを切っている。ReactやReduxを理解していない場合は別途勉強すること。


## ディレクトリ構成
### Redux関連
* actions    : ActionとAction Creatorに関するファイルを格納する
* components : Dumb Componentに関するファイルを格納する(redux,actionをimportしないComponent)
* constants  : Actionの識別子として利用する定数を定義するファイルを格納する
* containers : Smart Componentに関するファイルを格納する(redux,actionをimportする Component)
* reducers   : Reducerに関するファイルを格納する
* store      : Storeに関するファイルを格納する

### Webpack関連
* webpack.config.js: npmやjsのモジュール管理やESLintの実行には使うWebpackの設定ファイル
* このプロジェクトでは現在Webpackに以下のことを任せている
 - BabelによるES6及びJSXのES5トランスパイル
 - npm, 自作JavaScriptのモジュール管理
 - トランスパイル前のESLintの実行
 - 開発サーバ構築(Webpack-dev-server)
 - Webpack-dev-serverによるファイルの差分監視とホットロード

現状タスクランナーは必要としていないので、gulpやGruntは導入していないが必要性があれば入れて頂きたい。

### Node.js関連
* node_modules: npmでインストールしたNode.jsのモジュール格納ディレクトリ
* package.json


### ESLint関連
* .eslintrc   : JavaScriptのLintintingツールの設定はここで行う。現在はES6の記法に準拠(必要があれば変えること)


## 参考
### Reactについて
* [Getting Started | React](https://facebook.github.io/react/docs/getting-started.html)

### Reduxについて
* [Basics | Redux](https://rackt.github.io/redux/docs/basics/index.html)
* [Usage with React | Redux](https://rackt.github.io/redux/docs/basics/UsageWithReact.html#smart-and-dumb-components)
* [Smart and Dumb Components — Medium](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
* [Container Components — Medium](https://medium.com/@learnreact/container-components-c0e67432e005)
* [Reduxの設計で気をつけるところ - なっく日報](http://yukidarake.hateblo.jp/entry/2015/09/18/204023)

