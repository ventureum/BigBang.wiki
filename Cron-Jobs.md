# Cron Jobs

There are three cron jobs running in lambdas: feed_update_post_rewards, feed_redeem_milestone_points and reset_actor_fuel

## feed_update_post_rewards

Used to hourly update rewards (reputations and milestone points) for posts. 

## feed_redeem_milestone_points

Used to update total enrolled milestone points for next redeem block every 5 minutes. If next redeem block becomes the current redeem block, it will update update total enrolled milestone point first, calculate the tokens allocated to users that have submitted the redeem request and subtract the consumed  milestone points from users' rewards account. 

## reset_actor_fuel

Used to weekly reset actors' fuel to MaxFuelForFuelUpdateInterval (env variable)

 