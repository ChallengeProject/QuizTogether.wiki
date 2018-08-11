## getBroadcastList
### RequestMethod
`GET`
### URL
`/broadcast/selectPagingBroadcastList`
### Param
```
next : long // 다음 가져와야할 broadcastId 초기 0 그뒤엔 [length-1].id
limit : int // 한번에 읽어올 size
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
    "myBroadcast": {
      "broadcastId" : string
       "title" : string
       "scheduledTime" : long
       "remainingStartTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : int
       "userView" : {
          "userId" : string
          "name" : string
        }
     },
    "currentBroadcastList":{    
      [
       "broadcastId" : string
       "title" : string
       "scheduledTime" : long
       "remainingStartTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : int
       "userView" : {
          "userId" : string
          "name" : string
        }
      },
      {
       "broadcastId" : string
       "title" : string
       "scheduledTime" : long
       "remainingStartTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : int
       "userView" : {
          "userId" : string
          "name" : string
        }
      },
     ]
  }
}
```
### errorCode
```

```

### enum
```
broadcastStatus
CREATED 100
WAITING 200
OPEN_QUESTION 300
OPEN_ANSWER 400
OPEN_WINNER 500
COMPLETED 600

```