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
  "userId" : string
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
404 : Not Found User
```