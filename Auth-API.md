# 0. Authentication API.

## [x] 0.1 Register Manual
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
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true,
     "message":"success Register with Manual"
}
```

## [x] 0.2 Login Manual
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

## [x] 0.3 Register Gooele
    POST /api/v1/auth/register/google
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
| email | |NO|
| name | |NO|
| tel | |NO|
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true,
    "message":"success Register with Google"
}
```

## [x] 0.4 Login Gooele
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

## [x] 0.5 Register Facebook
    POST /api/v1/auth/register/facebook
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
| email | |NO|
| name | |NO|
| tel | |NO|
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true,
    "message":"success Register with Facebook"
}
```

## [x] 0.4 Login Facebook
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

## [x] 0.5 Bind Social
    POST /api/v1/auth/bindSocial
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| googleId| google Id||
| emailGoogle| email Google | |
| facebookId| facebook Id| |
| emailGoogle| email Facebook | |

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
        },
     },
    "isSuccess": true,
    "message":"Success Bride Social Id"

}
```


## [x] 0.6 Bind Social Remove
    POST /api/v1/auth/bindSocialRemove
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| userId| user Id||
| googleIdRemove| google Id bool  ||
| facebookIdRemove| facebook Id bool| |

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
        },
     },
    "isSuccess": true,
    "message":"Success Remove Bride Social Id"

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