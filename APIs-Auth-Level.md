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
| feed-authentication             |UserAuth    | Not found     |
| profile                         |UserAuth    |      |
| get-profile                     |UserAuth    |Missing in Auth-System-How-to-and-Config|
| get-batch-profiles              |AdminAuth   |Missing in Auth-System-How-to-and-Config|
| set-actor-private-key           |AdminAuth   |      |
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
| feed_token_generator            |AdminAuth   |      |
| reset_actor_fuel                |AdminAuth   |      |
| add-tracked-wallet-addresses    |UserAuth    |      |
| delete-tracked-wallet-addresses |UserAuth    |      |
| get-tracked-wallet-addresses    |UserAuth    |      |
| set-next-redeem                 |UserAuth    |      |
| get-next-redeem                 |UserAuth    |      |
| get-redeem-history              |UserAuth    |      |
| set-token-pool                  |AdminAuth   |      |
| get-redeem-block-info           |NoAuth      |      |
| deactivate-actor                |AdminAuth   |      |
| subscribe-board                 |UserAuth    |Need Update|
| unsubscribe-board               |UserAuth    |Need Update|


# TCR APIs Auth Level

| Api                             | Auth Level | Note |
|---------------------------------|------------|------|
| feed-authentication             |UserAuth    | Not found     |
| profile                         |UserAuth    |      |
| get-profile                     |UserAuth    |Missing in Auth-System-How-to-and-Config|
| get-batch-profiles              |AdminAuth   |Missing in Auth-System-How-to-and-Config|
| set-actor-private-key           |AdminAuth   |      |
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
| feed_token_generator            |AdminAuth   |      |
| reset_actor_fuel                |AdminAuth   |      |
| add-tracked-wallet-addresses    |UserAuth    |      |
| delete-tracked-wallet-addresses |UserAuth    |      |
| get-tracked-wallet-addresses    |UserAuth    |      |
| set-next-redeem                 |UserAuth    |      |
| get-next-redeem                 |UserAuth    |      |
| get-redeem-history              |UserAuth    |      |
| set-token-pool                  |AdminAuth   |      |
| get-redeem-block-info           |NoAuth      |      |
| deactivate-actor                |AdminAuth   |      |
| subscribe-board                 |UserAuth    |Need Update|
| unsubscribe-board               |UserAuth    |Need Update|