## sendChatMessage
### RequestMethod
`POST`
### URL
`/firebase/sendChatMessage`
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
CHAT_MESSAGE 100 
ADMIN_MESSAGE 200
```