# Scalaのインストール

TODO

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