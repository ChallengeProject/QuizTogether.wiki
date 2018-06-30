## updateUserProfile
### RequestMethod
`POST`
### URL
`/user/updateUserProfile`
### Param
```
userId : string
profileImage : multipartFile
```
### Header
```
ContentType : multipart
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
  "broadcastBeforeStarting": {
       "broadcastId" : string
       "scheduledTime" : long
     }
   }
}
```
### errorCode
```
470 : not supported file type
```