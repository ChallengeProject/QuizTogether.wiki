## createBroadcast
### RequestMethod
`POST`
### URL
`/broadcast/createBroadcast`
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
       "title": string
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "broadcastType" : int // 서바이벌, 정해진 문제
       "isPublic" : int // 공개, 비공개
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