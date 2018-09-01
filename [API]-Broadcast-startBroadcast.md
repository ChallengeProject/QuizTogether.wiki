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
       "broadcastId" : string
       "userId" : string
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
      "chatUrl" : string // 아직 사용안함
      "chatId" : string // 아직 사용안함
      "streamId" : string // 아직 사용안함
      "streamingUrl" : string //아직 사용안함
      "broadcastView" : {
          {
          "broadcastId" : string,
          "title" : string,
          "broadcastStatus" : string,
          "description" : string,
          "scheduledTime" : long,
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
      "userProfileView" : {
      "userId" : string
      "name" : string
      "profilePath" : string
      "money" : long
      "broadcastBeforeStarting": {
         "broadcastId" : string
         "scheduledTime" : long
       }
      "heartCount" : int
     }
  }
}
```
### errorCode
```

```