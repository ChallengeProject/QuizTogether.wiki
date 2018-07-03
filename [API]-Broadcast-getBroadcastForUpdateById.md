## getBroadcastForUpdateById
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastForUpdateById`
### Param
```
broadcastId : string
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
       "title" : string
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "QuestionList" : [
       {
         "questionId": string
         "answer_no": int,
         "question": string
         "category": int
       }
     ]
    }
}

question : string -> "{ title : string, options : [ string, string, string ] }"
```
### errorCode
```

```