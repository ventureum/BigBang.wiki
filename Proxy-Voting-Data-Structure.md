For each user (principal or proxy), we have a table **ProxyVoting** storing the following data

```js
{
  actor: [string] // uuid
  projectId: [string]
  votes: [int] // number of available votes (for principals)
  receivedVotes: [int] // number of votes received from principals (for proxes)
  proxyList: [
    {
      actor: [string] // proxy uuid
      pct: [int] // 0 - 100 representing 0% ~ 100% of votes to be delegated
    }
    ...
  ]
}
```