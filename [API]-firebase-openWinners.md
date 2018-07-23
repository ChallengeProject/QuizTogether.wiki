## openWinners
### RequestMethod
`Post`
### URL
`/firebase/openWinners`
### Param
```
```
### Header
```
```
### Request
```
{
    "broadcastId": string
    "userId" : string
}
```
### Response
```
{
  "code": "200",
  "message": "string",
  "data": {
  }
  
}
```
### errorCode
```

```

### Description
출제자가 우승자 공개
```
{
 "winnerMessage" : string
 "prize" : string
 "giftDescription" : string
 "giftType" : GIFTTYPE
 "pushType" : string
 "userName" : [ string , string ]
}
```