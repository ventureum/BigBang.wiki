# TCR Apis CORS Test
- [New Project](#NewProject)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)
- [Add Proxy](#AddProxy)
- [Delete Proxy](#DeleteProxy)
- [Get Proxy List](#GetProxyList)


## New Project <a name="NewProject"></a>

* Endpoint: /new-project

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/new-project', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "projectId": "0x001", 
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "avgRating": 40,
        "milestoneInfo": {
          "numMilestones": 123,
          "numMilestonesCompleted": 20
        }
    })
})
.then(response => {console.log(response.json())})        
```

## Get Project <a name="GetProject"></a>

* Endpoint: /get-project

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/get-project', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "projectId": "0x001", 
    })
})
.then(response => {console.log(response.json())})
```


## Get Project List <a name="GetProjectList"></a>

* Endpoint: /get-project-list

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/get-project-list', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "limit": 2, 
        "cursor": "NA=="
    })
})
.then(response => {console.log(response.json())})
```

## Add Proxy <a name="AddProxy"></a>

* Endpoint: /add-proxy

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/add-proxy', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "proxy": "0xProxy001", 
    })
})
.then(response => {console.log(response.json())})
```

## Delete Proxy <a name="DeleteProxy"></a>

* Endpoint: /delete-proxy

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/delete-proxy', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "proxy": "0xProxy001", 
    })
})
.then(response => {console.log(response.json())})
```

## Get Proxy List <a name="GetProxyList"></a>

* Endpoint: /get-proxy-list

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/get-proxy-list', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "limit": 2, 
        "cursor": "NA=="
    })
})
.then(response => {console.log(response.json())})
```

