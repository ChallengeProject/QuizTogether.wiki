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
       "questionList" : [
       {
         "answerNo": int,
         "step": int
         "questionProp": string { "title": string, options :[ string, string, string] }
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
  "data" : string // broadcastId 
  // 방송 즉시 개설로 인해 broadcastId 추가
}
```
### errorCode
```

```
### 기타
index는 0(x), 1부터 진행합니다


scheduledTime이 null 일 경우 개설로 인지하고 밑의 규약 push보냄
firebase id 는 >> checktogether
```
{
"broadcastId": string
"userId": string
"title" : string
"pushType" : NOTICE_MESSAGE 
}
```