# TCR Apis
- [New Project](#NewProject)
- [Get Project](#GetProject)

## New Project <a name="NewProject"></a>

* Endpoint: /new-project

* Request

```js
{
  "actor": [string], (as UUID) 
  "userType": [string] [USER, KOL, ADMIN]
  "username": [string],
  "photoUrl": [string|Optional],
  "telegramId": [string|Optional],
  "phoneNumber": [string|Optional]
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
