# Auth Level 

Currently, we have four auth level overlaying on lambda operations on database.

| Auth Level                      | Description| 
|---------------------------------|------------|
| AdminAuth                       |  will allow admin-type actor to get authorized to perform lambda operations|
| UserAuth                        |  will auth all users to get authorized to perform lambda operations|
| NoAuth                          |  No Auth Checking for lambda operations. Only used in uint tests to skip auth checking|

[^1]
# Feed APIs Auth Level

| Api                             | Auth Level | Note |
|---------------------------------|------------|------|
| feed-authentication             |UserAuth    | Not found     |
| profile                         |AdminAuth    |      |
| get-profile                     | NoAuth/UserAuth [²]   |Missing in Auth-System-How-to-and-Config|
| get-batch-profiles              | NoAuth/UserAuth [²]   |Missing in Auth-System-How-to-and-Config|
| set-actor-private-key           |UserAuth   |      |
| get-actor-private-key           |UserAuth    |      |
| get-actor-uuid-from-public-key  |UserAuth    |      |
| feed-post                       |UserAuth    |      |
| get-feed-post                   |UserAuth    |      |
| get-recent-posts                |UserAuth    |      |
| get-batch-posts                 |AdminAuth   |Missing in Auth-System-How-to-and-Config|
| attach-session                  |UserAuth    |Missing in Auth-System-How-to-and-Config|
| get-session                     |UserAuth    |Missing in Auth-System-How-to-and-Config|
| refuel                          |UserAuth    |Missing in Auth-System-How-to-and-Config|
| dev-refuel                      |AdminAuth   |      |
| feed-upvote                     |UserAuth    |      |
| get-recent-votes                |UserAuth    |      |
| feed-token-generator            |AdminAuth   |Missing in Auth-System-How-to-and-Config|
| reset-actor-fuel                |AdminAuth   |Missing in Auth-System-How-to-and-Config|
| add-tracked-wallet-addresses    |UserAuth    |      |
| delete-tracked-wallet-addresses |UserAuth    |      |
| get-tracked-wallet-addresses    |UserAuth    |      |
| set-next-redeem                 |UserAuth    |      |
| get-next-redeem                 |UserAuth    |      |
| get-redeem-history              |UserAuth    |      |
| set-token-pool                  |AdminAuth   |      |
| get-redeem-block-info           |NoAuth      |      |
| deactivate-actor                |AdminAuth   |      |
| subscribe-board                 |UserAuth    |      |
| unsubscribe-board               |UserAuth    |      |

[²]: #-NoAuth/UserAuth for get-(batch)-profile returns the following data

```js
{
  "profile": {
      "actor": [string], // NoAuth/UserAuth
      "actorType": [string] [USER, KOL, ADMIN], // NoAuth/UserAuth
      "username": [string], // NoAuth/UserAuth
      "photoUrl": [string|Optional], // NoAuth/UserAuth
      "telegramId": [string|Optional], // UserAuth
      "phoneNumber": [string|Optional], // UserAuth
      "privateKey": [string|Optional], // UserAuth
      "level": [Number], // NoAuth/UserAuth
      "rewardsInfo": { // NoAuth/UserAuth
          "fuel": [Number],
          "reputation": [Number],
          "milestonePoints": [Number]
      }
  }
}
```


# TCR APIs Auth Level

| Api                             | Auth Level | Note |
|---------------------------------|------------|------|
| project                         |AdminAuth   |      |
| add-milestone                   |AdminAuth   |      |
| activate-milestone              |AdminAuth    |      |
| finalize-milestone              |AdminAuth   |      |
| objective                       |AdminAuth   |      |
| get-project                     |NoAuth      |      |
| get-project-list                |NoAuth      |      |
| get-milestone                   |NoAuth      |Missing in Auth-System-How-to-and-Config|
| get-objective                   |NoAuth      |Missing in Auth-System-How-to-and-Config|
| rating-vote                     |AdminAuth   |      |
| add-proxy                       |AdminAuth   |      |
| update-available-delegate-votes |AdminAuth    |      |
| update-received_delegate-votes |AdminAuth    |       |
| update-batch_available-delegate-votes |AdminAuth    |      |
| update-batch_received-delegate-votes  |AdminAuth    |      |
| add-proxy-voting-for-principal        |AdminAuth    |      |
| get-rating-vote-list                  |NoAuth    |      |
| get-batch-rating-vote-list            |NoAuth    |      |
| get-proxy-voting-info                 |NoAuth     |      |
| get-batch-proxy-voting-info           |NoAuth     |      |
| finalize-validators                   |AdminAuth    |      |
| get-finalized-validators        |NoAuth    |      |
| get-batch-finalized-validators  |NoAuth    |      |
| delete-objective                |AdminAuth    |      |
| delete-milestone                |AdminAuth    |      |
| delete-project                  |AdminAuth   |      |
| get-proxy-list                  |NoAuth      |      |
| get-project-id-by-admin         |NoAuth      |      |
| delete-proxy                   |AdminAuth    |      |
| delete-batch-objectives                |AdminAuth    |      |
| batch-objectives                |AdminAuth    |      |