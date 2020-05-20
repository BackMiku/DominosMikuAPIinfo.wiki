### Client-side request info

```
GET https://www.dominos.jp/json/W003/version.json
    Host: www.dominos.jp
    Authorization: Basic ZG9taW5vMjAxMDppUGhvbmU=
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
    "statusC": 0, // integer
    /* if 1, checks [DPDominosAPIVersion delegate respondsToSelector:versionIsInvalid], and if false, returns
    (in human terms, checks if we can raise an error if the version is invalid) */
    "limitVersion": 0.0 // float
    /* should always be set to current version (1.15)
    if greater than current version tells you to update
    if lesser than current version tells you to update and says it's invalid*/
}
```