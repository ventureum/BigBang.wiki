
 ## Project

Each project is uniquely identified with a Bytes32 hash UUID.

```json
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