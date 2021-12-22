# 0. Authentication API.

## [x] 0.1 Login Manual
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
    "data":{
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
    }
    "isSuccess": true,
    "message":"success Login with Manual"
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
## [x] 0.2 Register Manual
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
    "data": {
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
    "isSuccess": true,
    "message":"success Register with Manual"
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
## [x] 0.3 Confirm Email User Manual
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
    "data":{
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
    "isSuccess": true,
    "message":"Success Confirm Pin User Manual"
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

## [x] 0.4 Link User Manual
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
    "data":{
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
           }
     },
    "isSuccess": true,
    "message":"success Link with Manual"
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

## [x] 0.5 Unlink User Manual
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
    "data":{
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
           }
     },
    "isSuccess": true,
    "message":"success Link with Manual"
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


## [x] 0.6 User Change Password
    POST /api/v1/auth/manual/changePassword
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
    "data":{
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
           }
     },
    "isSuccess": true,
    "message":"success Link with Manual"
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

## [x] 0.7 User forgot Password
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
    "data":{
        
     },
    "isSuccess": false,
    "message":"Please Recive Your Email For Reset Password"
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


## [x] 0.8 Login Google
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
## [x] 0.9 Register Google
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
    "data":{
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
          }
     }
    "isSuccess": true,
    "message":"success Register with Google"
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

## [x] 0.10 Link User Google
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
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
        },
     },
    "isSuccess": true,
    "message":"Success Link Google"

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

## [x] 0.11 Unlink User Google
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
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
        },
     },
    "isSuccess": true,
    "message":"Success  Unlink Google"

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

## [x] 0.12 Login Facebook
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
    }
    "isSuccess": true,
    "message":"success Login with Facebook"
}
```

## [x] 0.13 Register Facebook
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
    }
    "isSuccess": true,
    "message":"success Register with Facebook"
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

## [x] 0.14 Link User Facebook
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
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
        },
     },
    "isSuccess": true,
    "message":"Success Link Facebook"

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


## [x] 0.15 Unlink User Facebook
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
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
        },
     },
    "isSuccess": true,
    "message":"Success  Unlink Facebook"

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
## [x] 0.16 Login Guest
    POST /api/v1/auth/guest/loginOrRegister
### Description: 
    เข้าสู่ระบบในรูปแบบ Guest โดยใช้ข้อมูล os,deviceId และ deviceName 
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| os | |NO|
| deviceId | |NO|
| deviceName | |NO|
### Returns Success:
```json
{
    "data": {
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
                "lastLogin":"",
                "os":"",
                "deviceId":"",
                "deviceName":""
           } 
    },
    "isSuccess": true,
    "message":"success Login with Facebook"
}
```

## [x] 0.17 Link User Guest
    POST /api/v1/linkUser/guest
### Description: 
    เชื่อมต่อบัญชีผู้ใช้งานในระบบ Guest 
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|

### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| os | os device |NO|
| deviceId |device Id|NO|
| deviceName |device name |NO|
### Return:
``` json
{
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
           "os":"",
           "deviceId":"",
           "deviceName":""
        },
     },
    "isSuccess": true,
    "message":"Success Link Guest"

}
```
### Returns Fali:
```json
{
    "data": {
     "error":"deviceId is Already.",
     "code":404 
    },
   "isSuccess": false,
   "message":"Fail unlink Guesr"
}
```

## [x] 0.18 Unlink User Guest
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
    "data": {
          "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "username":"atsanan",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
           "os":"",
           "deviceId":"",
           "deviceName":""
        },
     },
    "isSuccess": true,
    "message":"Success  Unlink Guest"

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


## [x] 0.19 RefreshToken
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
   "data": {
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
                "lastLogin":"",
                "os":"",
                "deviceId":"",
                "deviceName":""
           } 
    },
    "isSuccess": true,
    "message":"Success Refresh Token"

}
```

## [x] 0.20 profile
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
    "data": {
         "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
            "password":"",
           "email":"atsananwichain@hotmail.com",
           "googleId" : "103012409061888563170",
           "googleEmail" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "facebookEmail" : "atsananwichain2019@gmail.com",
        }
     },
    "isSuccess": true,
    "message":"Return User Profile"
}
```

## [x] 0.21 Update Profile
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
    "data": {
           "user":{
           "id":"619b824bcdc4c75037362955",
           "name" : "อัศนันท์ วิเชียร",
           "tel" : "0866847336",
           "dateOfBirth" : "05/16/1993",
           "email":"atsananwichain@hotmail.com",
           "googleId" : "103012409061888563170",
           "emailGoogle" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "emailGoogle" : "atsananwichain2019@gmail.com",
        }
     },
    "isSuccess": true,
    "message":"Success Update Profile"
}
```


## [x] 0.22 Logout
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

## [x] 0.23 Linkemail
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
    "data": {

     },
    "isSuccess": true,
    "message":"Success Link User Email"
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
    "data": {

     },
    "isSuccess": true,
    "message":"Success Unlink User Email"
}
```

## [x] 0.24 Guest Register Or Login 
    POST /api/v1/auth/guest/registerOrlogin
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
### Paramas:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| deviceUdid | deviceUdid| No|
| deviceUdid | Name| No|
### Return:
``` json
{
    "isSuccess": true,
    "message": "success Login with Guest",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJsYXN0VHlwZUxvZ2luIjoiZ3Vlc3QiLCJ1c2VySWQiOiI2MWMxODUxMWZhMmMxMGM1NzlhOTU0MjcifQ.efUx4iuw9vGQwoXQJUYXEqyHUNDvl7XK_PhYPJkq3K4",
        "user": {
            "_id": "61c18511fa2c10c579a95427",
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
            "deviceUdid": "xxxxxxx",
            "deviceName": "xxxxxxx",
            "lastLogin": "2021-12-21T08:18:10.866Z",
            "verifyDate": "0001-01-01T00:00:00Z"
        }
    }
}
```