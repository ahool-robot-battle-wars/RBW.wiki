# E.  Meta Datas API.

## [x] E-001 Meta Datas list
     GET /api/v1/metaDatas/list
### Description: 
    เรียกข้อมูล  Meta Data
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| limit|limit default  10| |
| page|page default 0| |
| robotId|RobotId| |

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Meta Datas",
    "data": {
        "count": 8,
        "limit": 10,
        "page": 1,
        "perPage": 0,
        "metaDatas": [
            {
                "_id": "61f7a0a9037e25f63e239ccc",
                "buleDiamond": 800,
                "created_at": "2022-01-31T08:41:13.706Z",
                "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
                "fileAccessBundles_android": "",
                "fileAccessBundles_ios": "",
                "fileAccessBundles_windows": "",
                "fileimageslot1": "61f7a0a9037e25f63e239cca.jpg",
                "grade": "A",
                "maxHp": 54500,
                "robotId": "61f778539ef741bc19eb9de4",
                "metaDataName": "Smoker",
                "metaDataVersion": 1,
                "shoulderSlot_a": "M",
                "shoulderSlot_b": "M",
                "shoulderSlot_c": "M",
                "shoulderSlot_d": "M",
                "size": "M",
                "skill": "S",
                "speed": 100,
                "vioDiamond": 1400000
            },
           
        ]
    }
}
```

## [x] E-002 Meta Datas Get
     GET /api/v1/metaDatas/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Meta Data 
### Returns:
```json
{
    "isSuccess": true,
    "message": "success Return Robot Meta Data",
    "data": {
        "metaDatas": {
            "_id": "61f7a0a9037e25f63e239ccc",
            "buleDiamond": 800,
            "created_at": "2022-01-31T08:41:13.706Z",
            "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
            "fileAccessBundles_android": "",
            "fileAccessBundles_ios": "",
            "fileAccessBundles_windows": "",
            "fileimageslot1": "61f7a0a9037e25f63e239cca.jpg",
            "grade": "A",
            "maxHp": 54500,
            "robotId": "61f778539ef741bc19eb9de4",
            "metaDataName": "Smoker",
            "metaDataVersion": 1,
            "shoulderSlot_a": "M",
            "shoulderSlot_b": "M",
            "shoulderSlot_c": "M",
            "shoulderSlot_d": "M",
            "size": "M",
            "skill": "S",
            "speed": 100,
            "vioDiamond": 1400000
        }
    }
}
```

