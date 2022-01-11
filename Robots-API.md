# D. Setting API.

## [x] D-001 Robots list
     GET /api/v1/robot/list
### Description: 
    เรียกข้อมูล Robots

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robots",
    "data": {
        "count": 0,
        "robots": [
        ],
        "limit": 10,
        "page": 1,
        "perPage": 0
    }
}
```

## [x] D-002 Robots Create
     POST /api/v1/robots/create
### Description: 
    เรียกข้อมูล Robots
### Json data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| robotKey|unique key| NO|
| robotName|Object multi language| NO|
| robotDetail|Object multi language| NO|
| fileimageslot1|สี่เหลี่ยมจตุรัส   dir media/images| |
| modelStageVersion|ทศนิยม| |
| fileAccessBundles_iOS |part media/ios| |
| fileAccessBundles_Android |part media/android| |
| metaData|speed decimal/maxHp decimal| NO|
| isActice|bool| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robots Create ",
    "data": {
        "robot": {

        }
    }
}
```


## [x] D-002 Robots Create
     POST /api/v1/robots/create
### Description: 
    เรียกข้อมูล Robots
### Json data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| robotKey|unique key| NO|
| robotName|Object multi language| NO|
| robotDetail|Object multi language| NO|
| fileimageslot1|สี่เหลี่ยมจตุรัส   dir media/images| |
| modelStageVersion|ทศนิยม| |
| fileAccessBundles_iOS |part media/ios| |
| fileAccessBundles_Android |part media/android| |
| metaData|speed decimal/maxHp decimal| NO|
| isActice|bool| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Create Robots",
    "data": {
        "robot": {
        }
    }
}
```


## [x] D-003 Robots Update
     POST /api/v1/robots/update/:id
### Description: 
    เรียกข้อมูล Robots
### Json data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| robotKey|unique key| NO|
| robotName|Object multi language| NO|
| robotDetail|Object multi language| NO|
| fileimageslot1|สี่เหลี่ยมจตุรัส   dir media/images| |
| modelStageVersion|ทศนิยม| |
| fileAccessBundles_iOS |part media/ios| |
| fileAccessBundles_Android |part media/android| |
| metaData|speed decimal/maxHp decimal| NO|
| isActice|bool| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robots",
    "data": {
        "robot": {
        }
    }
}
```

## [x] D-005 Robots Get
     GET /api/v1/robots/get/:id
### Description: 
    เรียกรายละเอียดข้อมูล Robots
### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robots",
    "data": {
        "robot": {
        }
    }
}
```