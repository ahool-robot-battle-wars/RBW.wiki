# A. Authentication API.

## [x] A-001 Login Manual
    POST /api/v1/auth/manual/login
### Description: 
    ส่ง username password ที่สมัครไว้แล้ว เพื่อเข้าสู่ระบบ 
### Status: 
    Waitting Check 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|username form register| NO|
| password|password form register| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "success Login with Manual",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoibWFudWFsIiwidXNlcklkIjoiNjIwMzNjNDRiODQyYzAxOWUzMTg1ZjFjIn0.lbqB-LqRfszKrHkRgLU640IjX1oxzHPqiA_5lAqZVOM",
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$Ox5NRxxBbQgKuNkOOMO.gOh6LA/0iQLEejMslMwRTDXFuQXASGw0u",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-09T04:02:30.324133472Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
         "error":"username or password Invalid" 
    },
   "isSuccess": false,
   "message":"Fail Login with Manual"
}
```
## [x] A-002 Register Manual
    POST /api/v1/auth/manual/register
### Description: 
    ส่งข้อมูลต่างๆ เพื่อสมัครสมาชิกเพื่อเข้าเกมส์
### Status: 
    Waitting Check (สมัครได้แล้วแต่ยังไม่ส่งเมลย์)
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email | email|NO|
| username |username 8 character |NO|
| password | set password 8 character text,number and special character|NO|
| name |name|NO|
| tel|tel number 10 character ||
| dateOfBirth|dateOfBirth format dd/mm/yy||
### Returns Success:
```json
{
    "isSuccess": true,
    "message": "success Register with Manual",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoibWFudWFsIiwidXNlcklkIjoiNjIwMzNjNDRiODQyYzAxOWUzMTg1ZjFjIn0.lbqB-LqRfszKrHkRgLU640IjX1oxzHPqiA_5lAqZVOM",
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$Ox5NRxxBbQgKuNkOOMO.gOh6LA/0iQLEejMslMwRTDXFuQXASGw0u",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-09T04:02:30.324133472Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"username,email,password is required" 
    },
   "isSuccess": false,
   "message":"Fail Register with Manual"
}
```
## [x] A-003 Confirm Email User Manual
    POST /api/v1/auth/manual/confirmEmail
### Description: 
    เมื่อสมัครสมาชิกรับ email นำ pin ที่ได้รับมายืนยัน
### Status: 
    Waitting Check(ยังส่งเมลย์ไม่ได้) 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email|email form register for confirm| NO|
| pin|pin for confirm| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "success Confirm Email",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoibWFudWFsIiwidXNlcklkIjoiNjIwMzNjNDRiODQyYzAxOWUzMTg1ZjFjIn0.lbqB-LqRfszKrHkRgLU640IjX1oxzHPqiA_5lAqZVOM",
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$Ox5NRxxBbQgKuNkOOMO.gOh6LA/0iQLEejMslMwRTDXFuQXASGw0u",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-09T04:02:30.324133472Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"Email Not Found",
     "code":404
    },
   "isSuccess": true,
   "message":"Fail Forgot Password"
}
```

## [x] A-004 Link User Manual
    POST /api/v1/auth/manual/linkUser
### Description: 
    เพิม Username password บัญชีเข้าสู่ระบบประเภท Manual กรณีเข้าสู่ระบบแบบอื่นไว้แล้ว
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|username for login| NO|
| password|password for login| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Link User Manual",
    "data": {
        "player": {
            "_id": "62020d83ece88cf36cce2dfb",
            "created_at": "2022-02-08T06:28:19.293Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62020d83ece88cf36cce2dfa"
        },
        "user": {
            "_id": "62020d83ece88cf36cce2dfa",
            "isVerified": true,
            "pin": "185060",
            "tel": "",
            "email": "sanan48@gmail.com",
            "password": "$2a$04$OUFEfw6rnBFrmnTzqKsYXuX.1551JkWaiMXjieQgc.MvC8DO/DG5e",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "103012409061888563170",
            "googleEmail": "sanan48@gmail.com",
            "dateOfBirth": "",
            "lastTypeLogin": "google",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:29:35.371Z",
            "verifyDate": "2022-02-08T06:28:19.292Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"username,password is already",
     "code":400
    },
   "isSuccess": false,
   "message":"Fail Link User with Manual"
}
```

## [x] A-005 Unlink User Manual
    POST /api/v1/auth/manual/unlinkUser
### Description: 
    เพิม Username password บัญชีเข้าสู่ระบบประเภท Manual กรณีเข้าสู่ระบบแบบอื่นไว้แล้ว
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|username form register | NO|
| password|password form register | NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Unlink User Manual",
    "data": {
        "player": {
            "_id": "62020d83ece88cf36cce2dfb",
            "created_at": "2022-02-08T06:28:19.293Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62020d83ece88cf36cce2dfa"
        },
        "user": {
            "_id": "62020d83ece88cf36cce2dfa",
            "isVerified": true,
            "pin": "185060",
            "tel": "",
            "email": "sanan48@gmail.com",
            "password": "",
            "name": "อัศนันท์ วิเชียร",
            "username": "",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "103012409061888563170",
            "googleEmail": "sanan48@gmail.com",
            "dateOfBirth": "",
            "lastTypeLogin": "google",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:29:35.371Z",
            "verifyDate": "2022-02-08T06:28:19.292Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"Cannot Unlink Manual You have 1 type login",
     "code":403
    },
   "isSuccess": false,
   "message":"Fail Unlink with Manual"
}
```


## [x] A-006 User Update Password
    POST /api/v1/auth/manual/updatePassword
### Description: 
    เปลี่ยน password กรณีอยู่ในระบบแล้ว และมีข้อมูลบัญชี Manual
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
|oldPassword|oldPassword form register | NO|
|newPassword|set password 8 character text,number and special character| NO|
### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Update Password",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$9OHCkw8ZlWpxGbJof1ASVeYm5VCey3TBE5LrfV1DePW7PrrQBfn.C",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"Cannot Unlink Manual You have 1 type login",
     "code":403
    },
   "isSuccess": false,
   "message":"Fail Unlink with Manual"
}
```

## [x] A-007 User forgot Password
    POST /api/v1/auth/manual/forgotPassword
### Description: 
    ส่งอีเมลย์เพื่อข้อแก้ไขรหัสผ่าน กรณีลืมรหัสผ่าน

### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email|email for reset password| NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "success send mail forgot password",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"Email Not Found",
     "code":404
    },
   "isSuccess": true,
   "message":"Fail Forgot Password"
}
```


## [x] A-008 Login Google
    POST /api/v1/auth/google/login
### Description: 
    เข้าสู่ระบบด้วยบัญชี google แล้วนำ googleId มาเข้าสู่ระบบเกมส์
### Status: 
    Waitting Check 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId |google Id|NO|
### Returns:
```json
{
     "data": {
             "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "619b824bcdc4c75037362955"
             },
            "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmN...",
            "user":{
                "_id":"619b824bcdc4c75037362955",
                "name" : "อัศนันท์ วิเชียร",
                "tel" : "0866847336",
                "dateOfBirth" : "05/16/1993",
                "email":"atsananwichain@hotmail.com",
                "username":"atsanan",
                "googleId" : "103012409061888563170",
                "googleEmail" : "sanan48@gmail.com",
                "facebookId" : "592696988706548",
                "facebookEmail" : "atsananwichain2019@gmail.com",
                "isVerified":false,
                "verifiedDate":"",
                "lastLogin":""
           } 
    },
    "isSuccess": false,
    "message":"success Login with google"
}
```

### Returns Fali:
```json
{
    "data": {
     "error":"Google Id not found",
     "code":404 
    },
   "isSuccess": true,
   "message":"Fail Login with Google"
}
```
## [x] A-009 Register Google
    POST /api/v1/auth/google/register
### Description: 
    สมัครสมาชิกเพื่อเข้าสู่ระบบ โดยใช้ auth google
### Status: 
    Waitting Check (สมัครได้แล้วแต่ยังไม่ส่งเมลย์) 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId| googleId form auth|NO|
| googleEmail |google email form auth ||
| name | name form user ||
| tel| tel number 10 character ||
| dateOfBirth|dateOfBirth format dd/mm/yy||
### Returns:
```json
{
     "data": {
             "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "619b824bcdc4c75037362955"
             },
            "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmN...",
            "user":{
                "_id":"619b824bcdc4c75037362955",
                "name" : "อัศนันท์ วิเชียร",
                "tel" : "0866847336",
                "dateOfBirth" : "05/16/1993",
                "email":"atsananwichain@hotmail.com",
                "username":"atsanan",
                "googleId" : "103012409061888563170",
                "googleEmail" : "sanan48@gmail.com",
                "facebookId" : "592696988706548",
                "facebookEmail" : "atsananwichain2019@gmail.com",
                "isVerified":false,
                "verifiedDate":"",
                "lastLogin":""
           } 
    },
    "isSuccess": false,
    "message":"success Register with google"
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Google Id is Already.",
     "code":404 
    },
   "isSuccess": false,
   "message":"Fail Login with Google"
}
```

## [x] A-010 Link User Google
    POST /api/v1/auth/google/linkUser
### Description: 
    ผูกบัญชี  auth google แล้วกรณีเข้าสู่ระบบประเภทอื่นแล้ว
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id|No|
| googleId| google Id|No|
| googleEmail| email Google | |
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Link User Google",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "103012409061888563333",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Google Id is Already.",
     "code":400 
    },
   "isSuccess": false,
   "message":"Fail Link with Google"
}
```

## [x] A-011 Unlink User Google
    POST /api/v1/auth/google/linkUser
### Description: 
    ยกเลิกผูกบัญชี  auth google 
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id|No|
| googleId| google Id|No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Unlink User Google",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Facebook Id is Not Found.",
     "code":404 
    },
   "isSuccess": false,
   "message":"Fail unlink Facebook"
}
```

## [x] A-012 Login Facebook
    POST /api/v1/auth/facebook/login
### Description: 
    เข้าสู่ระบบ โดยใช้บัญชี auth facebook
### Status: 
    Waitting Check 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| facebookId |facebookId form auth|NO|
### Returns:
```json
{
     "data": {
             "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "619b824bcdc4c75037362955"
             },
            "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmN...",
            "user":{
                "_id":"619b824bcdc4c75037362955",
                "name" : "อัศนันท์ วิเชียร",
                "tel" : "0866847336",
                "dateOfBirth" : "05/16/1993",
                "email":"atsananwichain@hotmail.com",
                "username":"atsanan",
                "googleId" : "103012409061888563170",
                "googleEmail" : "sanan48@gmail.com",
                "facebookId" : "592696988706548",
                "facebookEmail" : "atsananwichain2019@gmail.com",
                "isVerified":false,
                "verifiedDate":"",
                "lastLogin":""
           } 
    },
    "isSuccess": false,
    "message":"success Login with facebook"
}
```

## [x] A-013 Register Facebook
    POST /api/v1/auth/facebook/register
### Description: 
    สมัครสมาชิกเพื่อเข้าสู่ระบบ โดยใช้ auth facebook
### Status: 
    Waitting Check 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| facebookId | facebook Id auth |NO|
| facebookEmail |facebook Email auth |NO|
| name |facebook name auth||
| tel| tel number 10 character ||
| dateOfBirth|dateOfBirth format dd/mm/yy||
### Returns:
```json
{
     "data": {
             "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "619b824bcdc4c75037362955"
             },
            "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmN...",
            "user":{
                "_id":"619b824bcdc4c75037362955",
                "name" : "อัศนันท์ วิเชียร",
                "tel" : "0866847336",
                "dateOfBirth" : "05/16/1993",
                "email":"atsananwichain@hotmail.com",
                "username":"atsanan",
                "googleId" : "103012409061888563170",
                "googleEmail" : "sanan48@gmail.com",
                "facebookId" : "592696988706548",
                "facebookEmail" : "atsananwichain2019@gmail.com",
                "isVerified":false,
                "verifiedDate":"",
                "lastLogin":""
           } 
    },
    "isSuccess": false,
    "message":"success Login with facebook"
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Facebook Id is Already.",
     "code":400 
    },
   "isSuccess": false,
   "message":"Fail Link with Facebook"
}
```

## [x] A-014 Link User Facebook
    POST /api/v1/auth/facebook/linkUser
### Description: 
    ผูกบัญชี  auth facebook แล้วกรณีเข้าสู่ระบบประเภทอื่นแล้ว
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id|No|
| facebookId| facebook Id|No|

### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Link User Facebook",
    "data": {
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "100002123750012",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Facebook Id is Not Found.",
     "code":404
    },
   "isSuccess": false,
   "message":"Fail unlink Facebook"
}
```


## [x] A-015 Unlink User Facebook
    POST /api/v1/auth/facebook/unlinkUser
### Description: 
    ยกเลิกผูกบัญชี  auth facebook
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id|No|
| facebookId| facebook Id|No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Unlink User Facebook",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T03:39:11.323Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Google Id is Not Found.",
     "code":404 
    },
   "isSuccess": false,
   "message":"Fail unlink Google"
}
```

## [x] A-016 Guest Register Or Login 
    POST /api/v1/auth/guest/registerOrlogin
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
### Paramas:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| deviceUdid | deviceUdid| No|
| deviceUdid | Name| No|
| os | os device |NO|
### Return:
``` json
{
    "isSuccess": true,
    "message": "success Register with Guest",
    "data": {
        "player": {
            "_id": "620364f3685a0118bbaa9828",
            "created_at": "2022-02-09T06:53:39.939Z",
            "name": "",
            "userId": "620364f3685a0118bbaa9827"
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoiZ3Vlc3QiLCJ1c2VySWQiOiI2MjAzNjRmMzY4NWEwMTE4YmJhYTk4MjcifQ.6-7fuS-nj6AWxkJ05Ewne0iVPYJgOie-ujx4hGfC2mE",
        "user": {
            "_id": "620364f3685a0118bbaa9827",
            "isVerified": false,
            "pin": "",
            "tel": "",
            "email": "",
            "password": "",
            "name": "",
            "username": "",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "guest",
            "deviceUdid": "xxxxxxxx",
            "deviceName": "xxxxxxxx",
            "userRole": "user",
            "os": "android",
            "lastLogin": "2022-02-09T06:53:39.937Z",
            "verifyDate": "0001-01-01T00:00:00Z"
        }
    }
}
```

## [x] A-017 Unlink User Guest
    POST /api/v1/auth/guest/unLinkUser
### Description: 
    ยกเลิกบัญชีผู้ใช้งานในระบบ Guest 
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| os |os |NO|
| deviceId |deviceId |NO|
| deviceName |deviceName |NO|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Unlink User Guest",
    "data": {
        "player": {
            "_id": "6204a8539a5dd75dc2441f1f",
            "created_at": "2022-02-10T05:53:23.922Z",
            "name": "",
            "userId": "6204a8539a5dd75dc2441f1e"
        },
        "user": {
            "_id": "6204a8539a5dd75dc2441f1e",
            "isVerified": false,
            "pin": "",
            "tel": "",
            "email": "",
            "password": "",
            "name": "",
            "username": "",
            "facebookId": "100002123750012",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "guest",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T05:53:23.92Z",
            "verifyDate": "0001-01-01T00:00:00Z"
        }
    }
}
```
### Returns Fali:
```json
{
    "data": {
     "error":"Device Id is Not Found.",
     "code":404 
    },
   "isSuccess": false,
   "message":"Fail unlink Guest"
}
```


## [x] A-018 RefreshToken
    GET /api/v1/auth/refreshToken
### Description: 
    Refresh Token
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "success Refresh Token",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoibWFudWFsIiwidXNlcklkIjoiNjIwMzNjNDRiODQyYzAxOWUzMTg1ZjFjIn0.lbqB-LqRfszKrHkRgLU640IjX1oxzHPqiA_5lAqZVOM",
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T04:33:18.358Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```

## [x] A-019 profile
    GET /api/v1/auth/profile
### Description: 
    ดูข้อมูล Profile
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Return User Profile",
    "data": {
        "player": {
            "_id": "62020d83ece88cf36cce2dfb",
            "created_at": "2022-02-08T06:28:19.293Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62020d83ece88cf36cce2dfa"
        },
        "user": {
            "_id": "62020d83ece88cf36cce2dfa",
            "isVerified": true,
            "pin": "185060",
            "tel": "",
            "email": "sanan48@gmail.com",
            "password": "",
            "name": "อัศนันท์ วิเชียร",
            "username": "",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "103012409061888563170",
            "googleEmail": "sanan48@gmail.com",
            "dateOfBirth": "",
            "lastTypeLogin": "google",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-09T02:08:30.871Z",
            "verifyDate": "2022-02-08T06:28:19.292Z"
        }
    }
}
```

## [x] A-020 Update Profile
    GET /api/v1/auth/updateProfile
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| name| name user| |
| email|email register||
| tel|tel number 10 character | |
| dateOfBirth|dateOfBirth format dd/mm/yy||
### Return:
``` json
{
    "isSuccess": true,
    "message": "Return User Profile",
    "data": {
        "player": {
            "_id": "62033c44b842c019e3185f1d",
            "created_at": "2022-02-09T04:00:04.046Z",
            "name": "อัศนันท์ วิเชียร",
            "userId": "62033c44b842c019e3185f1c"
        },
        "user": {
            "_id": "62033c44b842c019e3185f1c",
            "isVerified": true,
            "pin": "232387",
            "tel": "",
            "email": "atsananwichain@hotmail.com",
            "password": "$2a$04$VoCsLhBWGkTj0WAek4nZE./f0u2F4wjhwpwip6nMZB66kb1k0FkGu",
            "name": "อัศนันท์ วิเชียร",
            "username": "atsanan1",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "manual",
            "deviceUdid": "",
            "deviceName": "",
            "userRole": "user",
            "os": "",
            "lastLogin": "2022-02-10T04:33:18.358Z",
            "verifyDate": "2022-02-09T04:01:08.412Z"
        }
    }
}
```


## [x] A-021 Logout
    GET /api/v1/auth/logout
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Paramas:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| id | User Id| No|
### Return:
``` json
{
    "data": {

     },
    "isSuccess": true,
    "message":"Success Logout"
}
```

## [x] 0.23 Link Email
    POST /api/v1/auth/manual/linkEmail
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Paramas:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email | Email| No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Link User Email",
    "data": {
        "player": {
            "_id": "6204b5e557a1d8c4a37ded4e",
            "created_at": "2022-02-10T06:51:17.634Z",
            "name": "",
            "userId": "6204b5e557a1d8c4a37ded4d"
        },
        "user": {
            "_id": "6204b5e557a1d8c4a37ded4d",
            "isVerified": false,
            "pin": "",
            "tel": "",
            "email": "atsanan@gmail.com",
            "password": "",
            "name": "",
            "username": "",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "guest",
            "deviceUdid": "12345678",
            "deviceName": "12345678",
            "userRole": "user",
            "os": "Android",
            "lastLogin": "2022-02-10T06:51:17.633Z",
            "verifyDate": "0001-01-01T00:00:00Z"
        }
    }
}
```
## [x] 0.23 Uninkemail
    POST /api/v1/auth/manual/unLinkEmail
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Paramas:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email | Email| No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "Success Unlink User Email",
    "data": {
        "player": {
            "_id": "6204b5e557a1d8c4a37ded4e",
            "created_at": "2022-02-10T06:51:17.634Z",
            "name": "",
            "userId": "6204b5e557a1d8c4a37ded4d"
        },
        "user": {
            "_id": "6204b5e557a1d8c4a37ded4d",
            "isVerified": false,
            "pin": "",
            "tel": "",
            "email": "",
            "password": "",
            "name": "",
            "username": "",
            "facebookId": "",
            "facebookEmail": "",
            "googleId": "",
            "googleEmail": "",
            "dateOfBirth": "",
            "lastTypeLogin": "guest",
            "deviceUdid": "12345678",
            "deviceName": "12345678",
            "userRole": "user",
            "os": "Android",
            "lastLogin": "2022-02-10T06:51:17.633Z",
            "verifyDate": "0001-01-01T00:00:00Z"
        }
    }
}
```
