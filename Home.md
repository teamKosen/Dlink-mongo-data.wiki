Welcome to the Dlink-mongo-data wiki!

2021/7/12
## データベース設定方法
参考url
* https://qiita.com/yanoojapan/items/91d4090b263cef7af4e8 
* https://kageura.hatenadiary.jp/entry/2018/01/15/MongoDB%E3%81%AEImport%E3%83%BBExport%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99

以下ターミナルで行います
1. mongo起動する

`$ mongo`

2. kanjiデータベース作成
データベースを切り替えます。
存在しないデータベースのコレクションでドキュメントを挿入した時にデータベースとコレクションが自動作成されます。

`> use kanji`

確認コマンド
`db`

3.collectionを作成
ローカルのMongoDBに渡すのであれば、そんなに難しいものは無いです。[--db]で対象のDB [--collection]で作成するコレクション、[--file]で対象のjsonを指定します。

`mongoimport --db kanji --collection shopdatas --drop --file shopdatas.json`

2021/7/18
補足

jsonファイルの名前の付け方
<collection名>_<version情報>.json

2021/9/7
補足

上のコマンドでjsonファイルのインポートに失敗する場合は以下のコマンドを試してみる。

`mongoimport --db dbName --collection collectionName --jsonArray --drop --file jsonfile.json`