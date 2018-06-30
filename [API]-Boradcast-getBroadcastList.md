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