## endBroadcast
### RequestMethod
`POST`
### URL
`/broadcast/endBroadcast`
### Param
```
```
### Header
```
```

### Request
```
{
       "broadcastId" : string
       "userId" : string
       "streamId" : string
       "chatId" : string
}
```
### Response
```
{
  "code" : 200
  "message": string
  "data" : {
      
  }
}
```
### errorCode
```

```
### description
방송종료
```
{
 "pushType" : END_MESSAGE(700)
}
```