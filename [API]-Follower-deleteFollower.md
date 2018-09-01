## deleteFollower
### RequestMethod
`POST`
### URL
`/follower/deleteFollower`
### Param
```
```
### Header
```
```
### Request
```
{
  "userId": string
  "follower": string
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
4xx : follwer로 등록되지 않는 유저 에러
```

### description
클라 - 어디선가?에서 follow 해제 하기