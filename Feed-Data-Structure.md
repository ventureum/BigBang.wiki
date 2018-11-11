# Milestone Points Redeem History

```js
type MilestonePointsRedeemHistory struct {
  Actor                                string                          `json:"actor" db:"actor"`
  RedeemBlock                          RedeemBlock                     `json:"redeemBlock" db:"redeem_block"`
  TokenPool                            int64                           `json:"tokenPool" db:"token_pool"`
  TotalEnrolledMilestonePoints         MilestonePoint                  `json:"totalEnrolledMilestonePoints" db:"total_enrolled_milestone_points"`
  TargetedMilestonePoints              MilestonePoint                  `json:"targetedMilestonePoints" db:"targeted_milestone_points"`
  ActualMilestonePoints                MilestonePoint                  `json:"actualMilestonePoints" db:"actual_milestone_points"`
  ConsumedMilestonePoints              MilestonePoint                  `json:"consumedMilestonePoints" db:"consumed_milestone_points"`
  RedeemedTokens                       int64                           `json:"redeemedTokens" db:"redeemed_tokens"`
  SubmittedAt                          time.Time                       `json:"submittedAt" db:"submitted_at"`
  ExecutedAt                           time.Time                       `json:"executedAt" db:"executed_at"`
}

```

# Redeem Block Info

```js
type RedeemBlockInfo struct {
  RedeemBlock                  RedeemBlock          `json:"redeemBlock" db:"redeem_block"`
  TotalEnrolledMilestonePoints MilestonePoint       `json:"totalEnrolledMilestonePoints" db:"total_enrolled_milestone_points"`
  TokenPool                    int64                `json:"tokenPool" db:"token_pool"`
  ExecutedAt                   time.Time            `json:"executedAt" db:"executed_at"`
}
```

# Redeem Block Info

```js
type RedeemBlockInfo struct {
  RedeemBlock                  RedeemBlock          `json:"redeemBlock" db:"redeem_block"`
  TotalEnrolledMilestonePoints MilestonePoint       `json:"totalEnrolledMilestonePoints" db:"total_enrolled_milestone_points"`
  TokenPool                    int64                `json:"tokenPool" db:"token_pool"`
  ExecutedAt                   time.Time            `json:"executedAt" db:"executed_at"`
}
```

# Milestone Points Redeem Request

```js
type MilestonePointsRedeemRequest struct {
  Actor                              string                `json:"actor" db:"actor"`
  NextRedeemBlock                    int64                 `json:"nextRedeemBlock" db:"next_redeem_block"`
  TargetedMilestonePoints            MilestonePoint        `json:"targetedMilestonePoints" db:"targeted_milestone_points"`
  SubmittedAt                        time.Time             `json:"submittedAt" db:"updated_at"`
}
```