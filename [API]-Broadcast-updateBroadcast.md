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
         "questionTitle : string
         "options": [string, string]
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
 