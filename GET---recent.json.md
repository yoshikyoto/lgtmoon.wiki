# GET /recent.json

## 説明

最近生成されたLGTM画像のURLを、新しいものから20件取得します

## リクエストパラメータ

なし

## サンプルリクエスト

```
http://lgtmoon.herokuapp.com/recent.json
```

## curl

```
curl 'http://lgtmoon.herokuapp.com/recent.json' -X GET -H 'content-type: application/json'
```

## サンプルレスポンス

```
{
  "images":[
    {"url":"http://lgtmoon.herokuapp.com/images/1291"},
    {"url":"http://lgtmoon.herokuapp.com/images/1290"},
    {"url":"http://lgtmoon.herokuapp.com/images/1289"}
  ]
}
```