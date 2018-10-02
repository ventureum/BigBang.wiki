# TCR APIs
- [New Project](#NewProject)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)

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
    "projectID": "0x001",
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
  "actor": [string] // address of an actor,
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
    "projectID": "0x001",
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
