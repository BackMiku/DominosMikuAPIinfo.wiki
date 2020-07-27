This just displays a static list of images on the homepage. Used for e.g. Buy One Pizza Get One Free offers.

### Client-side request info


```
GET http://localhost:3000/json/W003/campaign.json
    Host: localhost
    Authorization: Basic ZG9taW5vMjAxMDppUGhvbmU= // domino2010:iphone
    Accept-Encoding: gzip, deflate
    Content-Type: application/json
    Accept-Language: en-us
    Accept: application/json
    Connection: keep-alive
    Proxy-Connection: keep-alive
    User-Agent: domino/1.15 CFNetwork/758.5.3 Darwin/15.6.0
```

### Analysis of expected response based on reverse-engineering the app

```jsonc
{
    "statusC": 0, // boolean, if true call campainSucceeded if else call campainFailed,
    "campaigns": [
        {
            "imageUrl": "" // url relative to /json/W003, any occurences of jpg are replaced with png so make sure this leads to a png
        }
    ]
}
```