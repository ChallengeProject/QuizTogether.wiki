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
         "questionId" : string,
         "answerNo": int,
         "questionProp" : string,
         "category": int
       }
     ]
}

question : string -> "{ title : string, options : [ string, string, string ] }"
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
 