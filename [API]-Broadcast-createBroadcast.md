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