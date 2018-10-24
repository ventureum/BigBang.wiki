# Feed System Development Stages

| stage | env        | purpose               |
|-------|------------|-----------------------|
| exp   | exp        | used for experimental test |
| alpha | test       | used for develop test |
| beta  | staging    | used for integration tests for front end|
| gamma | production | served for production | 

- the lambda functions served for each stage will be named in the following convention:
```
functionality_version_env
```
where functionality is function purpose, version is the function release version, and env is env type.

For exmaple, lambda function for profile api in version 3 for test env is named as profile_v3_test.