We run Redis using Amazon Elasticache. Redis is used predominantly as a caching layer.

## Configuration

Our Redis instance is configured in [our Terraform code](https://github.com/alphagov/notifications-aws/blob/main/terraform/notify-production/new-migration-resources.tf).

## Connecting to Redis

We don't offer a direct connection to Redis at the moment. Instead you need to SSH into the admin app and query it using it the redis python package.

```
cf ssh notify-admin
/tmp/lifecycle/shell
flask shell

from app.extensions import redis_client
```

You can then use any redis-cli commands listed in this link https://redis-py.readthedocs.io/en/latest/commands.html. For example:

```
redis_client.redis_store.keys("*")
redis_client.redis_store.get("your-key-name")
redis_client.redis_store.delete("your-key-name)
```

## Logging

Logs are found in AWS Cloudwatch, in the `/aws/elasticache/notify-redis/engine-log` and `/aws/elasticache/notify-redis/slow-log` log groups.


## Monitoring and alerting
...

## Redis users
...

## Backups
...

