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
   "userId" : long
  "name" : string
  "profilePath" : string
  "money" : long
  "broadcastBeforeStarting": {
       "broadcastId" : long
       "scheduledTime" : long
     }
   }
}
```
### errorCode
```
409 : Conflict User
```