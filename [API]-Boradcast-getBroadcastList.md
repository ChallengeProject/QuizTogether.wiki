## getBroadcastList
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastList`
### Param
```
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
    [
      {
       "broadcastId" : long
       "title" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : int
       "userRes" : {
          "userId" : long
          "name" : string
        }
      },
      {
       "broadcastId" : long
       "title" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : int
       "userRes" : {
          "userId" : long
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