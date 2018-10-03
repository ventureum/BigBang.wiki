
 ## Project

Each project is uniquely identified with a Bytes32 hash UUID.

```js
{
  projectId: [string] // bytes32 uuid
  admin: [string] // address of the creator
  avgRating: [int] // 0 ~ 50 representing 0 ~ 5.0
  milestoneInfo: {
    currMilestone: [int] // current milestone id
    numMilestones: [int] // total number of milestones
    numMilestonesCompleted: [int] // number of milestones completed
    milestones: [ [Milestone] ... ]
  }
  content: [string] // json string of project info
}
```

## Milestone

Each milestone is identified by an incremental int id in each Project.

```js
{
  id: [int] // milestone id, started incrementally from 0
  content: [string] // json string of milestone info
  startTime: [int] // unix timestamp of the starting time
  endTime: [int] // unix timestamp of the ending time
  numObjs: [int] // number of objectives
  avgRating: [int] // 0 ~ 50 representing 0 ~ 5.0, avg rating of all objs
  objs: [ [Obj] ...]
}
```

## Objective

Each objective is identified by an incremental int id in each Milestone

```js
{
  id: [int] // obj id, started incrementally from 0
  content: [string] // json string of obj info
  totalRating: [int] // total rating from all auditors
  totalWeight: [int] // total voting weight from all auditors
}
```

## List of ratings for an obj

```js
{
  projectId: [int],
  milestoneId: [int],
  objId: [int],
  [ [RatingVote] ...] // list of RatingVote
}
```

## Vote data for a rating (RatingVote)

```js
{
  voter: [string] // address of the voter
  rating: [int] // 0 ~ 50 representing 0 ~ 5.0
  weight: [int] // voting weight of the voter
}
```

## List of Proxies 

* List of proxies to which users can delegate their voting weight

* This will be shown as a list of users to pick on frontend

```js
{
  [ [uuid] ... ] // uuid of users
}
```