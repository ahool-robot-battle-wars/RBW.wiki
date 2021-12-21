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

### Returns Fail:
```json
{
    "data": {
         "error":"Fail Return Setting Backend" 
    },
   "isSuccess": false,
  "message":"Fail Return Setting Backend"
}
```

## [x] 1.2 Setting App1
    GET /api/v1/settingApp1
### Description: 
    เรียกข้อมูล Setting จาก Backend App1

### Returns:
```json
{
    "data":{
           "settingApp1":{
              "_id": "61c16bb61b7c1ffd07821d03",
             "version": 1
            },
    },
    "isSuccess": true,
    "message":"Success Return Setting App1"
}
```

### Returns Fail:
```json
{
    "data": {
         "error":"Setting Backend Not Found" 
    },
   "isSuccess": false,
   "message":"Fail Return Setting Backend"
}
```

## [x] 1.3 Setting Language Backend
    GET /api/v1/settingLanguageBackend
### Description: 
    เรียกข้อมูล Setting ภาษาให้ Backend 

### Returns:
```json
{
    "data":{
            "settingLanguageBackend": {
            "_id": "61bfe2501b7c1ffd077b5fa2",
             "version":1
       }
    },
    "isSuccess": true,
    "message":"success Return Setting Language Backend"
}
```

### Returns Fail:
```json
{
    "data": {
         "error":"Fail Return Setting Language Backend" 
    },
   "isSuccess": false,
  "message":"Fail Return Setting Backend"
}
```

## [x] 1.4 Setting Language App1
    GET /api/v1/settingLanguageApp1
### Description: 
    เรียกข้อมูล Setting ภาษาจาก App 

### Returns:
```json
{
    "data":{
           "settingLanguageApp1": {
            "_id": "61c158341b7c1ffd078219ef",
            "version": 1
        }
    },
    "isSuccess": true,
    "message":"success Return Setting Language App1"
}
```

### Returns Fail:
```json
{
    "data": {
         "error":"Setting Backend Not Found" 
    },
   "isSuccess": false,
   "message":"Fail Return Setting Language App1"
}
```