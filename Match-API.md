# G.Match API.

## [x] G-001 Match list
     GET /api/v1/match/list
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
    "message": "Return Match",
    "data": {
        "count": 1,
        "limit": 10,
        "match": [
            {
                "_id": "620f0f3f6d2b5915928c5cd2",
                "created_at": "2022-02-18T03:15:11.799Z",
                "mapIds": [
                    "620e1399991e66463c3d85e9"
                ],
                "matchTime": 1,
                "maxPlayer": 1,
                "starPlayer": 0,
                "team": 1
            }
        ],
        "page": 1,
        "perPage": 0
    }
}
```

## [x] G-002 Match Get
     GET /api/v1/match/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Match
### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Return Match",
    "data": {
        "match": {
            "_id": "620f0f3f6d2b5915928c5cd2",
            "created_at": "2022-02-18T03:15:11.799Z",
            "mapIds": [
                "620e1399991e66463c3d85e9"
            ],
            "matchTime": 1,
            "maxPlayer": 1,
            "starPlayer": 0,
            "team": 1
        }
    }
}
```

