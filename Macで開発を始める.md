# Java 8 のインストール

Java 8 でないとダメなので注意

```
brew cask install adoptopenjdk8
brew install homebrew/cask-versions/adoptopenjdk8
```

* https://qiita.com/thankkingdom/items/044df23bc66a2ca67810

# Scala/sbtのインストール

```
brew install sbt
```

# ImageMagickのインストール

```
https://localhost:9000/images/2
```
# 起動

```
sbt run
```

# 参考ページ

* Mac OSXのBrewでscala環境インストール - Qiita
  * https://qiita.com/umeneri/items/666ff425a11b3dc2022b


# PostgreSQL周りの設定

インストールされているか確認

```
ls /usr/local/var/postgres*
```

PostgreSQLのインストールと起動

```
$ brew install postgresql
$ postgres --version
postgres (PostgreSQL) 9.5.3

$ initdb /usr/local/var/postgres9.5.3 -E utf8
$ postgres -D /usr/local/var/postgres9.5.3 &
$ pg_ctl -D /usr/local/var/postgres9.5.3 start
```

ログイン方法

```

```

停止方法

```
$ pg_ctl -D /usr/local/var/postgres9.5.3 stop
```

データベース一覧確認

```
psql -l
```

ユーザーの作成(postgresユーザーを作るとします)

```
$ createuser -P postgres
Enter password for new role:
Enter it again:
```

作成したユーザー名を `conf/application.conf` に書きます。

DBの作成

```
$ createdb lgtmoon -O postgres
```

テーブルの作成

```
$ psql -U postgres lgtmoon < sql/create.sql
```

# configの準備

```
$ cp conf/application.conf.sample conf/application.conf
```

# 起動

```
$ ./activator run
```

http://localhost:9000/

# Httpsでの起動

```
./activator run -Dhttp.port=disabled -Dhttps.port=9443
```

# Heroku

Heroku CLI のインストール

ログイン

```
heroku login
```

リモートリポジトリの追加

```
heroku git:remote -a lgtmoon
# 確認
git remote -v
# heroku が追加されている
```

deployブランチの準備

```
git checkout master
git pull origin master
git checkout -b deploy
git pull heroku master
```

deployブランチをデプロイしてみる（慎重にやること）

```
git push heroku deploy:master
```

