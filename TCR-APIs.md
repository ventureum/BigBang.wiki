# TCR APIs
- [Project](#project)
- [Get Project](#get-project)
- [Get Project List](#get-project-List)
- [Get Project Id By Admin](#get-project-id-by-admin)
- [Delete Project](#delete-project)
- [Milestone](#milestone)
- [Add Milestone](#add-milestone)
- [Activate Milestone](#activate-milestone)
- [Finalize Milestone](#finalize-milestone)
- [Get Milestone](#get-milestone)
- [Delete Milestone](#delete-milestone)
- [Objective](#objective)
- [Batch Objectives](#batch-objectives)
- [Get Objective](#get-objective)
- [Delete Objective](#delete-objective)
- [Delete Batch Objectives](#delete-batch-objective)
- [Rating Vote](#rating-vote)
- [Get Rating Vote List](#get-rating-vote-list)
- [Get Batch Rating Vote List](#get-batch-rating-vote-list)
- [Update Available Delegate Votes](#update-available-delegate-votes)
- [Update Received Delegate Votes](#update-received-delegate-votes)
- [Update Batch Available Delegate Votes](#update-batch-available-delegate-votes)
- [Update Batch Received Delegate Votes](#update-batch-received-delegate-votes)
- [Add Proxy Voting For Principal](#add-proxy-voting-for-principal)
- [Get Proxy Voting Info](#get-proxy-voting-info)
- [Get Batch Proxy Voting Info](#get-batch-proxy-voting-info)
- [Add Proxy](#add-proxy)
- [Delete Proxy](#delete-proxy)
- [Get Proxy List](#get-proxy-list)
- [Finalize Validators](#finalize-validators)
- [Get Finalized Validators](#get-finalized-validators)
- [Get Batch Finalized Validators](#get-batch-finalized-validators)
- [Get Validator Recent Activities](#get-validator-recent-activities)

## Invoke URL
https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com

## TCR Data Structure

- Project
- Milestone
- MilestoneInfo
- MilestoneState
- Objective
- Rating Vote
- MilestoneValidatorsInfo
- ObjectiveVotesInfoKey
- ObjectiveVotesInfo
- ProxyVoting
- ProxyVotingInfoKey
- ProxyVotingInfo
- MilestoneValidatorsInfoKey
- RatingVoteActivity


(See Definitions: https://github.com/ventureum/BigBang/wiki/TCR-Data-Structure)

## Project <a name="project"></a>

* Endpoint: /project
add-proxy-voting-for-principal
* Request

```js
{
    "projectId": [String],
    "admin": [String],
    "content": [String],
    "blockTimestamp": [Int]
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
  "projectId": "0x001", 
  "admin": "0xAdmin001",
  "content": "[{offset: 0, length: 41, type: 'url'}]",
  "blockTimestamp": 123456
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Get Project <a name="get-project"></a>

* Endpoint: /get-project

* Request

```js
{
  "projectId": [string]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
  "project": [Project]
 }
}
```

* Request Example 

```js
{
  "projectId": "0x001"
}
```

* Response Example Without Milestones

```js
{
  "project": {
    "projectId": "0x001",
    "admin": "0xAdmin001",
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456,
    "avgRating": 0,
    "milestonesInfo": {
      "currentMilestone": 0,
      "numMilestones": 0,
      "numMilestonesCompleted": 0,
      "milestones": null
    }
  },
  "ok": true
}
```

* Response Example With Milestones and Null Objectives for Milestones

```js
{
  "project": {
    "projectId": "0x001",
    "admin": "0xAdmin001",
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456,
    "avgRating": 0,
    "milestonesInfo": {
      "currentMilestone": 1,
      "numMilestones": 1,
      "numMilestonesCompleted": 0,
      "milestones": [
        {
          "projectId": "0x001",
          "milestoneId": 1,
          "content": "[{offset: 0, length: 41, type: 'url'}]",
          "startTime": 12345,
          "endTime": 123456,
          "blockTimestamp": 123456,
          "state": "IN_PROGRESS",
          "numObjectives": 0,
          "avgRating": 0,
          "objectives": null
        }
      ]
    }
  },
  "ok": true
}
```

* Response Example With Milestones and NonNull Objectives for Milestones

```js
{
  "project": {
    "projectId": "0x001",
    "admin": "0xAdmin001",
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456,
    "avgRating": 0,
    "milestonesInfo": {
      "currentMilestone": 1,
      "numMilestones": 2,
      "numMilestonesCompleted": 0,
      "milestones": [
        {
          "projectId": "0x001",
          "milestoneId": 1,
          "content": "[{offset: 0, length: 41, type: 'url'}]",
          "startTime": 12345,
          "endTime": 123456,
          "blockTimestamp": 123456,
          "state": "IN_PROGRESS",
          "numObjectives": 3,
          "avgRating": 0,
          "objectives": [
            {
              "projectId": "0x001",
              "milestoneId": 1,
              "objectiveId": 1,
              "content": "[{offset: 0, length: 41, type: 'url'}]",
              "blockTimestamp": 123456,
              "avgRating": 0
            },
            {
              "projectId": "0x001",
              "milestoneId": 1,
              "objectiveId": 2,
              "content": "[{offset: 0, length: 41, type: 'url'}]",
              "blockTimestamp": 123456,
              "avgRating": 0
            },
            {
              "projectId": "0x001",
              "milestoneId": 1,
              "objectiveId": 3,
              "content": "[{offset: 0, length: 41, type: 'url'}]",
              "blockTimestamp": 123456,
              "avgRating": 0
            }
          ]
        },
        {
          "projectId": "0x001",
          "milestoneId": 2,
          "content": "[{offset: 0, length: 41, type: 'url'}]",
          "startTime": 12345,
          "endTime": 123456,
          "blockTimestamp": 123456,
          "state": "PENDING",
          "numObjectives": 0,
          "avgRating": 0,
          "objectives": null
        }
      ]
    }
  },
  "ok": true
}
```


## Get Project List <a name="get-project-list"></a>

* Endpoint: /get-project-list

* Request

```js
{
  "limit": [Int]  // number of projects per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional],
  "responseData": {
    "projects": [ArrayOfProject],
    "nextCursor": [String] // the base64 encoded starting index for the next page. If it is the last query, it is empty string
  }
}
```

* Request Example 

```js
{
  "limit":  1,
  "cursor": "MTIzNDU2OjB4MDAx"
}
```

* Response Example 

```js
{ 
  "responseData": {
    "projects": [
      {
        "projectId": "0x002",
        "admin": "0xAdmin001",
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456,
        "avgRating": 0,
        "milestonesInfo": {
          "currentMilestone": 1,
          "numMilestones": 2,
          "numMilestonesCompleted": 0,
          "milestones": null
        }
     }
    ],
    "nextCursor": "MTIzNDU2OjB4MDAx",
  },
  "ok": true
}
```

## Get Project Id By Admin <a name="get-project-id-by-admin"></a>

* Endpoint: /get-project-id-by-admin

* Request

```js
{
  "admin": [String]
}
```

* Response

```js
{
  "ok": [bool],
  "message": [ErrorInfo | Optional],
  "projectId": [String]
}
```

* Request Example 

```js
{
    "admin": "b69a0b3f-ebe9-5554-82b8-0f7cc4057e73"
}
```

* Response Example 

```js
{
  "projectId": "0x34b0720df51fc665a1a1c2c161c0d5ed75191f138329f83051ad7208fc0a06a2",
  "ok": true
}
```


## DeleteProject <a name="delete-project"></a>

* Endpoint: /delete-project

* Request

```js
{
    "projectId": [String]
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
  "projectId": "0x001"
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Milestone <a name="milestone"></a>

* Endpoint: /milestone 

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "content": [String],
    "blockTimestamp": [Int],
    "startTime": [Int],
    "endTime": [Int],
    "state": [MilestoneState]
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
    "projectId": "0x001", 
    "milestoneId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456,
    "startTime": 12345,
    "endTime": 123456,
    "state": "IN_PROGRESS"
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Add Milestone <a name="add-milestone"></a>

* Endpoint: /add-milestone 

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "content": [String],
    "blockTimestamp": [Int],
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
    "projectId": "0x001", 
    "milestoneId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Activate Milestone <a name="activate-milestone"></a>

* Endpoint: /activate-milestone 

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "blockTimestamp": [Int],
    "startTime": [Int]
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
    "projectId": "0xProjectId001", 
    "milestoneId": 5,
    "blockTimestamp": 123456,
    "startTime": 213
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Finalize Milestone <a name="finalize-milestone"></a>

* Endpoint: /finalize-milestone 

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "blockTimestamp": [Int],
    "endTime": [Int]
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
    "projectId": "0xProjectId001", 
    "milestoneId": 5,
    "blockTimestamp": 123456,
    "endTime": 213
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Get Milestone <a name="get-milestone"></a>

* Endpoint: /get-milestone

* Request

```js
{
  "projectId": [string],
  "milestoneId": [string]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
  "milestone": [Milestone]
 }
}
```

* Request Example 

```js
{
  "projectId": "0x001",
  "milestoneId": 1
}
```

* Response Example Without Objectives

```js
{
  "milestone": {
    "projectId": "0x001",
    "milestoneId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "startTime": 12345,
    "endTime": 123456,
    "blockTimestamp": 123456,
    "state": "IN_PROGRESS",
    "numObjectives": 0,
    "avgRating": 0,
    "objectives": null
  },
  "ok": true
}
```

* Response Example With Objectives

```js
{
  "milestone": {
    "projectId": "0x001",
    "milestoneId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "startTime": 12345,
    "endTime": 123456,
    "blockTimestamp": 123456,
    "state": "IN_PROGRESS",
    "numObjectives": 3,
    "avgRating": 0,
    "objectives": [
      {
        "projectId": "0x001",
        "milestoneId": 1,
        "objectiveId": 1,
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456,
        "avgRating": 0
      },
      {
        "projectId": "0x001",
        "milestoneId": 1,
        "objectiveId": 2,
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456,
        "avgRating": 0
      },
      {
        "projectId": "0x001",
        "milestoneId": 1,
        "objectiveId": 3,
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456,
        "avgRating": 0
      }
    ]
  },
  "ok": true
}
```

## DeleteMilestone <a name="delete-milestone"></a>

* Endpoint: /delete-milestone 

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int]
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
    "projectId": "0x001", 
    "milestoneId": 1
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Objective <a name="objective"></a>

* Endpoint: /objective

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int],
    "content": [String],
    "blockTimestamp": [Int]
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
  "projectId": "0x001", 
  "milestoneId": 1,
  "objectiveId": 1,
  "content": "[{offset: 0, length: 41, type: 'url'}]",
  "blockTimestamp": 123456
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Batch Objective <a name="batch-objective"></a>

* Endpoint: /batch-objectives

* Request

```js
{
   "requestList": [ {
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int],
    "content": [String],
    "blockTimestamp": [Int]
   },
   ....
  ]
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
  "requestList": [{
    "projectId": "0x001", 
    "milestoneId": 1,
    "objectiveId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456
  }]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Objective <a name="get-objective"></a>

* Endpoint: /get-objective

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional],
  "objective": [Objective]
 }
}
```

* Request Example 

```js
{
  "projectId": "0x001", 
  "milestoneId": 1,
  "objectiveId": 1
}
```

* Response Example

```js
{
  "objective": {
    "projectId": "0x001",
    "milestoneId": 1,
    "objectiveId": 1,
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "blockTimestamp": 123456,
    "avgRating": 0
  },
  "ok": true
}
```

## DeleteObjective <a name="delete-objective"></a>

* Endpoint: /delete-objective

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int]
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
  "projectId": "0x001", 
  "milestoneId": 1,
  "objectiveId": 1
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Batch Objective <a name="delete-batch-objective"></a>

* Endpoint: /delete-batch-objectives

* Request

```js
{
   "requestList": [ {
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int]
   },
   ....
  ]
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
  "requestList": [{
    "projectId": "0x001", 
    "milestoneId": 1,
    "objectiveId": 1
  }]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Rating Vote <a name="rating-vote"></a>

* Endpoint: /rating-vote

* Request

```js
{
    "projectId": [String],
    "milestoneId": [Int],
    "objectiveId": [Int],
    "voter": [String],
    "blockTimestamp": [Int],
    "rating": [Int],
    "weight": [Int],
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
    "projectId": "0xProjectId001",
    "milestoneId": 2,
    "objectiveId": 1,
    "voter": "0xActor001",
    "blockTimestamp": 1122,
    "rating": 120,
    "weight": 30 
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Rating Vote List <a name="get-rating-vote-list"></a>

* Endpoint: /get-rating-vote-list

* Request

```js
{
  "projectId": [String],
  "milestoneId": [Int],
  "objectiveId": [Int],
  "limit": [Int]  // number of RatingVote per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "responseData": {
    "objectiveVotesInfo": [ObjectiveVotesInfo],
    "nextCursor": [String],
  },
  "ok" [bool],
  "message" [ErrorInfo | Optional],
}
```


* Request Example 

```js
{
    "projectId": "0xProjectId001",
    "milestoneId": 1,
    "objectiveId": 1,
    "limit": 2,
    "cursor": "MTUzOTEwODAwNDoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDQ="
}
```

* Response Example 

```js
{
  "responseData":{
     "objectiveVotesInfo": {
       "projectId": "0xProjectId001",
       "milestoneId": 1,
       "objectiveId": 1,
       "ratingVotes": [
         {
           "voter": "0xActor004",
           "rating": 20,
           "weight": 30,
           "blockTimestamp": 1539108004
         },
         {
           "voter": "0xActor003",
           "rating": 20,
           "weight": 30,
           "blockTimestamp": 1539108003
         }
       ]
     },
     "nextCursor": "MTUzOTEwODAwMjoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDI="
  },
  "ok": true
}
```

## Get Batch Rating Vote List <a name="get-batch-rating-vote-list"></a>

* Endpoint: /get-batch-rating-vote-list

* Request

```js
{
 "objectiveVotesInfoKeyList" : [ArrayOfObjectiveVotesInfoKey]
}
```

* Response

```js
{
  "objectiveVotesInfoList ": [ArrayOfObjectiveVotesInfo],
  "ok" [bool],
  "message" [ErrorInfo | Optional],
}
```


* Request Example 

```js
{
 "objectiveVotesInfoKeyList": [{
    "projectId": "0xProjectId001",
    "milestoneId": 1,
    "objectiveId": 1
  }]
}
```

* Response Example 

```js
{
  "objectiveVotesInfoList": [
    {
      "projectId": "0xProjectId001",
      "milestoneId": 1,
      "objectiveId": 1,
      "ratingVotes": [
        {
          "voter": "0xActor006",
          "block_timestamp": 1539108005,
          "rating": 20,
          "weight": 30
        },
        {
          "voter": "0xActor005",
          "block_timestamp": 1539108005,
          "rating": 20,
          "weight": 30
        },
        {
          "voter": "0xActor004",
          "block_timestamp": 1539108004,
          "rating": 20,
          "weight": 30
        },
        {
          "voter": "0xActor003",
          "block_timestamp": 1539108003,
          "rating": 20,
          "weight": 30
        },
        {
          "voter": "0xActor002",
          "block_timestamp": 1539108002,
          "rating": 20,
          "weight": 30
        },
        {
          "voter": "0xActor001",
          "block_timestamp": 1539108001,
          "rating": 20,
          "weight": 30
        }
      ]
    }
  ],
  "ok": true
}
```

## Update Available Delegate Votes <a name="update-available-delegate-votes"></a>

* Endpoint: /update-available-delegate-votes

* Request

```js
{
 "actor": [String],
 "projectId": [String],
 "availableDelegateVotes": [Int]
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
 "actor": "0xActor001",
 "projectId": "0xProjectId001",
 "availableDelegateVotes": 2000
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Update Received Delegate Votes <a name="update-received-delegate-votes"></a>

* Endpoint: /update-received-delegate-votes

* Request

```js
{
 "actor": [String],
 "projectId": [String],
 "receivedDelegateVotesDelta": [Int]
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
 "actor": "0xActor001",
 "projectId": "0xProjectId001",
 "receivedDelegateVotesDelta": 500
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Update Batch Available Delegate Votes <a name="update-batch-available-delegate-votes"></a>

* Endpoint: /update-batch-available-delegate-votes

* Request

```js
{
  "requestList": [{
    "actor": [String],
    "projectId": [String],
    "availableDelegateVotes": [Int]
  },
  ...
  ]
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
{ "requestList": [{
 "actor": "0xActor001",
 "projectId": "0xProjectId001",
 "availableDelegateVotes": 500
}]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Update Batch Received Delegate Votes <a name="update-batch-received-delegate-votes"></a>

* Endpoint: /update-batch-received-delegate-votes

* Request

```js
{
  "requestList": [{
    "actor": [String],
    "projectId": [String],
    "receivedDelegateVotesDelta": [Int]
  },
  ...
  ]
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
  "requestList":[{
    "actor": "0xActor001",
    "projectId": "0xProjectId001",
   "receivedDelegateVotesDelta": 500
 }]
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Add Proxy Voting For Principal <a name="add-proxy-voting-for-principal"></a>

This api is called when a principal (un)delegates votes to a proxy. If votes = 0, then remove the proxy from that principal's proxy list. If votes > 0, add proxy to the principal's proxy list if it has not been added.

* Endpoint: /add-proxy-voting-for-principal

* Request

```js
{
 "actor": [String],
 "projectId": [String],
 "proxyVotingList": [ArrayOfProxyVoting]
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
 "actor": "0xActor002",
 "projectId": "0xProjectId001",
 "proxyVotingList": [
    { 
      "proxy": "0xActor002",
      "blockTimestamp": 1123124,
      "votesInPercent": 10
    },
    { 
      "proxy": "0xActor003",
      "blockTimestamp": 1123122314,
      "votesInPercent": 20
    }
 ] 
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Proxy Voting Info <a name="get-proxy-voting-info"></a>

* Endpoint: /get-proxy-voting-info

* Request

```js
{ 
  "actor": [String], 
  "projectId": [String],
  "limit": [Int]  // number of Proxy Votes per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "responseData": {
    "proxyVotingInfo": [ProxyVotingInfo],
    "nextCursor": [String],
  },
  "ok" [bool],
  "message" [ErrorInfo | Optional],
}
```


* Request Example 

```js
{
 "actor": "0xActor001",
 "projectId": "0xProjectId001",
 "limit": 2,
 "cursor": "MTUzOTEwODAwNToweEFjdG9yMDAxOjB4UHJvamVjdElkMDAxOjB4QWN0b3IwMDc="
}
```

* Response Example 

```js
{
  "responseData": {
    "proxyVotingInfo": {
      "actor": "0xActor001",
      "projectId": "0xProjectId001",
      "availableDelegateVotes": 50,
      "receivedDelegateVotes": 60,
      "proxyVotingList": [
        {
          "proxy": "0xActor007",
          "blockTimestamp": 1539108005,
          "votesInPercent": 10
        },
        {
          "proxy": "0xActor006",
          "blockTimestamp": 1539108005,
          "votesInPercent": 10
        }
      ]
    },
    "nextCursor": "MTUzOTEwODAwNDoweEFjdG9yMDAxOjB4UHJvamVjdElkMDAxOjB4QWN0b3IwMDU=",
  },
  "ok": true
}
```
## Get Batch Proxy Voting Info <a name="get-batch-proxy-voting-info"></a>

* Endpoint: /get-batch-proxy-voting-info

* Request

```js
{
  ProxyVotingInfoKeyList: [ArrayOfProxyVotingInfoKey]
}
```

* Response

```js
{
  "ProxyVotingInfoList": [ArrayOfProxyVotingInfo],
  "ok" [bool],
  "message" [ErrorInfo | Optional]
 }
}
```

* Request Example 

```js
{
    "proxyVotingInfoKeyList" : [
     {
            "actor": "0xActor001",
            "projectId": "0xProjectId001" 
      }
     ]
}
```
* Response Example 

```js
{
  "proxyVotingInfoList": [
    {
      "actor": "0xActor001",
      "projectId": "0xProjectId001",
      "availableDelegateVotes": 50,
      "receivedDelegateVotes": 60,
      "proxyVotingList": [
        {
          "proxy": "0xActor007",
          "block_timestamp": 1539108005,
          "votesInPercent": 10
        },
        {
          "proxy": "0xActor006",
          "block_timestamp": 1539108005,
          "votesInPercent": 10
        },
        {
          "proxy": "0xActor005",
          "block_timestamp": 1539108004,
          "votesInPercent": 20
        },
        {
          "proxy": "0xActor004",
          "block_timestamp": 1539108003,
          "votesInPercent": 20
        },
        {
          "proxy": "0xActor003",
          "block_timestamp": 1539108002,
          "votesInPercent": 20
        },
        {
          "proxy": "0xActor002",
          "block_timestamp": 1539108001,
          "votesInPercent": 20
        }
      ]
    }
  ],
  "ok": true
}
```

# Add Proxy <a name="add-proxy"></a>

* Endpoint: /add-proxy

* Request

```js
{
  "proxy": [String] // uuid 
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
  "proxy": "0xProxy001"
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Delete Proxy <a name="delete-proxy"></a>

* Endpoint: /delete-proxy

* Request

```js
{
  "proxy": [String] // uuid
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
  "proxy": "0xProxy001"
}
```

* Response Example 

```js
{
  "ok": true
}
```


## Get Proxy List <a name="get-proxy-list"></a>

* Endpoint: /get-proxy-list

* Request

```js
{
  "limit": [Int]  // number of proxies per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "responseData": {
    "proxies": [ArrayOfString]
    "nextCursor": [String] // the base64 encoded starting index for the next page. If it is the last query, it is empty string
  },
  "ok": [bool],
  "message": [ErrorInfo | Optional],

}
```

* Request Example 

```js
{
  "limit":  2,
  "cursor": "NA==" // the base64 encoded starting index for index 4
}
```

* Response Example 

```js
{ 
 "responseData": {
    "proxies": [
      "0xproxy004"
      "0xproxy003"
    ],
    "nextCursor": "ADDSFFSD",,
  },
  "ok": true
}
```


## Finalize Validators <a name="finalize-validators"></a>

* Endpoint: /finalize-validators

* Request

```js
{
  "projectId": [string],
  "milestoneId": [string],
  "validators": [ArrayOfString]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo | Optional]
 }
}
```

* Request Example 

```js
{
  "projectId": "0x001",
  "milestoneId": 1,
  "validators": ["0x001", "0x002"]
}
```
* Response Example 

```js
{
  "ok": true
}
```

## Get Finalized Validators <a name="get-finalized-validators"></a>

* Endpoint: /get-finalized-validators

* Request

```js
{
  "projectId": [string],
  "milestoneId": [string]
}
```

* Response

```js
{
  "validators": [ArrayOfString],
  "ok" [bool],
  "message" [ErrorInfo | Optional]
 }
}
```

* Request Example 

```js
{
  "projectId": "0x001",
  "milestoneId": 1
}
```
* Response Example 

```js
{
  "validators": ["0x001", "0x002"]
  "ok": true
}
```

## Get Batch Finalized Validators <a name="get-batch-finalized-validators"></a>

* Endpoint: /get-batch-finalized-validators

* Request

```js
{
  MilestoneValidatorsInfoKeyList: [ArrayOfMilestoneValidatorsInfoKey]
}
```

* Response

```js
{
  "milestoneValidatorsInfoList": [ArrayOfMilestoneValidatorsInfo],
  "ok" [bool],
  "message" [ErrorInfo | Optional]
 }
}
```

* Request Example 

```js
{
    "milestoneValidatorsInfoKeyList" : [
     {
            "projectId": "0xProjectId001", 
            "milestoneId": 1
      }
     ]
}
 
```
* Response Example 

```js
{
  "milestoneValidatorsInfoList": [
    {
      "projectId": "0xProjectId001",
      "milestoneId": 1,
      "validators": [
        "0xActor001",
        "0xActor002"
      ]
    }
  ],
  "ok": true
}
```

## Get Validator Recent Activities <a name="get-validator-recent-activities"></a>

* Endpoint: /get-validator-recent-activities

* Request

```js
{
  "actor": [String]
  "limit": [Int]  // number of validator recent activities per page
  "cursor": [String] // the base64 encoded starting index for the next page. If it is the first query, set it empty string
}
```

* Response

```js
{
  "responseData": {
    "ratingVoteActivities": [ArrayOfRatingVoteActivity]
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
  "responseData":{
     "ratingVoteActivities": [
         {
           "projectId": "0xProjectId001",
           "milestoneId": 1,
           "objectiveId": 3,
           "blockTimestamp": 1539108004
           "rating": 20,
           "weight": 30
         },
         {
           "projectId": "0xProjectId001",
           "milestoneId": 1,
           "objectiveId": 2,
           "blockTimestamp": 1539108003
           "rating": 20,
           "weight": 30
         },
         {
           "projectId": "0xProjectId001",
           "milestoneId": 1,
           "objectiveId": 1,
           "blockTimestamp": 1539108002
           "rating": 20,
           "weight": 30
         },
     ],
     "nextCursor": "MTUzOTEwODAwMjoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDI="
  },
  "ok": true
}
```