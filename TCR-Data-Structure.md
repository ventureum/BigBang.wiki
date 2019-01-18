
 ## Project

Each project is uniquely identified with a Bytes32 hash UUID.

```js
type Project struct {
  ProjectId      string          `json:"projectId,required"`        // bytes32 uuid
  Admin          string          `json:"admin,required"`            // address of the creator
  Content        string          `json:"content,required"`          // json string of project info
  BlockTimestamp  int64          `json:"blockTimestamp,required"`   // block timestamp when project is created on chain
  AvgRating      int64           `json:"avgRating,required"`        //  0 ~ 50 representing 0 ~ 5.0
  MilestonesInfo *MilestonesInfo `json:"milestonesInfo,required"`   // null if no MilestonesInfo available 
}
```

## MilestonesInfo

```js 
type MilestonesInfo struct {
  CurrentMilestone int64 `json:"currentMilestone,required"`  // milestone ID for the current milestone in IN_PROGRESS milestone state
  NumMilestones int64 `json:"numMilestones,required"` //  number of milestones for the project 
  NumMilestonesCompleted int64 `json:"numMilestonesCompleted,required"`  //  number of milestones in COMPLETE milestone state for the project
  Milestones *[]Milestone `json:"milestones,omitempty"` // list of Milestone for the project
}
```

## Milestone

Each milestone is identified by an incremental int id in each Project.

```js
 type Milestone struct {
  ProjectId      string         `json:"projectId,required"`
  MilestoneId    int64          `json:"milestoneId,required"`     // milestone id, started incrementally from 1
  Content        string         `json:"content,required"`         // json string of milestone info
  StartTime      int64          `json:"startTime,required"`       // unix timestamp of the starting time
  EndTime        int64          `json:"endTime,required"`         // unix timestamp of the ending time
  BlockTimestamp int64          `json:"blockTimestamp,required"`  // block timestamp when milestone is created on chain
  State          MilestoneState `json:"state,required"`           // state of the milestone
  NumObjectives  int64          `json:"numObjectives,required"`   // number of objectives
  AvgRating      int64          `json:"avgRating,required"`       // 0 ~ 50 representing 0 ~ 5.0, avg rating of all objectives
  Objectives     *[]Objective   `json:"objectives,required"`      // List of Objectives for milestone
}
```

## MilestoneState

```js
type MilestoneState string
Three States: ["COMPLETE"| "IN_PROGRESS" | "PENDING"]
```
## Objective

Each objective is identified by an incremental int id in each Milestone

```js
type Objective struct {
  ProjectId      string        `json:"projectId,required"`
  MilestoneId   int64          `json:"milestoneId,required"`
  ObjectiveId   int64          `json:"objectiveId,required"`  // objective id, started incrementally from 1
  Content       string         `json:"content,required"`      // json string of objective info
  BlockTimestamp  int64        `json:"blockTimestamp,required"` // block timestamp when objective is created on chain
  AvgRating      int64         `json:"avgRating,required"` // 0 ~ 50 representing 0 ~ 5.0, avg rating of the objective
}
```

## MilestoneValidatorsInfoKey

type MilestoneValidatorsInfoKey struct {
  ProjectId      string        `json:"projectId,required"`
  MilestoneId   int64          `json:"milestoneId,required"`
}

## MilestoneValidatorsInfo
type MilestoneValidatorsInfo struct {
  MilestoneValidatorsInfoKey
  MilestoneId   int64          `json:"milestoneId,required"`
  Validators    *[]string         `json:"validators,required"`
}

## Rating Vote

```js
type RatingVote struct {
  Voter string `json:"voter,required"`
  Rating int64 `json:"rating,required"`
  Weight int64 `json:"weight,required"`
  BlockTimestamp  int64  `json:"blockTimestamp,required"`
}
```

## ObjectiveVotesInfoKey

```js
type ObjectiveVotesInfoKey struct {
  ProjectId     string         `json:"projectId,required"`
  MilestoneId   int64          `json:"milestoneId,required"`
  ObjectiveId   int64          `json:"objectiveId,required"`
}
```

## ObjectiveVotesInfo

```js
type ObjectiveVotesInfo struct {
  ProjectId     string         `json:"projectId,required"`
  MilestoneId   int64          `json:"milestoneId,required"`
  ObjectiveId   int64          `json:"objectiveId,required"`
  RatingVotes   *[]RatingVote  `json:"ratingVotes,required"`
}

```

## ProxyVoting

```
type ProxyVoting struct {
  Proxy          string `json:"proxy,required"` // proxy uuid
  BlockTimestamp int64  `json:"blockTimestamp,required"`
  VotesInPercent int64  `json:"votesInPercent,required"` // 0 - 100 representing 0% ~ 100% of votes to be delegated
}
```


## ProxyVotingInfoKey

```
type ProxyVotingInfoKey struct {
  Actor                  string         `json:"actor,required"`
  ProjectId              string         `json:"projectId,required"`
}
```


## ProxyVotingInfo

```
type ProxyVotingInfo struct {
  Actor string `json:"actor,required"`
  ProjectId  string   `json:"projectId,required"`
  AvailableDelegateVotes int64     `json:"availableDelegateVotes,required"` // number of available votes (for principals)
 
  ReceivedDelegateVotes  int64     `json:"receivedDelegateVotes,required"` // number of votes received from principals (for proxes)
  ProxyVotingList *[]ProxyVoting `json:"proxyVotingList,required"`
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

## RatingVoteActivity

```js
type RatingVoteActivity struct {
	ProjectId      string `json:"projectId,required" db:"project_id"`
	MilestoneId    int64  `json:"milestoneId,required" db:"milestone_id"`
	ObjectiveId    int64  `json:"objectiveId,required" db:"objective_id"`
	BlockTimestamp int64  `json:"blockTimestamp,required" db:"block_timestamp"`
	Rating         int64  `json:"rating,required" db:"rating"`
	Weight         int64  `json:"weight,required" db:"weight"`
}
``