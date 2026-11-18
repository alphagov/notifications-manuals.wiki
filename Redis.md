We run Redis using Amazon Elasticache.

Redis is used predominantly as a caching layer. Our apps are able to query redis first for an item in the database, and only if it isn't there do they need to retrieve it from the database. If our apps do retrieve the item from the database, they will also add it to redis for future calls.

Not everything in our database is stored in Redis.

We also use Redis for rate limting.

You can purge data in Redis by connecting to redis and running the `FLUSHALL [ASYNC | SYNC]` command. 

## Configuration

Our Redis instance is configured in [our Terraform code](https://github.com/alphagov/notifications-aws/blob/main/terraform/notify-infra/main.tf).

## Connecting to Redis

See [Connecting-to-REDIS](Connecting-to-REDIS)

## Logging

Logs are found in AWS Cloudwatch, in the `/aws/elasticache/notify-redis/engine-log` and `/aws/elasticache/notify-redis/slow-log` log groups.

## Monitoring and alerting
Monitoring and alerting is done via cloudwatch

## Redis users
We do not have any redis. We have a single access password.

## Backups

No backups are available. Redis is purely used for caching.

## Upgrading
Once you are happy with the upgrade path on a dev env, you should also test the upgrade again by setting the `apply_immediately` flag to be false in the dev. This will emulate how the `terraform apply` operation will work against `staging` and `prod`. Some changes which aren't applied immediately will cause issues in the pipeline. 

The `apply_immediately` flag tells Elasticache whether to apply changes now, or in the next maintenance window.


### Parameter groups
If the `aws_elasticache_parameter_group` associated with the replication group is changed and needs to be deleted and re created this will cause a deadlock if the changes are not applied immediately.

The new parameter group will be created and *associated* with the replication group and the original parameter group will try to be deleted. The old parameter group cannot be deleted because it is still being used by the replication group. The new parameter group will not be used until the next maintenance window. This will cause Terraform to error:

```hcl
One or more cache clusters are still members of this parameter group redis-parameter-group, so the group cannot be deleted.
```

And a revert will also fail, as it will try to recreate the old parameter group, but it hasn't actually been deleted because of the above.

```hcl
Parameter group redis-parameter-group already exists
```

You cannot delete the old parameter group manually either as it is associated with the cluster.

To prevent this, create a new parameter group and set the replication group to use it. You will need to raise a separate PR to remove the original parameter group after the change has happened. This must be checked in the console, not just what is stated in the Terraform. 

We managed to overcome this before by manually forcing the change from Redis to Valkey in Elasticache. This is not a lever we can pull again, so we are unsure how we would get out of this jam again in the future.