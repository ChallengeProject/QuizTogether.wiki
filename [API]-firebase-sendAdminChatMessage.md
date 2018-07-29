## sendChatMessage
### RequestMethod
`POST`
### URL
`/firebase/sendAdminChatMessage`
### Param
```
```
### Header
```
```
### Request
```
{
   "userId" : string
   "broadcastId" : string
   "message" : string 
}
```
### Response
```
{
  "code": "200",
  "message": "string",
  "data": {
  }
}
```
### errorCode
```

```

### Description
```
{
 "message": string
 "userName" : string
 "pushType" : int
}

pushType is
ADMIN_MESSAGE 200
```