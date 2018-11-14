# Cron Jobs

There are three cron jobs running in lambdas: feed_update_post_rewards, feed_redeem_milestone_points and reset_actor_fuel

## feed_update_post_rewards

Used to hourly update rewards (reputations and milestone points) for posts in database and getstream.

```js
with updates as (
    SELECT
      post_hash,
      0.01 * count(*) * percentile_cont(0.5) within group (order by signed_reputation) as delta_reputation
    FROM
      post_votes_records
    GROUP BY
      post_hash)

UPDATE post_rewards_records
  SET withdrawable_mps = post_rewards_records.withdrawable_mps +  updates.delta_reputation - post_rewards_records.delta_milestone_points,
    delta_reputation =  updates.delta_reputation,
    delta_milestone_points =  updates.delta_reputation
FROM updates
WHERE  post_rewards_records.post_hash = updates.post_hash
RETURNING post_rewards_records.object, post_rewards_records.post_time, post_rewards_records.withdrawable_mps;
```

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

Since when we do tests, we should not wait for a redeem block to execute uses' requests to redeem milestone points. A parameter increasedRedeemBlockNum could be passed to the lambda to speed up the execution. For example, 
the current block is 12345. If we want to execute uses' requests to redeem milestone points in redeem block 12346, we just need to trigger the lambda with increasedRedeemBlockNum = 1

 
## reset_actor_fuel

Used to weekly reset actors' fuel to MaxFuelForFuelUpdateInterval (env variable)

 