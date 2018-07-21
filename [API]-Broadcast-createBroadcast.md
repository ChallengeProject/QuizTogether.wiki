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
       "broadcastId" : string
       "userId" : string
       "title" : string
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "questionList" : [
       {
         "answerNo": int,
         "step": int
         "questionProp": string { "title": string, options :[ string, string, string] }
         "category": int
       }
     ]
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
### 기타
index는 0(x), 1부터 진행합니다