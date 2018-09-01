## getFollowerListByUserId
### RequestMethod
`GET`
### URL
`/follower/getFollowerList`
### Param
```
"userId" : string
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
  "code" : 200
  "message": string
  "data" : {
           userFollowerList : [
                  {
                 "follower": string
                  },
                  {
                 "follower": string
                  },
           ]
   }
}
```
### errorCode
```

```

### description 
클라 - 프로필 등에서 follower list 가져오기

{
"to": "/topics/{userId}"
"data": {
"pushType" : string
"broadcastId" : string
"title": string
"description": string
"userName": string
}
}

pushType: FOLLOW_BROADCAST
