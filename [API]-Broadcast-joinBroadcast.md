## joinBroadcast
### RequestMethod
`GET`
### URL
`/broadcast/joinBroadcast`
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
    "broadcastView": {
       "broadcastId" : string
       "title" : string
       "broadcastStatus" : string
       "description" : string
       "scheduledTime" : long
       "giftType" : string
       "prize" : long
       "giftDescription" : string
       "winnerMessage" : string
       "quiestionCount" : int
    },
    "userProfileView" : {
      "userId" : string
      "name" : string
      "profilePath" : string
      "money" : long
      "broadcastBeforeStarting": {
         "broadcastId" : string
         "scheduledTime" : long
       }
      "heartCount" : int
     }
    "question" : string // OPEN_QUESTION이면 값이 있고
    "step" : int        // OPEN_QUESTION이면 값이 있고
    "answerNo" : int    // OPEN_ANSWER이면 값이 있고
    "playUserStatus" : int // PLAY, LOSER, VIEWER
    "viewerCount" : Long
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