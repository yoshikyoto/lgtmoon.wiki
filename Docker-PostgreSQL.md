DockerでPostgreSQLを立てて開発する

起動

```sh
docker-compose up -d
```

接続

```sh
psql -U postgres -h 127.0.0.1 lgtmoon --password# localhostだとダメなので注意
```

Create database

```sh
createdb lgtmoon -O postgres -U postgres -h 127.0.0.1
psql -U postgres -h 127.0.0.1 lgtmoon < sql/create.sql
```

insert

```sql
insert into image(content_type, status, bin) values('', 1, '');
```

コネクション数を見る

```sql
SELECT * FROM pg_stat_activity;
```