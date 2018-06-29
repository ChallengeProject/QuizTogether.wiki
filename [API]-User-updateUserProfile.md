## updateUserProfile
### RequestMethod
`POST`
### URL
`/user/updateUserProfile`
### Param
```
userId : long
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
470 : not supported file type
```