# 0. Authentication API.

## [x] 0.1 Login Manual
    POST /api/v1/auth/manual/login
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|| NO|
| password|| NO|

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
   "isSuccess": true,
   "message":"Fail Login with Manual"
}
```
## [x] 0.2 Register Manual
    POST /api/v1/auth/manual/register
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email | |NO|
| username | |NO|
| password | |NO|
| name | |No|
| tel| ||
| dateOfBirth| ||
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
   "isSuccess": true,
   "message":"Fail Register with Manual"
}
```
## [x] 0.3 Confirm Email User Manual
    POST /api/v1/auth/manual/conFirmEmail

### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email|| NO|
| pin|| NO|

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

## [x] 0.4 Link User Manual
    POST /api/v1/auth/manual/linkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|| NO|
| password|| NO|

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
   "isSuccess": true,
   "message":"Fail Link User with Manual"
}
```


## [x] 0.5 Unlink User Manual
    POST /api/v1/auth/manual/unLinkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|| NO|
| password|| NO|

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
   "isSuccess": true,
   "message":"Fail Unlink with Manual"
}
```


## [x] 0.6 User Change Password
    POST /api/v1/auth/manual/changePassword
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
|oldPassword|| NO|
|newPassword|| NO|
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
   "isSuccess": true,
   "message":"Fail Unlink with Manual"
}
```



## [x] 0.7 User forgot Password
    POST /api/v1/auth/manual/forgotPassword
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email|| NO|

### Returns:
```json
{
    "data":{
        
     },
    "isSuccess": true,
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
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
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
    "isSuccess": true,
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
    POST /api/v1/google/register
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId| user Id||
| googleEmail | ||
| name | ||
| tel | ||
| dateOfBirth| ||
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
   "isSuccess": true,
   "message":"Fail Login with Google"
}
```

## [x] 0.10 Link User Google
    POST /api/v1/auth/google/linkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| googleId| google Id||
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
     "error":"Facebook Id is Already.",
     "code":404 
    },
   "isSuccess": true,
   "message":"Fail Login with Google"
}
```

## [x] 0.11 Unlink User Google
    POST /api/v1/auth/google/linkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| googleId| google Id||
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
   "isSuccess": true,
   "message":"Fail unlink Facebook"
}
```

## [x] 0.12 Login Facebook
    POST /api/v1/auth/facebook/login
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| facebookId | |NO|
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
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
| googleEmail | |NO|
| name | |NO|
| tel | ||
| dateOfBirth| ||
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

## [x] 0.14 Link User Facebook
    POST /api/v1/auth/facebook/linkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| facebookId| google Id||
| facebookEmail| email Google | |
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


## [x] 0.15 Unlink User Facebook
    POST /api/v1/auth/facebook/unLinkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| facebookId| facebook Id||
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
   "isSuccess": true,
   "message":"Fail unlink Google"
}
```
## [x] 0.16 Login Guest
    POST /api/v1/auth/guest/loginOrRegiser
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
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|

### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| os | |NO|
| deviceId | |NO|
| deviceName | |NO|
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
   "isSuccess": true,
   "message":"Fail unlink Guesr"
}
```

## [x] 0.18 Unlink User Guest
    POST /api/v1/auth/guest/unLinkUser
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Form Data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| os | |NO|
| deviceId | |NO|
| deviceName | |NO|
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
   "isSuccess": true,
   "message":"Fail unlink Guest"
}
```


## [x] 0.19 RefreshToken
    GET /api/v1/auth/refreshToken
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
           "emailGoogle" : "sanan48@gmail.com",
           "facebookId" : "592696988706548",
           "emailGoogle" : "atsananwichain2019@gmail.com",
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
### Form Data:
| email | ||
| name | ||
| tel | ||
| dateOfBirth| ||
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