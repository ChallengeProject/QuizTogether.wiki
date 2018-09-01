## getBroadcastPlayInfo
### RequestMethod
`Post`
### URL
`/firebase/getBroadcastPlayInfo`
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
개설자가 broadcastPlayInfo 호출
```
{
"broadcastStatus": String
"viewerCount": Long
"pushType" : String // BROADCAST_PLAY_INFO(800)
}
```

