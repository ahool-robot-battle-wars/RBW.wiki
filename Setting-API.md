# 1. Setting API.

## [x] 1.1 
    GET /api/v1/setting/backend
### Description: 
    เรียกข้อมูล Setting จาก Backend 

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
         "error":"" 
    },
   "isSuccess": true,
   "message":"Fail Login with Manual"
}
```