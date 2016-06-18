# POST /image.json

## 説明

画像のURLを渡すことで、その画像からLGTMを生成します。

## パラメータ

|パラメータ|必須？|説明|
|:--|:--|:--|
|url|Y|LGTM画像を生成する元画像のURL|

## サンプルリクエスト

URL

```
http://lgtmoon.herokuapp.com/image.json
```

Body

```
{"url": "http://splatoon.nintendo.com/assets/icons/share_icon.jpg"}
```

## サンプルレスポンス 

生成予定のLGTM画像のURLが返ってきます。

```
{"url":"http://lgtmoon.herokuapp.com/images/1291"}
```
