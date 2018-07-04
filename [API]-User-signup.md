## signup
### RequestMethod
`POST`
### URL
`/user/signup`
### Param
```
```
### Header
```
```
### Request
```
{
  "name" : string
  "pushToken" : string
}
```

### Response
```
{
  "code" : 200
  "message": string
  "data" : {
    "userId" : string
    "name" : string
   }
}
```
### errorCode
```
409 : Conflict User
```