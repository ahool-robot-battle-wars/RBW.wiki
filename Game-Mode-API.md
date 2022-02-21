# H.Game Mode API.

## [x] H-001 GameMode list
     GET /api/v1/gameMode/list
### Description: 
    เรียกข้อมูล Gamemode
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| limit|limit default  10| |
| page|page default 0| |

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Game Mode",
    "data": {
        "count": 1,
        "gameMode": [
            {
                "_id": "620f3e01b2cf3bd9b31c7e74",
                "created_at": "2022-02-18T06:34:41.72Z",
                "desciption": {
                    "en": "en",
                    "th": "th"
                },
                "matchId": "620e1399991e66463c3d85e9",
                "modeName": {
                    "en": "en",
                    "th": "th"
                }
            }
        ],
        "limit": 10,
        "page": 1,
        "perPage": 0
    }
}
```

## [x] H-002 Game Mode Get
     GET /api/v1/gameMode/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Match
### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Return Game Mode",
    "data": {
        "gameMode": {
            "_id": "620f3e01b2cf3bd9b31c7e74",
            "created_at": "2022-02-18T06:34:41.72Z",
            "desciption": {
                "en": "en",
                "th": "th"
            },
            "matchId": "620e1399991e66463c3d85e9",
            "modeName": {
                "en": "en",
                "th": "th"
            }
        }
    }
}
```

