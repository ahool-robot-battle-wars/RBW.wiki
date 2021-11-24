# 0. Authentication API.
## [x] 0.1 Register or login (Facebook)
    POST /api/v1/auth/registerOrLogin/facebookForm
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| facebookId | |NO|
| email || NO|
| name | |NO|
| gender | ||
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true
}
```

## [x] 0.2 Register or login (google)
    POST /api/v1/auth/registerOrLogin/googleForm
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| googleId | |NO|
| email | |NO|
| name | |NO|
| gender | ||
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true
}
```



## [x] 0.3 Register or login 
    POST /api/v1/auth/registerOrLogin/normal
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email | |NO|
| password | |NO|
| name | ||
| gender | ||
| dateOfBirth| ||
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true
}
```


## [x] 0.4 RefreshToken
    GET /api/v1/auth/refreshToken
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| `Authorization` | Access token| No|
### Return:
``` json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMzA2ZGJkYmRmZGQ4NGYxZmFlOGI0MCIsImV4cCI6MTUzMDE1ODY0NiwiaWF0IjoxNTMwMDcyMjQ2LCJpc3MiOiJuYXR0YXBvbi5yQGxpdmUuY29tIn0.XghHHAg5qKRLqYuQ7g7Y7qolT4YeAlbwJrQcGDp1AHQ",
    "isSuccess": true
}
```


## [x] 0.6 Bride Social
    GET /api/v1/auth/brideSocialId
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| type | Type Social Id| No|
| socialId| Social Id| No|
| email| email social login | No|
### Return:
``` json
{
    "data": {
       "success":"Success Bride Social Id"
     },
    "isSuccess": true
}
```


## [x] 0.7 Bride Social
    GET /api/v1/auth/removeSocialId
### Headers:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| type | Type Social Id| No|
| id | User Id| No|
### Return:
``` json
{
    "data": {
       "success":"Success Remove Social Id"
     },
    "isSuccess": true
}
```