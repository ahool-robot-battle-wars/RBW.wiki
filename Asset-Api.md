# F. Asset API.

## [x] F-001 asset list
     GET /api/v1/asset/list
### Description: 
    เรียกข้อมูล Asset
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| limit|limit default  10| |
| page|page default 0| |

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Asset",
    "data": {
        "asset": [
            {
                "_id": "620dfd658be977863d6a567c",
                "android": "android",
                "assetBundleName": "assetBundleName",
                "created_at": "2022-02-17T07:46:45.843Z",
                "ios": "ios",
                "linux": "linux",
                "name": {
                    "en": "th",
                    "th": "en"
                },
                "type": "type",
                "windows": "windows"
            }
        ],
        "count": 1,
        "limit": 10,
        "page": 1,
        "perPage": 0
    }
```

## [x] F-002 Asset Get
     GET /api/v1/asset/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Asset
### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Return Asset",
    "data": {
        "asset": {
            "_id": "620dfd658be977863d6a567c",
            "android": "android",
            "assetBundleName": "assetBundleName",
            "created_at": "2022-02-17T07:46:45.843Z",
            "ios": "ios",
            "linux": "linux",
            "name": {
                "en": "th",
                "th": "en"
            },
            "type": "type",
            "windows": "windows"
        }
    }
}
```

