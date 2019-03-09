DockerでPostgreSQLを立てて開発する

起動

```sh
docker-compose up -d
```

接続

```sh
psql -U postgres -h 127.0.0.1 # localhostだとダメなので注意
```

Create database

```sh
createdb lgtmoon -O postgres -U postgres -h 127.0.0.1
psql -U postgres -h 127.0.0.1 lgtmoon < sql/create.sql
```

