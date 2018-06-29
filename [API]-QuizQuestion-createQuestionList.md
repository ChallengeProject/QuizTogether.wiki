## getBroadcastList
### RequestMethod
`POST`
### URL
`/quizQuestion/createQuestionList`
### Param
```
```
### Header
```
```

### Request
```
{
  "code": "200",
  "message": "string",
  "data": {
     QuestionList : [
      {
      "answer_no": int,
      "question": string
      "category": int
      }
     ],
     "broadcastId" : long
     "userId" : long
  }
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