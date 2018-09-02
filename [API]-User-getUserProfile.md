## getUserProfile
### RequestMethod
`GET`
### URL
`/user/getUserProfile`
### Param
```
userId : string
```
### Header
```
```

### Request
```
{
}
```
### Response
```
{
  "code" : 200
  "message": string
  "data" : {
    "userId" : string
    "name" : string
    "profilePath" : string
    "money" : long
    "heartCount" : int
    "broadcastBeforeStarting": {
       "broadcastId" : string
       "scheduledTime" : long
     }
   }
}
```
### errorCode
```
409 : Conflict User
```