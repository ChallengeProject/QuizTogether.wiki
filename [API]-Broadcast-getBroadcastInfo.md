## getBroadcastInfo
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastInfo`
### Param
```
broadcastId : long
userId : long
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
    "question" : string
    "step" : int
    "answerNo" : int
    "broadcastStatus" : int
    "playUserStatus" : int
  }
}

```
### errorCode
```

```