## openAnswer
### RequestMethod
`Post`
### URL
`/firebase/openAnswer`
### Param
```
```
### Header
```
```
### Request
```
{
    "step" : int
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
출제자가 정답 공개
```
{
"questionProp": string { "title" : string, "options" : [ string, string, ] }
"answerNo" : int
"step": int
  "questionStatistics" : {
   "1" : int,
   "2" : int,
   "3" : int
  }"pushType" : int
}

pushType
CHAT_MESSAGE 100 
ADMIN_MESSAGE 200
QUESTION_MESSAGE 300
ANSWER_MESSAGE 400
WINNERS_MESSAGE 500
NOTICE_MESSAGE 600
END_MESSAGE 700
FOLLOW_BROADCAST 800

```