# Feed System Apis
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

* Endpoint: /feed_token

* Request
```js
{
    feedSlug: [string] slug of the feed
    userId: [string]
}
```

* Reponse

```js
{
  token: [string] feed token
}
```

## Profile <a name="Profile"></a>

* Endpoint: /profile

* Request

```js
{
  "actor": [string],
  "userType": [string] [USER, KOL, ADMIN]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
}
```


* Request Example 

```js
{
  "actor": "0xdavid001",
  "userType": "KOL"
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Get Profile <a name="GetProfile"></a>

* Endpoint: /get-profile

* Request

```js
{
  "actor": [string] // address of an actor,
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
  "profile": {
      "actor": [string],
      "actorType ": [string] [USER, KOL, ADMIN],
      "rewardsInfo": {
          "fuel": [Number],
          "reputation": [Number],
          "milestonePoints": [Number]
      }
  }
}
```

* Request Example 

```js
{
  "actor": "0xdavid002"
}
```

* Response Example 

```js
{
  "profile": {
    "actor": "0xdavid002",
    "actorType": "KOL",
    "rewardsInfo": {
      "fuel": 50,
      "reputation": 100,
      "milestonePoints": 0
    }
  },
  "ok": true
}
```

## Deactivate Actor <a name="DeactivateActor"></a>

* Endpoint: /deactivate-actor

* Request

```js
{
  "actor": [string] // address of an actor,
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example 

```js
{
  "actor": "0xdavid002"
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Feed Post <a name="FeedPost"></a>

* Endpoint: /feed-post

* Request 

```js
{
  "actor": [String],
  "boardId": [String],
  "parentHash": [String],
  "postHash": [String],
  "typeHash": [String], // the first 4 bytes of the sha3 hash of the post type ["POST", "COMMENT", "AIRDROP", "AUDIT"])
  "content": {
    "title": [String],
    "text": [String],
    "subtitle": [String],
    "image": [String]
  },
  "getStreamApiKey": [String | Optional],
  "getStreamApiSecret": [String | Optional]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xdavid001",
  "boardId": "botTest2",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "postHash": "0x001",
  "typeHash": "0x2fca5a5e",
  "content": {
    "title": "titleSample111",
    "text": "notification feed.",
    "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
    "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
  },
  "getStreamApiKey": "ju3pey94bxm5",
  "getStreamApiSecret": "8qrnjxhaga9rs6hen5jch5w3tyv3t7khwuesgruy95mkutq8ptcvp7zq4fz8ft28"
}
```

* Response Example

```js
{
  "ok": true
}
```

## Get Feed Post <a name="GetFeedPost"></a>

* Endpoint: /get-feed-post

* Request 

```js
{
  "postHash": [string]
  "requestor": [string | Optional]
}

```

* Response 

```js
{
  "post": {
      "actor": [String],
      "boardId": [String],
      "parentHash": [String],
      "postHash": [String],
      "postType": [String], // post type: ["POST", "COMMENT", "AIRDROP", "AUDIT"]
      "content": {
           "title": [String],
           "text": [String],
           "subtitle": [String],
           "image": [String]
      }
     "deltaFuel": [Number],
     "deltaReputation": [Number],
     "deltaMilestonePoints": [Number],
     "withdrawableMPs": [Number],
     "repliesLength": [Number]
  },
  "postVoteCountInfo": {
    "downvoteCount": [Number],
    "upvoteCount": [Number],
    "totalVoteCount": [Number]
  },
  "requestorVoteCountInfo": { // Optional and available when requestor is in Request 
    "downvoteCount": [Number],
    "upvoteCount": [Number],
    "totalVoteCount": [Number]
  },
  "ok" [bool],
  "message" [ErrorInfo | Optional]
}
```
* Request Example 

```js
{
  "postHash": "0x001",
  "requestor": "0xdavid003"
}
```

* Response Example 

```js
{
  "post": {
    "actor": "0xdavid001",
    "boardId": "botTest2",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "postHash": "0x001",
    "postType": "POST",
    "content": {
      "title": "titleSample111",
      "text": "one notification feed.",
      "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
      "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
    },
    "deltaFuel": -150,
    "deltaReputation": 0,
    "deltaMilestonePoints": 0,
    "withdrawableMPs": 0,
    "repliesLength": 0
  },
  "postVoteCountInfo": {
    "downvoteCount": 1,
    "upvoteCount": 1,
    "totalVoteCount": 2
  },
  "requestorVoteCountInfo": {
    "downvoteCount": 0,
    "upvoteCount": 0,
    "totalVoteCount": 0
  },
  "ok": true
}
```

## Get Recent Posts <a name="GetRecentPosts"></a>

* Endpoint: /get-recent-posts

* Request 

```js
{
  "actor": [string],
  "typeHash": [String], // the first 4 bytes of the sha3 hash of the post type ["POST", "COMMENT", "AIRDROP", "AUDIT"]
  "limit": [Number | Optional] // the upper limit of the numbers of recent posts, default is 20 
}

```

* Response 

```js
{
  "recentPosts": [
     {
         "postHash": [String],
         "actor": [String],
         "postType": [String], // post type: ["POST", "COMMENT", "AIRDROP", "AUDIT"]
         "deltaFuel": [Number],
         "deltaReputation": [Number],
         "deltaMilestonePoints": [Number],
         "withdrawableMPs": [Number],
         "createdAt": [timeStamp],
         "updatedAt": [timeStamp]
     },
    ...
  ],
  "ok": [bool],
  "message": [ErrorInfo | Optional]
....
}
```
* Request Example 

```js
{
  "actor": "0xdavid001",
  "typeHash": "0x2fca5a5e",
  "limit": 1
}
```

* Response Example 

```js
{
  "recentPosts": [
    {
      "postHash": "0x001",
      "actor": "0xdavid001",
      "postType": "POST",
      "deltaFuel": -150,
      "deltaReputation": 0,
      "deltaMilestonePoints": 0,
      "withdrawableMPs": 0,
      "createdAt": "2018-09-07T08:11:11.777936Z",
      "updatedAt": "2018-09-07T09:45:13.748197Z"
    }
  ],
  "ok": true
}
```
## Get Batch Posts <a name="GetBatchPosts"></a>

* Endpoint: /get-batch-posts

* Request 

```js
{
  "postHashes": [Array[string]]
}

```

* Response 

```js
{
  "posts": [
     {
         "actor": [String],
         "boardId": [String],
         "parentHash": [String],
         "postHash": [String],
         "postType": [String], //(post type ["POST", "COMMENT", "AIRDROP", "AUDIT"])
         "content": {
              "title": [String],
              "text": [String],
              "subtitle": [String],
              "image": [String]
         },
        "deltaFuel": [Number],
        "deltaReputation": [Number],
        "deltaMilestonePoints": [Number],
        "withdrawableMPs": [Number],
        "repliesLength": [Number]
     },
    ...
  ],
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```
* Request Example 

```js
{
  "postHashes": [
    "0x002",
    "0x003",
    "0x001"
  ]
}
```

* Response Example 

```js
{
  "posts": [
    {
      "actor": "0xdavid002",
      "boardId": "botTest2",
      "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "postHash": "0x002",
      "postType": "POST",
      "content": {
        "title": "titleSample111",
        "text": "sda.",
        "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
        "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
      },
      "deltaFuel": -50,
      "deltaReputation": 0,
      "deltaMilestonePoints": 0,
      "withdrawableMPs": 0,
      "repliesLength": 0
    },
    {
      "actor": "0xdavid003",
      "boardId": "botTest2",
      "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "postHash": "0x003",
      "postType": "POST",
      "content": {
        "title": "titleSample111",
        "text": "Introduction.",
        "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
        "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
      },
      "deltaFuel": -50,
      "deltaReputation": 0,
      "deltaMilestonePoints": 0,
      "withdrawableMPs": 0,
      "repliesLength": 0
    },
    {
      "actor": "0xdavid001",
      "boardId": "botTest2",
      "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "postHash": "0x001",
      "postType": "POST",
      "content": {
        "title": "titleSample111",
        "text": "Introduction",
        "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
        "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
      },
      "deltaFuel": -150,
      "deltaReputation": 0,
      "deltaMilestonePoints": 0,
      "withdrawableMPs": 0,
      "repliesLength": 0
    }
  ],
  "ok": true
}
```
### Feed Upvote  <a name="FeedUpvote"></a>

* Endpoint: /feed-upvote

* Request 

```js
{
  "actor": [String],
  "postHash": [String],
  "value": [Number]  (1: UPVOTE or -1: DOWNVOTE or 0: LOOKUP)
}
```

* Response

```js
{
  "voteInfo": {
    "actor": [string],
    "postHash": [string],
    "rewardsInfo": { 
      "fuel": [Number],
      "reputation": [Number],
      "milestonePoints": [Number]
    },
    "fuelCost": [Number],
    "postVoteCountInfo": {
      "downvoteCount": [Number],
      "upvoteCount": [Number],
      "totalVoteCount": [Number]
    },
    "requestorVoteCountInfo": {
      "downvoteCount": [Number],
      "upvoteCount": [Number],
      "totalVoteCount": [Number]
    }
  },
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example 

```js
{
  "actor": "0xdavid003",
  "postHash": "0x001",
  "value": 0
}
```

* Response Example 
```js
{
  "voteInfo": {
    "actor": "0xdavid003",
    "postHash": "0x001",
    "rewardsInfo": {
      "fuel": 35,
      "reputation": 100,
      "milestonePoints": 0
    },
    "fuelCost": 10,
    "postVoteCountInfo": {
      "downvoteCount": 2,
      "upvoteCount": 1,
      "totalVoteCount": 3
    },
    "requestorVoteCountInfo": {
      "downvoteCount": 1,
      "upvoteCount": 0,
      "totalVoteCount": 1
    }
  },
  "ok": true
}
```

## Get Recent Votes <a name="GetRecentVotes"></a>

* Endpoint: /get-recent-votes

* Request 

```js
{
  "actor": [String],
  "limit": [Number | Optional] // the upper limit of the numbers of recent posts, default is 20 
}
```

* Response

```js
{
  "recentVotes": [
    {
      "uuid": [string],
      "actor": [string],
      "postHash": [string],
      "voteType": [string], // Vote type: ["DOWN", "UP"]
      "deltaFuel": [Number],
      "deltaReputation": [Number],
      "deltaMilestonePoints": [Number],
      "signedReputation": [Number],
      "createdAt": [timeStamp],
      "updatedAt": [timeStamp]
    },
    ...
  ],
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example 

```js
{
  "actor": "0xdavid003"
}
```

* Response Example 
```js
{
  "recentVotes": [
    {
      "uuid": "178a0dee-3ac3-4983-afdc-d06154a47a4c",
      "actor": "0xdavid001",
      "postHash": "0x001",
      "voteType": "DOWN",
      "deltaFuel": -13,
      "deltaReputation": 100,
      "deltaMilestonePoints": 100,
      "signedReputation": 0,
      "createdAt": "2018-09-07T08:17:01.468902Z",
      "updatedAt": "2018-09-07T16:29:12.043743Z"
    },
    {
      "uuid": "7265660d-1c12-4bf4-8833-84aa06e03cbf",
      "actor": "0xdavid001",
      "postHash": "0x001",
      "voteType": "UP",
      "deltaFuel": -20,
      "deltaReputation": 0,
      "deltaMilestonePoints": 0,
      "signedReputation": 0,
      "createdAt": "2018-09-07T08:16:44.954092Z",
      "updatedAt": "2018-09-07T08:16:44.954092Z"
    }
  ],
  "ok": true
}
```

## Attach Session  <a name="AttachSession"></a>

* Endpoint: /attach-session

* Request 

```js
{
  "actor": [string],
  "postHash": [string],
  "startTime": [Unix Timestamp],
  "endTime": [Unix Timestamp],
  "content": {
    "title": [string],
    "text": [string],
    "image": [string],
    "subtitle":[string]
  },
  "getStreamApiKey": [string | Optional],
  "getStreamApiSecret": [string | Optional]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xdavid002",
  "postHash": "0x002",
  "startTime": 1534460640,
  "endTime": 1534464240,
  "content": {
    "title": "titleSample111",
    "text": "Introduction\",
    "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
    "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
  },
  "getStreamApiKey": "c7hwtx39gue5",
  "getStreamApiSecret": "3xv25ttctta7eut7avex7zskm5y4k999h9ynpfhk7wq32wqxz5ywc9b239n4mhzk"
}
```
* Response Example

```js
{
  "ok": true
}
```

## Get Session  <a name="GetSession"></a>

* Endpoint: /get-session

* Request 

```js
{
  "postHash": [string]
}
```
```js
{
  "actor": [string],
  "postHash": [string],
  "startTime": [Unix Timestamp],
  "endTime": [Unix Timestamp],
  "content": {
    "title": [string],
    "text": [string],
    "image": [string],
    "subtitle":[string]
  },
  "getStreamApiKey": [string | Optional],
  "getStreamApiSecret": [string | Optional]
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

### Refuel Reputations

* Endpoint: /refuel_reputations

* Request 

```js
{
  "userAddress": [String],
  "reputations": [Number],
}
```

* Response

```js
{
  "ok": [bool],
  "message": [string]
}
```

* Request Example

```js
{
  "userAddress": "0x007",
  "reputations": 1000
}
```
* Request Example

```js
{
  "ok": true
}
```




* Response Example 

```js
{
  "ok": true,
  "reputations": 9997
}
```


### Session

Admin is able to attach a fixed-length session to a post by setting up starting time, ending time and session info.

* Endpoint: /attach_session

* Request

```js
{
  "actor": "0xdavid002",
  "postHash": "0x002",
  "startTime": 1534460640,
  "endTime": 1534464240,
  "content": {
    "title": "titleSample111",
    "text": "Introduction\nAs part of I'm he's![image](https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260)“best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow users to upload photos, follow other users, like photos, and see notification and aggregated feeds.\n\nOf course, how you use Stream depends greatly on the kind of application you’re building and your intention for the data, so the best practices we define for this photo sharing application may not line up exactly with your project or business model. Feel free to reach out to our support team if you have questions.\n\nRegardless of your use case, our best practice when accessing user feeds is to utilize a UUID for identifying things in your app (users, photos, etc) to avoid collisions. For the sake of this blog post, the examples below will use usernames to make ![image](https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260) it easier to follow along.\n\nWe created several feeds for our photo sharing app: two flat feeds, one aggregated feed and one notification feed.",
    "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
    "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
  },
  "getStreamApiKey": "c7hwtx39gue5",
  "getStreamApiSecret": "3xv25ttctta7eut7avex7zskm5y4k999h9ynpfhk7wq32wqxz5ywc9b239n4mhzk"
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string]
}
```
 
Get session info of a post

* Endpoint: /get_session

* Request

```js
{
  "postHash" [String]
}
```

* Response

```js
{
  "actor": [String],  // actor who setup the session
  "postHash": [String],
  "startTime": [Unix Timestamp],
  "endTIme": [Unix Timestamp],
  "content": {
    "title": [String],
    "text": [String],
    "subtitle": [String]
  }
}
```


