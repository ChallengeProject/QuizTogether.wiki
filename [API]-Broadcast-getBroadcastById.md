## getBroadcastById
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastById`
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
      {
       "broadcastId" : string
       "title" : string
       "broadcastStatus" : int
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "quizQuiestionCount" : int
  }
}
```
### errorCode
```

```
