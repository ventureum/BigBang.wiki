# TCR APIs
- [New Project](#NewProject)
- [Get Project](#GetProject)

## New Project <a name="NewProject"></a>

* Endpoint: /new-project

* Request

```js
{
    projectId: [String] // hash id
    content: [String] // json string
    avgRating: [Int]  // 0 ~ 50 representing 0 ~ 5.0
    milestoneInfo: {
        numMilestones: [Int] // total number of milestones
        numMilestonesCompleted: [Int] // number of milestones completed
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
      "actorType": [string] [USER, KOL, ADMIN],
      "username": [string],
      "photoUrl": [string|Optional],
      "telegramId": [string|Optional],
      "phoneNumber": [string|Optional],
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
