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
       "questionList" : [
       {
         "questionId": string
         "answerNo": int,
         "step": int,
         "questionProp": string
         "category": int
       }
     ]
    }
}

questionProp: string -> "{ title : string, options : [ string, string, string ] }"
```
### errorCode
```

```