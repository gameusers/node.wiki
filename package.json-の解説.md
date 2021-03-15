# package.json
[package.json](https://github.com/gameusers/node/blob/main/package.json) のスクリプトと導入されているパッケージについて解説します。
<br><br>

## scripts
npm run *** で実行されるコマンドです。start のみ run は不要。
<br>

* ### mongo-express:start

    MongoDB の GUI ツールである mongo-express を起動します。Docker で開発環境を構築した場合はこのコマンドで起動する必要はありません。mongo-express はコンテナを起動するだけで利用できます。

* ### dev

    開発時に利用するサーバー起動コマンドです。--max-old-space-size=4096 この部分の最後の数値を変えることで Node.js のメモリの利用料を増減させられます。 詳しくは[こちらの解説](https://github.com/gameusers/node#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A1%E3%83%A2%E3%83%AA%E9%87%8F%E3%81%AB%E5%90%88%E3%82%8F%E3%81%9B%E3%82%8B)を確認してください。

* ### build

    本番用のビルドを行います。開発用と違って軽快に動くので、スピードを試してみたい方は実行してみてください。

* ### start

    本番用のビルドでサーバーを起動します。npm run build の後に npm start を実行する必要があります。

* ### production:start

    Game Users の本サイトではこのコマンドでサーバーを起動しています。[forever](https://github.com/foreversd/forever) でデーモン化して永続的に実行するためです。開発時に入力する必要はありません。

* ### format

    Prettier というコードフォーマッターで、すべてのファイルをフォーマットします。コミット前には必ずフォーマットを行ってください。お使いのエディターで Prettier の拡張機能が存在している場合はそちらを利用してください。