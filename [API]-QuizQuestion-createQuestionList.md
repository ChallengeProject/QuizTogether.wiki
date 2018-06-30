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
     QuestionList : [
      {
      "answer_no": int,
      "question": string
      "category": int
      }
     ],
     "broadcastId" : string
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