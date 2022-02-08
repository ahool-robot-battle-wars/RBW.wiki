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
        "count": 8,
        "limit": 1,
        "page": 8,
        "perPage": 0,
        "robots": [
            {
                "_id": "61f778539ef741bc19eb9de4",
                "buleDiamond": 800,
                "created_at": "2022-01-31T05:49:07.904Z",
                "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
                "fileAccessBundles_android": "",
                "fileAccessBundles_ios": "",
                "fileAccessBundles_windows": "",
                "fileimagesMetaDatalot1": "61f7a0a9037e25f63e239cca.jpg",
                "fileimageslot1": "61f778539ef741bc19eb9de2.jpg",
                "grade": "A",
                "isActive": true,
                "maxHp": 54500,
                "metaDataCurrentId": "61f7a0a9037e25f63e239ccc",
                "modelStageVersion": 0,
                "robotDetail": {
                    "en":"",
                    "th": ""
                },
                "robotKey": "smoker",
                "robotMetaDataName": "Smoker",
                "robotMetaDataVersion": 1,
                "robotName": {
                    "en": "Smoker",
                    "th": ""
                },
                "shoulderSlot_a": "M",
                "shoulderSlot_b": "M",
                "shoulderSlot_c": "M",
                "shoulderSlot_d": "M",
                "size": "M",
                "speed": 100,
                "updated_at": "2022-02-03T02:20:13.326Z",
                "vioDiamond": 1400000
            },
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
            "_id": "61f778539ef741bc19eb9de4",
            "buleDiamond": 800,
            "created_at": "2022-01-31T05:49:07.904Z",
            "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
            "fileAccessBundles_android": "",
            "fileAccessBundles_ios": "",
            "fileAccessBundles_windows": "",
            "fileimagesMetaDatalot1": "61f7a0a9037e25f63e239cca.jpg",
            "fileimageslot1": "61f778539ef741bc19eb9de2.jpg",
            "grade": "A",
            "isActive": true,
            "maxHp": 54500,
            "metaDataCurrentId": "61f7a0a9037e25f63e239ccc",
            "modelStageVersion": 0,
            "robotDetail": {
                "en": null,
                "th": null
            },
            "robotKey": "smoker",
            "robotMetaDataName": "Smoker",
            "robotMetaDataVersion": 1,
            "robotName": {
                "en": "Smoker",
                "th": ""
            },
            "shoulderSlot_a": "M",
            "shoulderSlot_b": "M",
            "shoulderSlot_c": "M",
            "shoulderSlot_d": "M",
            "size": "M",
            "speed": 100,
            "updated_at": "2022-02-03T02:20:13.326Z",
            "vioDiamond": 1400000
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
