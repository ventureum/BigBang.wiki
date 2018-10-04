# TCR APIs
- [New Project](#NewProject)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)
- [Add Proxy](#AddProxy)
- [Delete Proxy](#DeleteProxy)
- [Get Proxy List](#GetProxyList)

## New Project <a name="NewProject"></a>

* Endpoint: /new-project

* Request

```js
{
    "projectId": [String] // hash id
    "content": [String] // json string
    "avgRating": [Int]  // 0 ~ 50 representing 0 ~ 5.0
    "milestoneInfo": {
        "numMilestones": [Int] // total number of milestones
        "numMilestonesCompleted": [Int] // number of milestones completed
    }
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
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "avgRating": 40,
    "milestoneInfo": {
        "numMilestones": 123,
        "numMilestonesCompleted": 20
    }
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
  "project": {
    "projectId": [String] // hash id
    "content": [String] // json string
    "avgRating": [Int]  // 0 ~ 50 representing 0 ~ 5.0
    "milestoneInfo": {
        "numMilestones": [Int] // total number of milestones
        "numMilestonesCompleted": [Int] // number of milestones completed
    },
    "createdAt": [timestamp],
    "updatedAt": [timestamp]
 }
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
  "project": {
    "projectId": "0x001",
    "content": "[{offset: 0, length: 41, type: 'url'}]",
    "avgRating": 40,
    "milestoneInfo": {
      "numMilestones": 123,
      "numMilestonesCompleted": 20
    },
    "createdAt": "2018-10-02T00:40:14.025701Z",
    "updatedAt": "2018-10-02T00:52:26.218281Z"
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

## Add Proxy <a name="AddProxy"></a>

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
