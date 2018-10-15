# TCR APIs
- [Project](#Project)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)
- [Delete Project](#DeleteProject)
- [Milestone](#Milestone)
- [Get Milestone](#GetMilestone)
- [Delete Milestone](#DeleteMilestone)
- [Objective](#Objective)
- [Get Objective](#GetObjective)
- [Delete Objective](#DeleteObjective)
- [Rating Vote](#RatingVote)
- [Get Rating Vote List](#GetRatingVoteList)
- [Update Actor Rating Votes](#UpdateActorRatingVotes)
- [Adjust Proxy Votes](#AdjustProxyVotes)
- [Get Proxy Votes List By Principal](#GetProxyVotesListByPrincipal)
- [Add Proxy](#AddProxy)
- [Delete Proxy](#DeleteProxy)
- [Get Proxy List](#GetProxyList)

## Invoke URL
https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com

## TCR Data Structure

- Project
- Milestone
- MilestoneInfo
- MilestoneState
- Objective
- Rating Vote
- ObjectiveVotesInfo
- ProxyVotes
- ProxyVotesInfo

(See Definitions: https://github.com/ventureum/BigBang/wiki/TCR-Data-Structure)

## Project <a name="Project"></a>

* Endpoint: /project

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


## Get Project <a name="GetProject"></a>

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


## Get Project List <a name="GetProjectList"></a>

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
  "projects": [ArrayOfProject],
  "nextCursor": [String] // the base64 encoded starting index for the next page. If it is the last query, it is empty string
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
  "ok": true
}
```


## DeleteProject <a name="DeleteProject"></a>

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


## Milestone <a name="Milestone"></a>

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

## Get Milestone <a name="GetMilestone"></a>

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

## DeleteMilestone <a name="DeleteMilestone"></a>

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

## Objective <a name="Objective"></a>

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


## Get Objective <a name="GetObjective"></a>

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

## DeleteObjective <a name="DeleteObjective"></a>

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

## Rating Vote <a name="RatingVote"></a>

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

## Get Rating Vote List <a name="GetRatingVoteList"></a>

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
  "objectiveVotesInfo": [ObjectiveVotesInfo],
   "nextCursor": [String],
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
  "nextCursor": "MTUzOTEwODAwMjoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDI=",
  "ok": true
}
```

## Update Actor Rating Votes <a name="UpdateActorRatingVotes"></a>

* Endpoint: /update-actor-rating-votes

* Request

```js
{
 "actor": [String],
 "projectId": [String],
 "availableVotes": [Int],
 "receivedVotes": [Int]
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
 "availableVotes": 2000,
 "receivedVotes": 500
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Adjust Proxy Votes <a name="AdjustProxyVotes"></a>

This api is called when a principal (un)delegates votes to a proxy. If votes = 0, then remove the proxy from that principal's proxy list. If votes > 0, add proxy to the principal's proxy list if it has not been added.

* Endpoint: /adjust_proxy_votes

* Request

```js
{
 "actor": [String],
 "projectId": [String],
 "proxy": [String],
 "blockTimestamp": [Int],
 "votes": [Int]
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
 "proxy": "0xActor002",
 "blockTimestamp": 1123124,
 "votes": 500
}
```

* Response Example 

```js
{
  "ok": true
}
```

## Get Proxy Votes List By Principal <a name="GetProxyVotesListByPrincipal"></a>

* Endpoint: /get-proxy-votes-list-by-principal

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
  "ProxyVotesInfo": [ProxyVotesInfo],
   "nextCursor": [String],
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
    "cursor": "MTUzOTEwODAwNDoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDQ="
}
```

* Response Example 

```js
{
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
  "nextCursor": "MTUzOTEwODAwMjoweFByb2plY3RJZDAwMTowMDAwMDAwMDE6MDAwMDAwMDAxOjB4QWN0b3IwMDI=",
  "ok": true
}
```


# Add Proxy <a name="AddProxy"></a>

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


## Delete Proxy <a name="DeleteProxy"></a>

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


## Get Proxy List <a name="GetProxyList"></a>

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
  "ok": [bool],
  "message": [ErrorInfo | Optional],
  "proxies": [ArrayOfString]
  ],
  "nextCursor": [String] // the base64 encoded starting index for the next page. If it is the last query, it is empty string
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
  "proxies": [
    "0xproxy004"
    "0xproxy003"
  ],
  "ok": true
}
```
