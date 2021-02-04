***
[1. MincraMagicsの導入方法](#MincraMagicsの導入方法)
   - [1.1. MySQLの設定](#MySQLの設定)
   - [1.2. Dataファイルの追加](#Dataファイルの追加)
***

# MincraMagicsの導入方法
MincraMagicsが動作する環境設定の方法を説明します。
尚、Spigotサーバーの設置とMySQLのインストールを前提としています。
また、プラグインのjarファイルについては各自でクローン・ビルドをお願いします。  

## MySQLの設定
1. 任意の名前のデータベースを作成してください。
2. MincraMagicsを導入したサーバーを起動し、./plugins/MincraMagics/mincra.propertiesを生成してください。(自動です)
3. mincra.properties内に以下の情報を記述してください。

```
// データベースのアドレス
// jdbc:mysql://<URL?>/<データベース名>
MySQL_url=jdbc:mysql://localhost/mincra

// MySQLに登録したユーザー
MySQL_user=root

// ログインパスワード
MySQL_password=iiyokoiyo
```

4. サーバーを再起動し、正常にデータベースが動作しているかをテストしてください。  
例) `/mcr cooltime USERNAME set 10`と入力し、すぐにログアウトする。再度ログインしたとき、クールタイムが残っていれば成功。

## Dataファイルの追加
1. developブランチのdataディレクトリ内のファイルを全て`./MincraMagics/data/`にクローンしてください。  
[/data/](../tree/develop/MincraMagics/data)
2. サーバーを起動し、正常にファイルが読み込まれているかを確認してください。  
起動時のログに`複数個のアイテム登録が登録された`などの旨が表示されていれば導入成功です。