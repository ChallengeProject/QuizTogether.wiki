## getBroadcastList
### RequestMethod
`GET`
### URL
`/quizQuestion/getQuestionList/`
### Param
```
broadcastId : long
userId : long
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
  "code": "200",
  "message": string
  "data": {
     [ {
      "quizId": int
      "step": int,
      "question": string
      "answerNo" int
      "category": int
      },
    ]
  }
}
```
### errorCode
```

```