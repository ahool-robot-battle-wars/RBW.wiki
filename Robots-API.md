# D. Robot API.

## [x] D-001 Robots list
     GET /api/v1/robots/list
### Description: 
    เรียกข้อมูล Robots

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robot",
    "data": {
        "count": 2,
        "limit": 10,
        "page": 1,
        "perPage": 0,
        "robots": [
            {
                "_id": "61e0de90b417292419468199",
                "created_at": "2022-01-18T08:11:23.635Z",
                "fileAccessBundles_android": "",
                "fileAccessBundles_ios": "",
                "fileAccessBundles_windows": "",
                "fileimageslot1": "61e63351a4183cba9aaea167.jpg",
                "isActive": true,
                "metaDataCurrentId": "61ea511d6f346fc292be033e",
                "modelStageVersion": 1.1,
                "robotDetail": {
                    "en": "robot1",
                    "th": ""
                },
                "robotKey": "robot1",
                "robotName": {
                    "en": "robot1",
                    "th": ""
                },
                "updated_at": "2022-01-21T08:02:12.82Z",
               "metaDataCurrent" :  {
                   "_id" : "61ea511d6f346fc292be033e",
                   "robotId" : "61e0de90b417292419468199",
                   "speed" : 1.0,
                   "maxHp" : 1.2,
                   "created_at" : "2022-01-21T06:22:21.625Z"
               }
    

            },
            {
                "_id": "61ea54986f346fc292be0374",
                "created_at": "2022-01-21T06:37:12.822Z",
                "fileAccessBundles_android": "",
                "fileAccessBundles_ios": "",
                "fileAccessBundles_windows": "",
                "fileimageslot1": "61ea54986f346fc292be0372.jpg",
                "isActive": true,
                "modelStageVersion": 1,
                "robotDetail": {
                    "en": "",
                    "th": ""
                },
                "robotKey": "robot2",
                "robotName": {
                    "en": "robot2",
                    "th": ""
                }
            }
        ]
    }
}
```

## [x] D-004 Robots Get
     GET /api/v1/robots/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Robots
### Returns:
```json
{
    "isSuccess": true,
    "message": "success Return Robot",
    "data": {
        "robots": {
            "_id": "61e0de90b417292419468199",
            "created_at": "2022-01-18T08:11:23.635Z",
            "fileAccessBundles_android": "",
            "fileAccessBundles_ios": "",
            "fileAccessBundles_windows": "",
            "fileimageslot1": "61e63351a4183cba9aaea167.jpg",
            "isActive": true,
            "metaDataCurrentId": "61ea511d6f346fc292be033e",
            "modelStageVersion": 1.1,
            "robotDetail": {
                "en": "robot1",
                "th": ""
            },
            "robotKey": "robot1",
            "robotName": {
                "en": "robot1",
                "th": ""
            },
            "updated_at": "2022-01-21T08:02:12.82Z",
            "metaDataCurrent" :  {
                   "_id" : "61ea511d6f346fc292be033e",
                   "robotId" : "61e0de90b417292419468199",
                   "speed" : 1.0,
                   "maxHp" : 1.2,
                   "created_at" : "2022-01-21T06:22:21.625Z"
            }
        }
    }
}
```


## [x] D-005 Robots Meta Data Update All Version 
     GET /api/v1/robotsMetaData/update/allVersion
### Description: 
    อัพเดทข้อมูล Robots Robots MetaData
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
|Version |Version| |
|robotId[] |Robots Select Array| |
|selectAll |Select All Robot| |

### Returns:
```json
{
    "isSuccess": true,
    "message": "success Update Robot Meta Data All",
    "data": {}
}
```
