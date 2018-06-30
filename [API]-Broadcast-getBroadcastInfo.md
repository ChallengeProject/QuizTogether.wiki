## getBroadcastInfo
### RequestMethod
`GET`
### URL
`/broadcast/getBroadcastInfo`
### Param
```
broadcastId : string
userId : string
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
    "question" : string // OPEN_QUESTION이면 값이 있고
    "step" : int        // OPEN_QUESTION이면 값이 있고
    "answerNo" : int    // OPEN_ANSWER이면 값이 있고
    "broadcastStatus" : int 
    "playUserStatus" : int // PLAY, LOSER, VIEWER
    "viewerCount" : int
  }
}

```
### errorCode
```

```

### enum
```
playUserStatus
PLAY 100
LOSER 200
VIEWER 300
```