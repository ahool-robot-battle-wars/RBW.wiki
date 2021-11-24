# 0. Authentication API.

## [x] 0.1 Login Manual
    POST /api/v1/auth/register/manual
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| username|| NO|
| password|| NO|

### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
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
    POST /api/v1/auth/register/manual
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
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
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

## [x] 0.3 Link User Manual
    POST /api/v1/auth/linkUser/manual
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
     "error":"username,password is already",
     "code":400
    },
   "isSuccess": true,
   "message":"Fail Link User with Manual"
}
```


## [x] 0.4 Unlink User Manual
    POST /api/v1/auth/unLinkUser/manual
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

## [x] 0.5 Login Gooele
    POST /api/v1/auth/login/google
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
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
## [x] 0.6 Register Gooele
    POST /api/v1/register/google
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

## [x] 0.7 Link User Google
    POST /api/v1/linkUser/google
### Headers:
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
## [x] 0.8 Unlink User Google
    POST /api/v1/linkUser/google
### Headers:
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
     "error":"Google Id is Not Found.",
     "code":404 
    },
   "isSuccess": true,
   "message":"Fail unlink Google"
}
```

## [x] 0.9 Login Facebook
    POST /api/v1/auth/login/facebook
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| facebookId | |NO|
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true,
    "message":"success Login with Facebook"
}
```

## [x] 0.10 Register Facebook
    POST /api/v1/auth/register/facebook
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
| email | |NO|
| name | |NO|
| tel | ||
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true,
    "message":"success Register with Facebook"
}
```

## [x] 0.11 Link User Facebook
    POST /api/v1/linkUser/facebook
### Headers:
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


## [x] 0.12 Unlink User Facebook
    POST /api/v1/unLinkUser/facebook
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

## [x] 0.7 RefreshToken
    GET /api/v1/auth/refreshToken
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Return:
``` json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMzA2ZGJkYmRmZGQ4NGYxZmFlOGI0MCIsImV4cCI6MTUzMDE1ODY0NiwiaWF0IjoxNTMwMDcyMjQ2LCJpc3MiOiJuYXR0YXBvbi5yQGxpdmUuY29tIn0.XghHHAg5qKRLqYuQ7g7Y7qolT4YeAlbwJrQcGDp1AHQ",
    "isSuccess": true,
    "message":"Success Refresh Token"

}
```

## [x] 0.8 profile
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

## [x] 0.9 Update Profile
    GET /api/v1/auth/updateProfile
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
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



## [x] 0.10 Change Password
    GET /api/v1/auth/changePassword
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| id | User Id| No|
| Password | | No|
### Return:
``` json
{
    "data": {
     },
    "isSuccess": true,
    "message":"Success Change Password"
}
```

## [x] 0.11 Logout
    GET /api/v1/auth/changePassword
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