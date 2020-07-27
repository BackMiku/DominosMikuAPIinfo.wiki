Used to check for and optionally force updates.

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
    /* set to 1 if you want to force the update message, otherwise it uses the check below and update is optional */
    "limitVersion": 0.0 // float
    /* should always be set to current version (1.15)
    if greater than current version tells you to update */
}
```