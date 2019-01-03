# Feed System Apis
- [Feed Authentication](#Feed-Authentication)
- [Profile](#Profile)
- [Get Profile](#get-profile)
- [Get Batch Profiles](#get-batch-profiles)
- [Delete Batch Actors](#delete-batch-actors)
- [Get Actor UUID From Public Key](#get-actor-uuid-from-public-key)
- [Set Actor Private Key](#set-actor-private-key)
- [Get Actor Private Key](#get-actor-private-key)
- [Add Tracked Wallet Addresses](#add-tracked-wallet-addresses)
- [Delete Tracked Wallet Addresses](#delete-tracked-wallet-addresses)
- [Get Tracked Wallet Addresses](#get-tracked-wallet-addresses)
- [Deactivate Actor](#deactivate-actor)
- [Feed Post](#feed-post)
- [Get Feed Post](#get-feed-post)
- [Get Recent Posts](#get-recent-posts)
- [Get Batch Posts](#get-batch-posts)
- [Feed Upvote](#feed-upvote)
- [Get Recent Votes](#get-recent-votes)
- [Attach Session](#attach-session)
- [Get Session](#get-session)
- [Dev Refuel](#dev-refuel)
- [Refuel](#refuel)
- [Subscribe Board](#subscribe-board)
- [Unsubscribe Board](#unsubscribe-board)
- [Set Next Redeem](#set-next-redeem)
- [Get Next Redeem](#get-next-redeem)
- [Get Redeem History](#get-redeem-history)
- [Set Token Pool](#set-token-pool)
- [Get Redeem Block Info](#get-redeem-block-info)

## Feed Data Structure

- RedeemBlockInfo
- MilestonePointsRedeemRequest
- MilestonePointsRedeemHistory

(See Definitions: https://github.com/ventureum/BigBang/wiki/Feed-Data-Structure)

## Feed Authentication <a name="Feed-Authentication"></a>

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
  "actor": [string], (as UUID) 
  "userType": [string] [USER, KOL, ADMIN, PF]
  "username": [string],
  "photoUrl": [string|Optional],
  "telegramId": [string|Optional],
  "phoneNumber": [string|Optional],
  "publicKey": [string|Optional]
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
  "userType": "KOL",
  "photoUrl": "DASASDASDSAD",
  "telegramId": "wewe",
  "phoneNumber": "519sa314",
  "publicKey": "1232423"
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Get Profile <a name="get-profile"></a>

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
      "actorType": [string] [USER, KOL, ADMIN],
      "username": [string],
      "photoUrl": [string|Optional],
      "telegramId": [string|Optional],
      "phoneNumber": [string|Optional],
      "privateKey": [string|Optional]
      "level": [Number],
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
    "actor": "0x001",
    "actorType": "USER",
    "username": "David",
    "photoUrl": "DASASDASDSAD",
    "telegramId": "",
    "phoneNumber": "519sa314",
    "privateKey": "1232423"
    "level": 2,
    "rewardsInfo": {
      "fuel": 100,
      "reputation": 100,
      "milestonePoints": 0
    }
  },
  "ok": true
}
```

## Delete Batch Actors <a name="delete-batch-actors"></a>

* lambada: delete_batch_actors

* Request

```js
{
  "actorList": [ArrayOfString]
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
  "actorList": ["0xdavid002", "0xvencent002"]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Batch Profiles <a name="get-batch-profiles"></a>

* Endpoint: /get-batch-profiles

* Request

```js
{
  "actors": [ArrayOfString] // address of an actor,
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
  "profiles": [{
      "actor": [string],
      "actorType": [string] [USER, KOL, ADMIN],
      "username": [string],
      "photoUrl": [string|Optional],
      "telegramId": [string|Optional],
      "phoneNumber": [string|Optional],
      "privateKey": [string|Optional]
      "level": [Number],
      "rewardsInfo": {
          "fuel": [Number],
          "reputation": [Number],
          "milestonePoints": [Number]
      }
  },
  ...
  ]
}
```

* Request Example 

```js
{
  "actors": ["0xdavid002"]
}
```

* Response Example 

```js
{
  "profile": [{
    "actor": "0x001",
    "actorType": "USER",
    "username": "David",
    "photoUrl": "DASASDASDSAD",
    "telegramId": "",
    "phoneNumber": "519sa314",
    "privateKey": "1232423"
    "level": 2,
    "rewardsInfo": {
      "fuel": 100,
      "reputation": 100,
      "milestonePoints": 0
    }
  }],
  "ok": true
}
```


## Get Actor UUID From Public Key <a name="get-actor-uuid-from-public-key"></a>

* Endpoint: /get-actor-uuid-from-public-key

* Request

```js
{
  "publicKey": [string]
}
```

* Response

```js
{
  "actor": [string],
  "ok": [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example 

```js
{
  "publicKey": "1232423"
}
```

* Response Example 

```js
{
  "actor": "0xdavid002"
  "ok": true
}
```

## Set Actor Private Key <a name="set-actor-private-key"></a>

* Endpoint: /set-actor-private-key

* Request

```js
{
    "actor": [string],
    "privateKey": [string]
}
```

* Response

```js
{
  "ok": [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example 

```js
{ 
  "actor" : "0xdavid001",
  "privateKey": "1232423"
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Actor Private Key <a name="get-actor-private-key"></a>

* Endpoint: /get-actor-private-key

* Request

```js
{
    "actor": [string]
}
```

* Response

```js
{
  "privateKey": [string],
  "ok": [bool],
  "message" [ErrorInfo | Optional]
}
```

* Request Example 

```js
{ 
  "actor" : "0xdavid001"
}
```

* Response Example 

```js
{
  "privateKey": "1232423",
  "ok": true
}
```



## Add Tracked Wallet Addresses <a name="add-tracked-wallet-addresses"></a>

* Endpoint: /add-tracked-wallet-addresses

* Request

```js
{
  "actor": [string] // address of an actor,
  "walletAddressList": [ArrayOfString] // list of wallet addresses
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
  "walletAddressList" : ["0x0001", "0x0021"]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Delete Tracked Wallet Addresses <a name="delete-tracked-wallet-addresses"></a>

* Endpoint: /delete-tracked-wallet-addresses

* Request

```js
{
  "actor": [string] // address of an actor,
  "walletAddressList": [ArrayOfString] // list of wallet addresses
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
  "walletAddressList" : ["0x0001", "0x0021"]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## get Tracked Wallet Addresses <a name="get-tracked-wallet-addresses"></a>

* Endpoint: /get-tracked-wallet-addresses

* Request

```js
{
  "actor": [string] // address of an actor,
}
```

* Response

```js
{
  "walletAddressList": [ArrayOfString], // list of wallet addresses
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
  "walletAddressList" : ["0x0001", "0x0021"],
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

## Feed Post <a name="feed-post"></a>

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
    "image": [String],
    "meta": [String],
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
    "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
    "meta": "[{offset: 0, length: 41, type: 'url'}]"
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

## Get Feed Post <a name="get-feed-post"></a>

* Endpoint: /get-feed-post

* Request 

```js
{
  "postHash": [String]
  "requestor": [String | Optional]
}

```

* Response 

```js
{
  "post": {
      "actor": [String],
      "username": [String],
      "photoUrl": [String],
      "boardId": [String],
      "parentHash": [String],
      "postHash": [String],
      "postType": [String], // post type: ["POST", "COMMENT", "AIRDROP", "AUDIT"]
      "content": {
           "title": [String],
           "text": [String],
           "subtitle": [String],
           "image": [String],
           "meta": [String]
      }
     "deltaFuel": [Number],
     "deltaReputation": [Number],
     "deltaMilestonePoints": [Number],
     "withdrawableMPs": [Number],
     "repliesLength": [Number]
     "postVoteCountInfo": {
       "downvoteCount": [Number],
       "upvoteCount": [Number],
       "totalVoteCount": [Number]
     },
    "requestorVoteCountInfo": { // Optional and available when requestor is in Request 
       "downvoteCount": [Number],
       "upvoteCount": [Number],
       "totalVoteCount": [Number]
    }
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
    "username": "david",
    "photoUrl": "DASASDASDSAD",
    "boardId": "botTest2",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "postHash": "0x001",
    "postType": "POST",
    "content": {
      "title": "titleSample111",
      "text": "one notification feed.",
      "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
      "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
      "meta": "[{offset: 0, length: 41, type: 'url'}]"
    },
    "deltaFuel": -150,
    "deltaReputation": 0,
    "deltaMilestonePoints": 0,
    "withdrawableMPs": 0,
    "repliesLength": 0
  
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
 },
  "ok": true
}
```

## Get Recent Posts <a name="get-recent-posts"></a>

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
## Get Batch Posts <a name="get-batch-posts"></a>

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
         "username": [String],
         "photoUrl": [String],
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
      "username": "david",
      "photoUrl": "http://123.com",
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
      "username": "david1",
      "photoUrl": "http://456.com",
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
      "username": "david2",
      "photoUrl": "http://789.com",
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
### Feed Upvote  <a name="feed-upvote"></a>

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

## Get Recent Votes <a name="get-recent-votes"></a>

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

## Attach Session  <a name="attach-session"></a>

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

## Get Session  <a name="get-session"></a>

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

### Dev Refuel <a name="dev-refuel"></a>

* Endpoint: /dev-refuel

* Request 

```js
{
  "actor": [string],
  "fuel": [Number],
  "reputation": [Number],
  "milestonePoints": [Number]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xdavid001",
  "fuel": 200,
  "reputation": 200,
  "milestonePoints": 200
}
```
* Response Example

```js
{
  "ok": true
}
```

### Refuel <a name="refuel"></a>

* Endpoint: /refuel

* Request 

```js
{
  "actor": [string],]
}
```

* Response

```js
{
  "ok": [bool],
  "refuelAmount": [Number] 
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xdavid001"
}
```
* Response Example

```js
{
  "ok": true,
  "refuelAmount": 1000
}
```

### Subscribe Board <a name="subscribe-board"></a>

* Endpoint: /subscribe-board

* Request 

```js
{
  "actor": [string],
  "boardIds": [Array[string]]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "47fe37b4-18ae-60eb-87f2-0b0c21b5354c",
  "boardIds": ["0xc6c260628ca29dfacadb60c8bb41d15dadc0dbc133680f7322b1a1008739b64f"]
}
```
* Response Example

```js
{
  "ok": true,
}
```

### Unsubscribe Board <a name="unsubscribe-board"></a>

* Endpoint: /unsubscribe-board

* Request 

```js
{
  "actor": [string],
  "boardIds": [Array[string]]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "47fe37b4-18ae-60eb-87f2-0b0c21b5354c",
  "boardIds": ["0xc6c260628ca29dfacadb60c8bb41d15dadc0dbc133680f7322b1a1008739b64f"]
}
```
* Response Example

```js
{
  "ok": true,
}
```
### Set Next Redeem <a name="set-next-redeem"></a>


* Endpoint: /set-next-redeem

* Request 

```js
{
  "actor": [String],
  "milestonePoints": [Int]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xActor001",
  "milestonePoints": 6000
}
```
* Response Example

```js
{
  "ok": true,
}
```

### Get Next Redeem <a name="get-next-redeem"></a>


* Endpoint: /get-next-redeem

* Request 

```js
{
  "actor": [String]
}
```

* Response

```js
{
  "nextRedeem": {
    "actor": "0xActor001",
    "targetedMilestonePoints": [Int],
    "actualMilestonePoints": [Int],
    "estimatedTokens": [Int],
    "submittedAt": [Timestamp],
    "redeemBlockInfo": [RedeemBlockInfo]
  },
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
  "actor": "0xActor001"
}
```
* Response Example

```js
{
  "nextRedeem": {
    "actor": "0xActor001",
    "targetedMilestonePoints": 6000,
    "actualMilestonePoints": 0,
    "estimatedTokens": 0,
    "submittedAt": "2018-11-11T03:28:03.851714Z",
    "redeemBlockInfo": {
      "redeemBlock": 2550,
      "totalEnrolledMilestonePoints": 400,
      "tokenPool": 10000,
      "executedAt": "2018-11-15T00:00:00Z"
    }
  },
  "ok": true
}

```

### Get Redeem History <a name="get-redeem-history"></a>

* Endpoint: /get-redeem-history

```js
{
  "actor": [String]
  "limit": [Int]  // number of redeem history record per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "responseData": {
    "redeems": [ArrayOfMilestonePointsRedeemHistory]
    "nextCursor": [String],
  },
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
 {
     "actor": "0xActor001",
     "cursor": "MjU1NToweEFjdG9yMDAx",
     "limit": 3
 }
```
* Response Example

```js
{
"responseData": {
        "redeems": [
            {
              "actor": "0xActor001",
              "redeemBlock": 2555,
              "tokenPool": 10000,
              "totalEnrolledMilestonePoints": 400,
              "targetedMilestonePoints": 1000,
              "actualMilestonePoints": 100,
              "consumedMilestonePoints": 100,
              "redeemedTokens": 2500,
              "submittedAt": "2018-11-11T02:21:51.335292Z",
              "executedAt": "2018-11-15T00:00:00Z"
            },
            {
              "actor": "0xActor001",
              "redeemBlock": 2554,
              "tokenPool": 10000,
              "totalEnrolledMilestonePoints": 400,
              "targetedMilestonePoints": 1000,
              "actualMilestonePoints": 100,
              "consumedMilestonePoints": 100,
              "redeemedTokens": 2500,
              "submittedAt": "2018-11-11T02:21:51.335292Z",
              "executedAt": "2018-11-15T00:00:00Z"
            },
            {
              "actor": "0xActor001",
              "redeemBlock": 2553,
              "tokenPool": 10000,
              "totalEnrolledMilestonePoints": 400,
              "targetedMilestonePoints": 1000,
              "actualMilestonePoints": 100,
              "consumedMilestonePoints": 100,
              "redeemedTokens": 2500,
              "submittedAt": "2018-11-11T02:21:51.335292Z",
              "executedAt": "2018-11-15T00:00:00Z"
            }
        ],
        "nextCursor": "MjU1MjoweEFjdG9yMDAx"
    },
    "ok": true
}
```

### Set Token Pool <a name="set-token-pool"></a>

* Endpoint: /set-token-pool

```js
{
  "redeemBlockTimestamp": [Int] // unix for timestamp for one point in any redeemBlock
  "tokenPool": [Int]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
 {
     "redeemBlockTimestamp": 1542512947,
     "tokenPool": 1234500
 }
```
* Response Example

```js
{
  "ok": true
}
```

### Get Redeem Block Info <a name="get-redeem-block-info"></a>

* Endpoint: /get-redeem-block-info

```js
{
  "redeemBlockTimestamp": [Int] // unix for timestamp for one point in any redeemBlock
}
```

* Response

```js
{
  "redeemBlockInfo" :[RedeemBlockInfo]
  "ok": [bool],
  "message": [ErrorInfo | Optional]
}
```

* Request Example

```js
{
"redeemBlockTimestamp": 1542512947
}
```
* Response Example

```js
{
  "redeemBlockInfo": {
    "redeemBlock": 2550,
    "totalEnrolledMilestonePoints": 400,
    "tokenPool": 12344355534500,
    "executedAt": "2018-11-15T00:00:00Z"
  },
  "ok": true
}
```
