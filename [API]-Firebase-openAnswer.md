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
"question": string { "title" : string, "options" : [ {"option" :string}, {"option" :string}] }
"answerNo" : int
"step": int
"questionStatistics" :[
  "answerNoSum" : int
]
"pushType" : int
}

pushType
CHAT_MESSAGE 100 
ADMIN_MESSAGE 200
QUESTION_MESSAGE 300
ANSWER_MESSAGE 400
WINNERS_MESSAGE 500
NOTICE_MESSAGE 600
```