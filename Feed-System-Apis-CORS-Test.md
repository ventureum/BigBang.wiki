#Feed System Apis CORS Test
- [Feed Authentication](#FeedAuthentication)
- [Profile](#Profile)
- [Get Profile](#GetProfile)
- [Deactivate Actor](#DeactivateActor)
- [Feed Post](#FeedPost)
- [Get Feed Post](#GetFeedPost)
- [Get Recent Posts](#GetRecentPosts)
- [Get Batch Posts](#GetBatchPosts)
- [Feed Upvote](#FeedUpvote)
- [Get Recent Votes](#GetRecentVotes)
- [Attach Session](#AttachSession)
- [Get Session](#GetSession)
- [Refuel](#Refuel)

## Feed Authentication <a name="FeedAuthentication"></a>

## Profile <a name="Profile"></a>

* Endpoint: /profile

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/profile', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "actor": "0xdavid001",
        "userType": "KOL"
    })
})
.then(response => {console.log(response.json())})        
```

## Get Profile <a name="GetProfile"></a>

* Endpoint: /get-profile

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/get-profile', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "actor": "0xdavid001"
    })
})
.then(response => {console.log(response.json())}) 
```

## Feed Post <a name="FeedPost"></a>

* Endpoint: /feed-post

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/feed-post', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "actor": "0xdavid001",
       "boardId": "botTest2",
       "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
       "postHash": "0x001",
       "typeHash": "0x2fca5a5e",
       "content": {
           "title": "titleSample111",
           "text": "notification feed.",
           "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg auto=compress&cs=tinysrgb&h=750&w=1260",
            "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
       },
       "getStreamApiKey": "ju3pey94bxm5",
       "getStreamApiSecret": "8qrnjxhaga9rs6hen5jch5w3tyv3t7khwuesgruy95mkutq8ptcvp7zq4fz8ft28"
    })
})
.then(response => {console.log(response.json())}) 
```

## Get Feed Post <a name="GetFeedPost"></a>

* Endpoint: /get-feed-post

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/get-feed-post', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "postHash": "0x001",
        "requestor": "0xdavid003"
    })
})
.then(response => {console.log(response.json())}) 
```

## Get Recent Posts <a name="GetRecentPosts"></a>

* Endpoint: /get-recent-posts

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/get-recent-posts', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "actor": "0xdavid001",
       "typeHash": "0x2fca5a5e",
       "limit": 20
    })
})
.then(response => {console.log(response.json())}) 
```

## Get Batch Posts <a name="GetBatchPosts"></a>

* Endpoint: /get-batch-posts

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/get-batch-posts', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "postHashes": [
           "0x002",
           "0x003",
           "0x001"
       ]
    })
})
.then(response => {console.log(response.json())}) 
```

### Feed Upvote  <a name="FeedUpvote"></a>

* Endpoint: /feed-upvote

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/feed-upvote', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "actor": "0xdavid003",
       "postHash": "0x001",
       "value": 0
    })
})
.then(response => {console.log(response.json())}) 
```
## Get Recent Votes <a name="GetRecentVotes"></a>

* Endpoint: /get-recent-votes

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/get-recent-votes', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "actor": "0xdavid003"
    })
})
.then(response => {console.log(response.json())}) 
```

## Attach Session  <a name="AttachSession"></a>

* Endpoint: /attach-session

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/attach-session', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
       "actor": "0xdavid002",
       "postHash": "0x002",
       "startTime": 1534460640,
       "endTime": 1534464240,
       "content": {
          "title": "titleSample111",
          "text": "Introduction",
          "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
          "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
      },
      "getStreamApiKey": "c7hwtx39gue5",
      "getStreamApiSecret": "3xv25ttctta7eut7avex7zskm5y4k999h9ynpfhk7wq32wqxz5ywc9b239n4mhzk"
    })
})
.then(response => {console.log(response.json())})
```

## Get Session  <a name="GetSession"></a>

* Endpoint: /get-session

* Request 

```js
{
  "postHash": [string]
}
```

* Response

```js
{
  "session": {
    "actor": [string],
    "postHash": [string],
    "startTime": [Unix Timestamp],
    "endTime": [Unix Timestamp],
    "content": {
      "title": [string],
      "text": [string],
      "subtitle": [string],
      "image": [string]
    },
    "createdAt": [timeStamp],
    "updatedAt": [timeStamp]
  },
  "ok": [bool]
  "message" [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "postHash": "0x002"
}
```
* Response Example

```js
{
  "session": {
    "actor": "0xdavid002",
    "postHash": "0x002",
    "startTime": 1534460640,
    "endTime": 1534464240,
    "content": {
      "title": "titleSample111",
      "text": "one notification feed.",
      "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
      "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
    },
    "createdAt": "2018-09-07T08:45:26.812376Z",
    "updatedAt": "2018-09-07T08:45:26.812376Z"
  },
  "ok": true
}
```

### Refuel <a name="Refuel"></a>

* Endpoint: /refuel

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/refuel', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "actor": "0xdavid001",
        "fuel": 200,
        "reputation": 200,
        "milestonePoints": 200
    })
})
.then(response => {console.log(response.json())}) 
```
