
### Draft

設計案

- [クラス企画のアイデア](https://github.com/13J-Programmers/4J-class-project/blob/master/doc/ideas.md)
- [ゲームの設計](https://github.com/13J-Programmers/4J-class-project/blob/master/doc/design.md)

### Design

- [Three.js](http://threejs.org/)（JavaScriptライブラリ）を用いたWebGLによる3Dレンダリング
- [Node.js](https://nodejs.org/en/) でサーバーサイドの処理を行う
- [Heroku](https://www.heroku.com/) 上で動作する
- [GitHub flow](https://gist.github.com/Gab-km/3705015) の手順で作業する
- Push時に [Circle CI](https://circleci.com) に自動でテストとデプロイをさせる

### Environment

- [Git](https://git-scm.com/)（バージョン管理ツール）
- [Node.js](https://nodejs.org/en/)（ネットワークアプリケーションを構築するためのプラットフォーム）
- ゲーム側で使うNode.jsパッケージ
    - [Babel](https://babeljs.io/)（ES6 => ES5 への変換）
    - [Mocha](https://mochajs.org/) (test framework)
- サーバ側で使うNode.jsパッケージ
    - [Express](http://expressjs.com/) (web framework)
    - [Jade](http://jadelang.net/) (template language for writing HTML)
