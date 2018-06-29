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
  "uuid" : string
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
409 : Conflict User
```