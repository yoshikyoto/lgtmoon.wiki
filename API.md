# GET /recent.json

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

# GET /search.json

Get 10 (at most) image URLs from Google search.

## Sample Request

```
http://lgtmoon.herokuapp.com/search.json?keyword=splatoon
```

## Sample Response

```
{
  "images":[
    {"url":"http://splatoon.nintendo.com/assets/icons/share_icon.jpg"},
    {"url":"https://upload.wikimedia.org/wikipedia/en/3/3e/2717093-spratoonbox.jpg"}
  ]
}
```
