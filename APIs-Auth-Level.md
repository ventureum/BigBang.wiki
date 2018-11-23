# Auth Level 

Currently, we have four auth level overlaying on lambda operations on database.

| Auth Level                      | Description| 
|---------------------------------|------------|
| SuperAuth                       |            |
| AdminAuth                       |  will allow admin-type actor to pass auth and perform lambda operations|
| UserAuth                        |  will auth non-admin- actor with actor|
| NoAuth                          |  No Auth Checking for lambda operations. Only used in uint tests to skip auth checking|





# Feed APIs Auth Level

| Api                             | Auth Level | Note |
|---------------------------------|------------|------|
| feed-authentication             |            |      |
| profile                         |            |      |
| get-profile                     |            |      |
| get-batch-profiles              |            |      |
| get-actor-uuid-from-public-key  |            |      |
| set-actor-private-key           |            |      |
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