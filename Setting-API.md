# 1. Setting API.

## [x] 1.1 Setting Backend
    GET /api/v1/setting/backend
### Description: 
    เรียกข้อมูล Setting ให้ Backend 

### Returns:
```json
{
    "data":{
           "settingBackend":{
            },
    },
    "isSuccess": true,
    "message":"success Return Setting Backend"
}
```

### Returns Fali:
```json
{
    "data": {
         "error":"Fail " 
    },
   "isSuccess": true,
  "message":"Fail Return Setting Backend"
}
```

## [x] 1.2 Setting Game
    GET /api/v1/setting/game
### Description: 
    เรียกข้อมูล Setting จาก Backend 

### Returns:
```json
{
    "data":{
           "settingGame":{
            },
    },
    "isSuccess": true,
    "message":"success Return Setting Backend"
}
```

### Returns Fali:
```json
{
    "data": {
         "error":"Setting Backend Not Found" 
    },
   "isSuccess": false,
   "message":"Fail Return Setting Backend"
}
```