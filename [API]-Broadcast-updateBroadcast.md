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
       "QuestionList" : [
       {
         "answer_no": int,
         "question": string { "title": string, options :[ {option: string}, {option:string}] }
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
      {
       "broadcastId" : string
       "userId" : string
       "title" : string
       "broadcastStatus" : int
       "description" : string
       "scheduledTime" : long
       "giftType" : int
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "quizQuiestionCount" : int 
  }
}
```
### errorCode
```

```

### tmp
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
       "QuestionList" : [
       {
         "answer_no": int,
         "questionTitle : string
         "options": [{option: string}, {option:string}]
         "category": int
       }
     ]
}

```