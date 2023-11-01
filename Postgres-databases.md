We run a Postgres 15 database using Amazon RDS.

## Configuration

The RDS instance itself is configured in [our Terraform code](https://github.com/alphagov/notifications-aws/blob/main/terraform/notify-production/new-migration-resources.tf).

For Postgres users and extensions, these are configured using our [DB setup script](https://github.com/alphagov/notifications-aws/tree/main/scripts/db-setup). This script is idempotent and is run by Concourse every time we deploy our Terraform code.

## Connecting to a database

To install the db-connect script, clone the [notifications-aws](https://github.com/alphagov/notifications-aws) repo and [follow the install instructions](https://github.com/alphagov/notifications-aws/blob/main/scripts/db-connect/README.md).

You can then connect to the database with an appropriate role:


### Read only access

Developers should use this role by default. You'll only be able to read data, not write it. The postgres `readonly` user is automatically assumed by using the `readonly` AWS role.

```
gds aws notify-preview -- db-connect.sh notifydb -- psql
```

### Write access

Developers should only use this role if you need to write data. When doing so, you should get any queries you run reviewed by another developer. The postgres `write` user is automatically assumed by using the `-admin` AWS role.

```
gds aws notify-preview-admin -- db-connect.sh notifydb -- psql
```

### Admin access

Developers should only use this role in emergencies, when no other role has sufficient permissions. An example would be for running a `vacuum` statement.

```
gds aws notify-preview-admin -- db-connect.sh --role admin notifydb -- psql
```

## Postgres users

We have 5 different Postgres users.

- `readonly` - Can only read data, can't write it. This user should only be used by developers running manual queries
- `write` - Can read and write. This user should only be used by developers running manual queries.
- `app-username-here` - This is used by all our apps (including our db-migration app which runs our schema changes) and can read and write data. We may decided to split up our apps postgres users in the future to give them more granular permissions. Developers shouldn't need to use this user.
- `notify_schema_owner` - You don't log in as this user, but when you log in as the `write` or `app-username-here` user you will automatically assume this role. This means that any schema changes done by the `write` or `app-username-here` user will all be owned by a single owner - `notify_schema_owner`. This avoids any problems with schema changes being owned by different Postgres users.
- `notifydb` - AWS creates this user when it creates the database. This is the 'root' or 'admin' user. Developers can log in as this user if they need to, but should use the `write` user instead if possible.

Apart from the `notifydb` role, we create the rest ourselves using our [DB setup script](https://github.com/alphagov/notifications-aws/tree/main/scripts/db-setup).

## Logging

Logs are found in AWS Cloudwatch, in the `/aws/rds/instance/notifydb/postgresql` log group. 

You can query them by going to the log group and clicking 'Search all log streams'. This is because there are 4 log streams because RDS writes logs in parallel.

The `general` postgres logs are logged.

All queries run by the `readonly`, `write` and "admin" (the `notifydb` postgres) user are logged.

TODO: Document slow query logging

## Monitoring

### RDS graphs

These are available in the [AWS RDS dashboard](https://grafana.notify.tools/d/b54581ff-13e9-42d5-ac48-00eb1128ba07/aws-rds?var-environment=888450439860) in Grafana. You can also see the full set of RDS metrics in the AWS console.

### RDS Performance Insights

We have enabled Performance Insights, which is a performance tuning and monitoring feature that helps you quickly assess the load on a database. It can show you why the bottlenecks on our database and the queries that may be causing them.

## Alerting

We have warning and critical level alerting for CPU, memory and database connections. Warning level alerts will be sent via email. Critical alerts will set off Pagerduty.

## Backups
...

