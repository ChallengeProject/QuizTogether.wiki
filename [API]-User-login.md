## login
### RequestMethod
`POST`
### URL
`/user/login`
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
}
className : UserLoginReq
```
### Response
```
{
  "code" : 200
  "message": string
  "data" : {
   "userId" : long
  "name" : string
   }
}
className : UserRes
```
### errorCode
```
404 : Not Found User
```