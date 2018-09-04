## getBroadcastInfoById
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastInfoById`
### Param
```
broadcastId : string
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
          "broadcastId" : string,
          "title" : string,
          "broadcastStatus" : string,
          "description" : string,
          "scheduledTime" : long,
          "remainingStartTime" : long,
          "giftType" : string,
          "prize" : long,
          "giftDescription" : string,
          "winnerMessage" : string
          "questionCount" : int
          "userInfoView" : {
             "userId": string
             "name": string
           }
  }
}
```
### errorCode
```

```

### description
개설자가 재입장 할때 방송 정보 조회