# 2. Mockup API.

## [x] 2.1 Mockup
    GET /api/v1/mockup/{id}
### Description: 
    เรียกข้อมูล mockup
### Params:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| id|id for request| NO|
### Returns:
```json
{
    "data":{
           "mockup":{
                "_id":"619b824bcdc4c75037362955"
            },
    },
    "isSuccess": true,
    "message":"success Return Mockup"
}
```

### Returns Fail:
```json
{
    "data": {
         "error":"mockupId Not Found", 
    },
   "isSuccess": false,
  "message":"Fail Return Setting Backend"
}
```