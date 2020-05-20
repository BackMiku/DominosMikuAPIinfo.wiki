### Client-side request info

```
GET https://www.dominos.jp/json/W003/wallpaper/wallpaper115.json
    Host: www.dominos.jp
    Authorization: Basic ZG9taW5vMjAxMDppUGhvbmU= // domino2010:iPhone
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
    "limited_start_date": "yyyy-MM-dd HH:mm:ss", // Asia/Tokyo time
    "limited_end_date": "yyyy-MM-dd HH:mm:ss",
    "pages": [{
        "page_id": 0, // integer
        "groups": [{
            "get_message": "string_of_unknown_purpose",
            "caption": "unknown",
            "group_id": 0, // integer
            "is_limited": 0, // integer, used as boolean probably
            "unlock_info": {}, // dictionary
            "items": [{
                "ipn5_thumb_url": "thumbnail URL for iPhone 5 screen", // whether to use 4 or 5 is determined by [DPScreenState is4inch] which calls [UIScreen mainScreen].bounds
                "ipn4_thumb_url": "thumbnail URL for iPhone 4 screen", // if that >= 568.0, use iPhone 5 values
                "ipn5_wallpaper_url": "wallpaper URL for iPhone 5 screen", // else, use iPhone 4 values
                "ipn4_wallpaper_url": "thumbnail URL for iPhone 4 screen" // [DPMikuWallpaperItem setThumbUrl] and [DPMikuWallpaperItem setWallpaperUrl] are called for the appropriate URLs
            }]
        }]
    }],
    "limited_groups": [{
        //also same schema as group above
        "unlock_info": {
            "type": 0 // integer, 0 probably means not
            "value": 0 // integer, if type is 1 then it looks for this key and compares it to the output of [DPMikuWallpaperManager _purchaseAmountLimited]
            "start_date": "see date format above",
            "end_date": "see date format above", // if type is 2 then it looks for start_date and end_date as well as value and compares value to [DPMikuWallpaperManager _purchaseAmountWithStartDateStr:start_date withEndDateStr:end_date], which i don't care enough about to reverse
        }
    }]
}
```