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
       "userId" : long
       "title": string
       "description" : string
       "scheduledTime" : long
       "giftType" : string or int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "isPublic" : boolean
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