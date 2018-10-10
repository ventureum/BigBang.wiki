# TCR APIs
- [Project](#Project)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)
- [Delete Project](#DeleteProject)
- [Milestone](#Milestone)
- [Get Milestone](#GetMilestone)
- [Delete Milestone](#DeleteMilestone)
- [Add Proxy](#AddProxy)
- [Delete Proxy](#DeleteProxy)
- [Get Proxy List](#GetProxyList)

## Invoke URL
https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com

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

* Response Example With Milestones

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
  "projects": [
    {
      "projectId": [String] // hash id
      "content": [String] // json string
      "avgRating": [Int]  // 0 ~ 50 representing 0 ~ 5.0
      "milestoneInfo": {
        "numMilestones": [Int] // total number of milestones
        "numMilestonesCompleted": [Int] // number of milestones completed
      },
      "createdAt": [timestamp],
      "updatedAt": [timestamp]
    },
    ...
  ],
  "nextCursor": [String] // the base64 encoded starting index for the next page. If it is the last query, it is empty string
}
```

* Request Example 

```js
{
  "limit":  2,
  "cursor": "NA==", // the base64 encoded starting index for index 4
}
```

* Response Example 

```js
{
  "projects": [
    {
      "projectId": "0xProject004",
      "content": "{offset: 0, length: 41, type: 'url'}",
      "avgRating": 20,
      "milestoneInfo": {
        "numMilestones": 5,
        "numMilestonesCompleted": 8
      },
      "createdAt": "2018-10-02T23:05:37.621707Z",
      "updatedAt": "2018-10-02T23:05:37.621707Z"
    },
    {
      "projectId": "0xProject003",
      "content": "{offset: 0, length: 41, type: 'url'}",
      "avgRating": 20,
      "milestoneInfo": {
        "numMilestones": 5,
        "numMilestonesCompleted": 8
      },
      "createdAt": "2018-10-02T23:05:36.92692Z",
      "updatedAt": "2018-10-02T23:05:36.92692Z"
    }
  ],
  "nextCursor": "Mg==", // the base64 encoded starting index for index 2
}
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
