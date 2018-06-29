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
       "giftType" : string or int
       "prize" : long
       "giftDescription" : string
       "userRes" : {
          "userId" : long
          "name" : string
        }
      },
      {
       "broadcastId" : long
       "title" : string
       "scheduledTime" : long
       "giftType" : string or int
       "prize" : long
       "giftDescription" : string
       "broadcastStatus" : string or int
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