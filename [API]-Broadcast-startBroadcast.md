## startBroadcast
### RequestMethod
`POST`
### URL
`/broadcast/startBroadcast`
### Param
```
```
### Header
```
```

### Request
```
{
       "broadcastId" : long
       "userId" : long
       "scheduledTime" : long
       "streamingUrl" : string
}
```
### Response
```
{
  "code" : 200
  "message": string
  "data" : {
      "broadcastId" : long
      "chatUrl" : string
      "chatId" : long
      "streamId" : long
      "streamingUrl" : string
      "userRes" : {
        "userId" : long
        "name" : string" 
       }
  }
}
```
### errorCode
```

```