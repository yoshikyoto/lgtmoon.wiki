なんかDBいっぱい！整理したい！って場合に整理する手順

herokuのwebにログインするとCLIから接続する方法がわかるのでそれを利用して接続。普通にpasswordとか使って接続することもできる。

```
psql -h hostname -U username -d database --password
```

テーブルを見る

```
\d
```

テーブルのスキーマを見る

```
\d image
 id           | bigint                      |           | not null | nextval('image_id_seq'::regclass)
 content_type | character varying(32)       |           | not null |
 created_at   | timestamp without time zone |           | not null | now()
 status       | smallint                    |           | not null |
 bin          | bytea                       |           |          |
```

適当にデータ見る

```
select id,status from image order by created_at desc limit 5;

select id,status from image where status = 1 order by created_at desc limit 5;
```

不要なデータ消す

```
delete from image where status = 0;
```

herokuのページからrestart all dynos