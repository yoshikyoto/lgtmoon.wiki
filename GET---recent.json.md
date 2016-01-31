# GET /recent.json

## Description
Get recent 20 (at most) LGTM image URLs recenlty generated.

## Sample Request

```
http://lgtmoon.herokuapp.com/recent.json
```

## Sample Response

```
{
  "images":[
    {"url":"http://lgtmoon.herokuapp.com/images/1291"},
    {"url":"http://lgtmoon.herokuapp.com/images/1290"},
    {"url":"http://lgtmoon.herokuapp.com/images/1289"}
  ]
}
```