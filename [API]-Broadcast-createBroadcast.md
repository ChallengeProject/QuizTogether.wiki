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

  }
}
```
### errorCode
```

```