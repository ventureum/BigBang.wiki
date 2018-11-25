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
| get-profile                     |UserAuth    |Missing in Auth-System-How-to-and-Config|
| get-batch-profiles              |            |      |
| get-actor-uuid-from-public-key  |UserAuth    |      |
| set-actor-private-key           |AdminAuth   |      |
| get-actor-private-key           |UserAuth    |      |
| add-tracked-wallet-addresses    |UserAuth    |      |
| delete-tracked-wallet-addresses |UserAuth    |      |
| get-tracked-wallet-addresses    |UserAuth    |      |
| deactivate-actor                |AdminAuth   |      |
| feed-post                       |UserAuth    |      |
| get-feed-post                   |UserAuth    |      |
| get-recent-posts                |UserAuth    |      |
| get-batch-posts                 |            |      |
| feed-upvote                     |UserAuth    |      |
| get-recent-votes                |UserAuth    |      |
| attach-session                  |            |      |
| get-session                     |            |      |
| dev-refuel                      |AdminAuth   |      |
| refuel                          |            |Missing in Auth-System-How-to-and-Config|
| subscribe-board                 |            |      |
| unsubscribe-board               |            |      |
| set-next-redeem                 |UserAuth    |      |
| get-next-redeem                 |UserAuth    |      |
| get-redeem-history              |UserAuth    |      |
| set-token-pool                  |AdminAuth   |      |
| get-redeem-block-info           |NoAuth      |      |