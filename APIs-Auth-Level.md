# Auth Level 

Currently, we have four auth level overlaying on lambda operations on database.

| Auth Level                      | Description| 
|---------------------------------|------------|
| AdminAuth                       |  will allow admin-type actor to get authorized to perform lambda operations|
| UserAuth                        |  will auth all users to get authorized to perform lambda operations|
| NoAuth                          |  No Auth Checking for lambda operations. Only used in uint tests to skip auth checking|





# Feed APIs Auth Level

| Api                             | Auth Level | Note |
|---------------------------------|------------|------|
| feed-authentication             |UserAuth    |      |
| profile                         |UserAuth    |      |
| get-profile                     |UserAuth    |      |
| get-batch-profiles              |            |      |
| get-actor-uuid-from-public-key  |UserAuth    |      |
| set-actor-private-key           |UserAuth    |      |
| get-actor-private-key           |            |      |
| add-tracked-wallet-addresses    |            |      |
| delete-tracked-wallet-addresses |            |      |
| get-tracked-wallet-addresses    |            |      |
| deactivate-actor                |            |      |
| feed-post                       |            |      |
| get-feed-post                   |            |      |
| get-recent-posts                |            |      |
| get-batch-posts                 |            |      |
| feed-upvote                     |            |      |
| get-recent-votes                |            |      |
| attach-session                  |            |      |
| get-session                     |            |      |
| dev-refuel                      |            |      |
| refuel                          |            |      |
| subscribe-board                 |            |      |
| unsubscribe-board               |            |      |
| set-next-redeem                 |            |      |
| get-next-redeem                 |            |      |
| get-redeem-history              |            |      |
| set-token-pool                  |            |      |
| get-redeem-block-info           |            |      |