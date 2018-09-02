## getBroadcastPlayInfo
### RequestMethod
`GET`
### URL
`/firebase/getBroadcastPlayInfo`
### Param
```
"broadcastId" : string
"userId" : string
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
"to": "/topics/{broadcastId}/playInfo"
"data": {
"broadcastStatus": String
"viewerCount": Long
"pushType" : String // BROADCAST_PLAY_INFO
}
```

