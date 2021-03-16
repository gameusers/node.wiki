[package.json](https://github.com/gameusers/node/blob/main/package.json) のスクリプトと導入されているパッケージについて解説します。
<br><br>

## scripts
npm run *** で実行できるコマンドです。start のみ run は不要。
<br>

* ### mongo-express:start

    MongoDB の GUI ツールである mongo-express を起動します。Docker で開発環境を構築した場合はこのコマンドで起動する必要はありません。コンテナを起動するだけで利用できます。

* ### dev

    開発時に利用するサーバー起動コマンドです。--max-old-space-size=4096 この部分の最後の数値を変えることで Node.js のメモリ利用量を増減させられます。 詳しくは[こちらの解説](https://github.com/gameusers/node#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A1%E3%83%A2%E3%83%AA%E9%87%8F%E3%81%AB%E5%90%88%E3%82%8F%E3%81%9B%E3%82%8B)を確認してください。

* ### build

    本番用のビルドを行います。開発用と違って軽快に動くので、スピードを試してみたい方は実行してみてください。

* ### start

    本番用のビルドでサーバーを起動します。npm run build の後に npm start を実行する必要があります。

* ### production:start

    Game Users の本サイトではこのコマンドでサーバーを起動しています。[forever](https://github.com/foreversd/forever) でデーモン化して永続的に実行するためです。開発時に入力する必要はありません。

* ### format

    [Prettier](https://prettier.io/) というコードフォーマッターで、すべてのファイルをフォーマットします。コミット前に必ずフォーマットを行ってください。お使いのエディターで Prettier の拡張機能が存在している場合は、そちらを利用してもらうと楽かもしれません。
<br><br>


## dependencies
利用しているパッケージです。
<br>

* ### [@emotion/babel-plugin](https://github.com/emotion-js/emotion/tree/master/packages/babel-plugin)

    スタイルシートを記述するためのライブラリの emotion で利用します。[.babelrc](https://github.com/gameusers/node/blob/main/.babelrc) に設定を書きます。おそらく必要なんだと思いますが、導入時のことを忘れてしまったので、もしかしたら不要かもしれません。

* ### [@emotion/react](https://emotion.sh/docs/introduction#react)
    emotion 用。React で利用する際に必要です。

* ### [@emotion/styled](https://emotion.sh/docs/introduction#react)
    emotion 用。上に同じです。const Button = styled.button この書き方（[styled-components](https://styled-components.com/) 形式）で書く際に必要なのですが、使用していないので不要かもしれません。

* ### [@icons-pack/react-simple-icons](https://github.com/icons-pack/react-simple-icons)
    Twitter、Facebook、Instagram、YouTube など、有名なサービスや企業の SVG アイコンを利用する際のパッケージです。[Simple Icons](https://simpleicons.org/)

* ### [@material-ui/core](https://material-ui.com/)
    React のデザイン済みコンポーネント集です。

* ### [@material-ui/icons](https://material-ui.com/components/material-icons/)
    1000 以上のアイコンが使えるようになります。

* ### [accept-language-parser](https://github.com/opentable/accept-language-parser)
    HTTP リクエストの accept-language ヘッダを解析して、品質順に並べられた言語オブジェクトの配列を生成します。現在は日本語のみなので利用していませんが、多言語化する際に必要になると思います。

* ### [bcryptjs](https://github.com/dcodeIO/bcrypt.js)
    パスワードをハッシュ化する際に利用しているパッケージです。

* ### [chalk](https://github.com/chalk/chalk)
    ターミナルの出力に色をつけることができます。
    ```
    console.log(chalk`
      _id: {green ${_id}}
    `);
    ```

* ### [connect-mongo](https://github.com/jdesboeufs/connect-mongo)
    Express で MongoDB のセッションを扱う際に必要。新しいバージョンになりましたが、新バージョンに対応した書き方がわからなかったので、旧バージョンのまま利用しています。

* ### [cookie-parser](https://github.com/expressjs/cookie-parser)
    Express 用。Cookie ヘッダを解析し、Cookie 名をキーにしたオブジェクトを req.cookies に格納します。オプションとして、秘密の文字列を渡して署名付きクッキーのサポートを有効にすることもできます。この場合、他のミドルウェアが使用できるように req.secret を割り当てます。

* ### [cpx](https://github.com/mysticatea/cpx)
    OS に依存しないファイルのコピーを行うことができます。

* ### [csrf](https://github.com/pillarjs/csrf)
    CSRFトークンを作成し、検証も行います。

* ### [express](http://expressjs.com/)
    Node.js のフレームワーク。

* ### [express-session](https://github.com/expressjs/session)
    Express 用。セッションを扱う際に利用します。

* ### [form-data](https://github.com/form-data/form-data)
    読み取り可能な「multipart/form-data」ストリームを作成するライブラリです。他のウェブアプリケーションへのフォーム送信やファイルアップロードに使用できます。

* ### [imagemin](https://github.com/imagemin/imagemin)
    画像を圧縮します。

* ### [imagemin-gifsicle](https://github.com/imagemin/imagemin-gifsicle)
    imagemin のプラグイン。GIF 画像用。

* ### [imagemin-mozjpeg](https://github.com/imagemin/imagemin-mozjpeg)
    imagemin のプラグイン。JPEG 画像用。

* ### [imagemin-pngquant](https://github.com/imagemin/imagemin-pngquant)
    imagemin のプラグイン。PNG 画像用。

* ### [imagemin-svgo](https://github.com/imagemin/imagemin-svgo)
    imagemin のプラグイン。SVG 画像用。

* ### [jimp](https://github.com/oliver-moran/jimp)
    画像をリサイズする際に利用しています。

* ### [js-cookie](https://github.com/js-cookie/js-cookie)
    クッキーを扱うためのシンプルで軽量な JavaScript API。

* ### [keycode](https://github.com/timoxley/keycode)
    キーボードのキーによって処理を変えたいときに利用します。

* ### [lodash](https://lodash.com/)
    ユーティリティー関数を集めたライブラリです。

* ### [mkdirp](https://github.com/isaacs/node-mkdirp)
    ディレクトリを作成できます。

* ### [moment](https://momentjs.com/)
    日時の操作を行います。

* ### [mongo-express](https://github.com/mongo-express/mongo-express)
    MongoDB 用。データベースを可視化する GUI ツールです。データベースの構成を確認する際に便利です。

* ### [mongoose](https://mongoosejs.com/)
    MongoDB 用。MongoDB にスキーマを設定できるようにします。

* ### [multer](https://github.com/expressjs/multer)
    Multer は主にファイルのアップロードに使われる multipart/form-data を扱うための node.js のミドルウェアです。

* ### [next](https://nextjs.org/) / [日本語ドキュメント](https://nextjs-ja-translation-docs.vercel.app/)
    Next.js は非常に高機能な React 用のフレームワークです。サーバーサイドレンダリング、ファイルベースルーティング機能が利用できます。webpack の設定を細かく書かなくていいのも楽です。

* ### [next-offline](https://github.com/hanford/next-offline)
    このパッケージを使うことで、PCやスマートフォンなどに Game Users をインストールできるようになります。

* ### [node-cron](https://github.com/node-cron/node-cron)
    Node.js の Cron です。定期的に処理を実行できるようになります。push 通知の送信に利用しています。

* ### [nodemailer](https://nodemailer.com/)
    メールを送信できるようになります。

* ### [notistack](https://www.iamhosseindhv.com/notistack)
    ページ上の通知に利用する snackbar を表示させることができます。キューに追加していけるので複数の通知を順番に表示することができます。

* ### [nprogress](https://github.com/rstacruz/nprogress)
    Ajax アプリケーション用のスリムなプログレスバー。Google、YouTube、Medium にインスパイアされています。

* ### [passport](http://www.passportjs.org/)
    Node.js のログイン用ミドルウェアです。ID とパスワードのログインに加えて、Facebook、Twitter、Google などのアカウントもログインに利用できるようになります。

* ### [passport-local](https://github.com/jaredhanson/passport-local)
    passport 用。基本的な ID とパスワードでのログインを実装できます。

* ### [rc-pagination](https://react-component.github.io/pagination)
    ページネーション（ページの切り替え機能）を提供してくれるパッケージです。

* ### [react](https://ja.reactjs.org/)
    ユーザインターフェース構築のための JavaScript ライブラリ。

* ### [react-autosize-textarea](https://github.com/buildo/react-autosize-textarea)
    改行に合わせて高さの変わるテキストエリアを利用できます。

* ### [react-dom](https://ja.reactjs.org/docs/react-dom.html)
    React をインストールする際に一緒に入れた気がしますが、現在も変わらず必要なのでしょうか？

* ### [react-google-recaptcha-v3](https://github.com/t49tran/react-google-recaptcha-v3)
    ログイン、アカウント作成時に reCAPTCHA を導入しています。

* ### [react-intl](https://formatjs.io/docs/getting-started/installation/)
    多言語化する際に利用します。現在は日本語のみで動いていますが、将来的なことを見越して入れています。

* ### [react-linkify](http://tasti.github.io/react-linkify/)
    テキスト内に URL が存在している場合、リンクタグに変換できます。

* ### [react-measure](https://github.com/souporserious/react-measure)
    React コンポーネントの高さ、横幅を計測できます。

* ### [react-modal-video](https://appleple.github.io/react-modal-video/)
    YouTube などの動画をモーダルウィンドウで開くことができます。

* ### [react-scroll](https://github.com/fisshy/react-scroll)
    ページの任意の場所にスクロールできます。

* ### [react-spring](https://github.com/pmndrs/react-spring)
    アニメーションライブラリです。スクロールに合わせてヘッダーを移動させるために利用しています。

* ### [rimraf](https://github.com/isaacs/rimraf)
    ファイルやディレクトリを削除できます。

* ### [simple-react-lightbox](https://github.com/michelecocuccio/simple-react-lightbox)
    画像をまとめてモーダルウィンドウで表示させることができます。

* ### [swiper](https://github.com/nolimits4web/Swiper)
    スライダー機能を実装できます。トップページのカード、各ページに表示されているフィードのスライドに利用しています。

* ### [twitter](https://github.com/desmondmorris/node-twitter)
    Twitter で Tweet を行えます。公式 Twitter の投稿に利用しています。

* ### [unstated-next](https://github.com/jamiebuilds/unstated-next)
    React の State 管理ライブラリです。以前に Redux を使ったことがあるのですが、記述量が多すぎるのでシンプルなこちらを採用してみました。

* ### [validator](https://github.com/validatorjs/validator.js)
    バリデーションライブラリです。バリデーション時にストリング型であることが求められます。

* ### [web-push](https://github.com/web-push-libs/web-push)
    プッシュ通知の送信が行えます。

* ### [winston](https://github.com/winstonjs/winston)
    [ログ](https://github.com/gameusers/node/tree/main/log)の保存に利用しています。ログとして必要な情報がすべて保存できているかわかりません。

* ### [zxcvbn](https://github.com/dropbox/zxcvbn)
    パスワードの強度を計測できます。アカウント作成時、ログインパスワード変更時に、強度が低すぎるパスワードは弾くようにしています。
<br><br>


## devDependencies
開発用に利用しているパッケージです。
<br>

* ### [prettier](https://prettier.io/)
    コードフォーマッターです。

* ### [pretty-quick](https://github.com/azz/pretty-quick)
    Prettier 用。変更されたファイルのみフォーマットします。コミット前に自動でフォーマットがかかる設定にしたかったのですが、設定がうまく行きませんでした。お手数ですが、エディターの Prettier 拡張機能を利用するか、コミット前に npm run format を入力してください。