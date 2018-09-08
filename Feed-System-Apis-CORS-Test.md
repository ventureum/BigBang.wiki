
## deactivate-actor

```js
fetch('https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha/deactivate-actor', {
    method: "POST",
    mode: "cors",
    headers: {
        "Content-Type": "application/json; charset=utf-8"
    },
    body: JSON.stringify({actor: '0xdavid004'})
})
.then(response => {console.log(response.json())})
```