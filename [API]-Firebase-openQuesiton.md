## openQuestion
### RequestMethod
`Post`
### URL
`/firebase/openQuestion`
### Param
```
```
### Header
```
```
### Request
```
{
      "step": int,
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

### Description
출제자가 문제 공개
```
{
"questionProp" : string // create 이나 forupdate 의 questionProp와 동일
"step" : int
"pushType" : int
}
```
