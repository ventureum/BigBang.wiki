# TCR Apis CORS Test
- [Project](#Project)
- [Get Project](#GetProject)
- [Get Project List](#GetProjectList)
- [Milestone](#Milestone)
- [Get Milestone](#GetMilestone)
- [Add Proxy](#AddProxy)
- [Delete Proxy](#DeleteProxy)
- [Get Proxy List](#GetProxyList)


## Project <a name="Project"></a>

* Endpoint: /project

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/project', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "projectId": "0x001", 
        "admin": "0xAdmin001",
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456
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

## Milestone <a name="Milestone"></a>

* Endpoint: /milestone

```js
fetch('https://mfmybdhoea.execute-api.ca-central-1.amazonaws.com/beta/milestone', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({
        "projectId": "0x001", 
        "milestoneId": 1,
        "content": "[{offset: 0, length: 41, type: 'url'}]",
        "blockTimestamp": 123456,
        "startTime": 12345,
        "endTime": 123456,
        "state": "IN_PROGRESS"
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

