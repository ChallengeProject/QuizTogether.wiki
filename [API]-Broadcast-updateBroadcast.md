## updateBroadcast
### RequestMethod
`POST`
### URL
`/broadcast/updateBroadcast`
### Param
```
broadcastId : long
```
### Header
```
```

### Request
```
{
       "userId" : long
       "title" : string
       "description" : string
       "scheduledTime" : long
       "giftType" : string or int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "isPublic": boolean
}

```
### Response
```
{
  "code" : 200
  "message": string
  "data" : {
      {
       "broadcastId" : long
       "userId" : long
       "title" : string
       "broadcastStatus" : string or long
       "description" : string
       "scheduledTime" : long
       "giftType" : string or int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "isPublic" : boolean
       "quizQuiestionCount" : int -> DB full scan 할 만큼 꼭 필요한 데이터인가? 방송 등록할때 quizMax를 넣는건 어떤지?
  }
}
```
### errorCode
```

```