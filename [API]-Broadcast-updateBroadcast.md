## updateBroadcast
### RequestMethod
`POST`
### URL
`/broadcast/updateBroadcast`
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
       "title" : string
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "questionList" : [
       {
         "questionId" : string,
         "answerNo": int,
         "questionProp" : string,
         "category": int
       },
       "userId": string
     ]
}

question : string -> "{ title : string, options : [ string, string, string ] }"
```
### Response
```
{
  "code" : 200
  "message": string
  "data" : string // broadcastId
  
}
```
### errorCode
```

```
 