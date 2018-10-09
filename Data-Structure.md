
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
  state: [string] [COMPLETE | IN_PROGRESS | PENDING] // state of the milestone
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

## Project Content
```js
{
  projectId: [string] // uuid of the project
  projectName: [string] // name of the project
  shortDescription: [string] // short description
  description: [string] // long description
  logo: [string] // url of the logo (128 x 128)
  wideLogo: [string] // url of the wide logo (600 x 300)
  video: [string] // url of the project video, must be youtube url
  website: [string] // url of the project website
  whitepaper: [string] // url of the project whitepaper
  category: [string]
  socialLinks: [ {type: [string], link: [string], followers: [int] } ... ] // list of social links (telegram, twitter ... )
  corporationInfo: {
    companyName: [string] // name of the company
    location: {
      country: [string]
      state: [string]
      city: [string]
      address: [string]
      postcode: [string]
    },
    contactInfo: [string]
    team: {
      teamSize: [int]
      members: [{
          name: [string]
          title: [string]
          link: [string] // url, e.g. linkedin
          avatar: [string] // avatar url
        } ... ] // list of team members
   }
  },
  token: {
    symbol: [string] // token symbol
    address: [string] // token address
    ico: {
      startTime: [int] // unix timestamp
      endTime: [int] // unix timestamp
      fundingGoal: [int] // in ETH
      price: [int] // e.g. 1000 =>  1 ETH = 1000 tokens
      KYC: [boolean]
      accept: [[string]] // list of accept token, e.g. ['ETH', 'BTC']
      cantParticipate: [[string]] // list of countries that can't participate, e.g. ['CHINA', 'USA']
    }
  }
}
```

## Milestone Content
```js
{
  title: [string]
  description: [string]
}
```

## Objective Content
```js
{
  title: [string]
  description: [string]
}
```

## Read/Write Operations

* read/write Project
* read/add/remove list of proxies
* read/write ratings for an obj