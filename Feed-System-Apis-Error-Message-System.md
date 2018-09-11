# Feed System Apis Error Message System

When Feed System Apis are processed with error, it will return an ErrorInfo object as message.

In the normal cases, the ErrorInfo includes three parts:  errorCode, errorCode and errorLocation. An optional error message is only included when errorCode is "General".

For example, calling feed-upvote api by an unknown actor, it will return like below:

```
{
  "ok": false,
  "message": {
    "errorCode": "NoActorExisting",
    "errorData": {
      "actor": "0xdavid00"
    },
    "errorLocation": "ProfileAccount"
  }
}
```


## ErrorCode 

- specifies which type of root cause the error is caused by

- currently, it supports the following ErrorCodes

```js
const InsufficientReputaionsAmount ErrorCode = "InsufficientReputaionsAmount"
const InsufficientFuelsAmount ErrorCode = "InsufficientFuelsAmount"
const NoActorExisting ErrorCode = "NoActorExisting"
const NoPostHashExisting ErrorCode = "NoPostHashExisting"
const ExceedingUpvoteLimit ErrorCode = "ExceedingUpvoteLimit"
const ExceedingDownvoteLimit ErrorCode = "ExceedingDownvoteLimit"
```

    - For the former example, the errorCode is "NoActorExisting" since  actor  "0xdavid00" does not exist



- If no root cause is matched with the above known types, return a General one like below. Also, errorMessage will be added into ErrorInfo for further analysis.

```js
const General ErrorCode = "General" 
```





## ErrorData 

- specifies the objectives and their values (key-value pairs) involved in the error

- For the former example, the errorCode is 

```
{
   "actor": "0xdavid00"
}
```

where actor is the objective and "0xdavid00" is its value


## ErrorLocation

- specifies the location where the error happens
- For the former example, the errorLocation is "ProfileAccount", since actor "0xdavid00" is not registered in ProfileAccount.


## ErrorLocation

- specifies the location where the error happens
- For the former example, the errorLocation is "ProfileAccount", since actor "0xdavid00" is not registered in ProfileAccount.

## ErrorMessage

- specifies the raw error message as a string where the error happens.


