# Cron Jobs

There are three cron jobs running in lambdas: feed_update_post_rewards, feed_redeem_milestone_points and reset_actor_fuel

## feed_update_post_rewards

Used to hourly update rewards (reputations and milestone points) for posts. 

## feed_redeem_milestone_points

Used to update total enrolled milestone points for next redeem block every 5 minutes. 

If next redeem block becomes the current redeem block, it will update update total enrolled milestone point first, calculate the tokens allocated to users that have submitted the redeem request and subtract the consumed  milestone points from users' rewards account. 

```js
with updates as(
  INSERT INTO actor_milestone_points_redeem_history_records(
    SELECT
      concat(milestone_points_redeem_request_records.next_redeem_block::text, ':', milestone_points_redeem_request_records.actor) as id,
      milestone_points_redeem_request_records.actor as actor,
      milestone_points_redeem_request_records.next_redeem_block as redeem_block,
      redeem_block_info_records.token_pool as token_pool,
      redeem_block_info_records.total_enrolled_milestone_points as total_enrolled_milestone_points,
      milestone_points_redeem_request_records.targeted_milestone_points as targeted_milestone_points,
      actor_rewards_info_records.milestone_points as actual_milestone_points,
      LEAST(milestone_points_redeem_request_records.targeted_milestone_points,  actor_rewards_info_records.milestone_points) as consumed_milestone_points,
      (redeem_block_info_records.token_pool *  LEAST(milestone_points_redeem_request_records.targeted_milestone_points,  actor_rewards_info_records.milestone_points) / GREATEST(redeem_block_info_records.total_enrolled_milestone_points, 1)) as redeemed_tokens,
      milestone_points_redeem_request_records.updated_at as submitted_at,
      redeem_block_info_records.executed_at as executed_at
    FROM milestone_points_redeem_request_records, actor_rewards_info_records, redeem_block_info_records
    WHERE milestone_points_redeem_request_records.actor = actor_rewards_info_records.actor and redeem_block_info_records.redeem_block = $1 and
          (milestone_points_redeem_request_records.next_redeem_block = $1 or milestone_points_redeem_request_records.targeted_milestone_points = 9223372036854775807)
  ) RETURNING actor as actor, consumed_milestone_points as consumed_milestone_points)
UPDATE  actor_rewards_info_records
SET
  milestone_points = actor_rewards_info_records.milestone_points - updates.consumed_milestone_points,
  consumed_milestone_points = actor_rewards_info_records.consumed_milestone_points + updates.consumed_milestone_points
FROM updates
WHERE actor_rewards_info_records.actor = updates.actor;
```

## reset_actor_fuel

Used to weekly reset actors' fuel to MaxFuelForFuelUpdateInterval (env variable)

 