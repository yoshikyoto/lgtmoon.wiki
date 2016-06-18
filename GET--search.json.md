# GET /search.json

グーグル画像検索APIを利用し、キーワードに合致した画像を10件取得します。

## リクエストパラメーター

|パラメータ|必須？|説明|
|:---|:---|:---|
|keyword|Y|検索キーワード|

## サンプルリクエスト

```
http://lgtmoon.herokuapp.com/search.json?keyword=splatoon
```

### curl

```
curl 'http://lgtmoon.herokuapp.com/search.json?keyword=splatoon' -X GET -H 'content-type: application/json'
```

## サンプルレスポンス

```
{
  "images":[
    {"url":"http://splatoon.nintendo.com/assets/icons/share_icon.jpg"},
    {"url":"https://upload.wikimedia.org/wikipedia/en/3/3e/2717093-spratoonbox.jpg"}
  ]
}
```
