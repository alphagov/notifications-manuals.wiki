We have three logging systems:

- [Logit / Kibana](https://dashboard.logit.io/a/1c6b2316-16e2-4ca5-a3df-ff18631b0e74) - logs for ECS apps and cloudfront. Limited to 14 days.
- [AWS Cloudwatch](https://eu-west-1.console.aws.amazon.com/cloudwatch/home) - logs for ECS apps and things in AWS, such as EC2 instances.
- [AWS Athena](https://eu-west-1.console.aws.amazon.com/athena/home) - logs for CloudFront and AWS load balancers

![Logging diagram](https://github.com/alphagov/notifications-architecture/blob/main/doc/diagrams/images/logging.png)

## Logit / Kibana

This is our preferred way to search logs for ECS apps, since it's easier to search across all logs or a subset of them. You may need to switch to CloudWatch if you need logs over a longer period (more than 14 days), or if you want to do additional stats processing.

## ECS logs capuring

Logs are outputted from the apps (see [[Logging from apps]]) to STDOUT/STDERR (hopefully as json lines) and captured via ecs and stored inside cloudwatch.

### Shipping logs to logit

Logs from ECS apps get to Logit via a lambda deployed from notifications-aws. This lambda is deployed from the terraform [and can be found here](https://github.com/alphagov/notifications-aws/blob/main/terraform/modules/ecs-logs-to-logit/lambda/ship_to_logit.js).

### AWS Cloudfront logs to logit

Cloudfront logs are shipped to Logit via a Logstash input on the logit side. They pull from the s3 buckets where the logs are stored. Due to the S3 batching up of logs you will always have some delay in the logs appearing in Kibana (5-15 mins).

We provide aws credentials to logit in order to pull from the s3 bucket. See the [terraform](https://github.com/alphagov/notifications-aws/blob/f50be12fa6d56d371e5e69bee1235e488a63867a/terraform/notify-infra/logging.tf#L7).

Configuration for this on the logit side was set up by logit support.

We have some field manipulation that can be found inside the logit configuration. The configuration can be viewed by logging into logit and selecting "settings" on the environment you are interested in then select "Logstash Pipelines".

If there are any issues with this process you will need to contact logit support.

## AWS CloudWatch

While Kibana logs should be reliable, CloudWatch is still useful for long term storage (1 year vs. 14 days) and may be easier to do some advanced processing on data within log messages.

## AWS Athena

Athena is a query interface on top of structured log files stored in S3 buckets. S3 logs available are:

- `*-paas-cloudfront-proxy-logs` - request logs for the Admin, API or Document Download apps
- `<env>-document-download-logs` - S3 logs for Document Download (no table in Athena)
- `<env>-notify-alb-access-logs` - S3 logs for the Notify ALBs (admin, api, document-download-api, document-download-frontend, tech-docs)

### Logit Administration and Permissions
The Logit account is managed by the Platform Engineering time and within Logit there are 3 Teams which Notify use. 

Details of the roles used in each team are [here](https://logit.io/docs/account-administration/account-access-users-teams/roles-access/opensearch-roles/).

Those in the admin group are both a [member and a team leader](https://logit.io/docs/account-administration/account-access-users-teams/roles-access/viewing-managing-teams-user-permissions/#let-someone-else-manage-who-is-on-a-team) of the `GOV.UK Notify` and `GOV.UK Notify (non production)` teams. All other Notify engineers are a member of the `GOV.UK Notify` team only.



| Logit Team                     | Who                        | Role(s)                                                            | Notes                                                  |
|--------------------------------|----------------------------|--------------------------------------------------------------------|--------------------------------------------------------|
| Gov UK Notify Admins           | Ian, Ishwar, James, Wesley | Logs Administrator (stack_admin) Grafana User (for Log Management) |                                                        |
| GOV.UK Notify                  | All Notify members         | OpenSearch Dashboards/Kibana User  ( stack_user )                  |                                                        |
| GOV.UK Notify (non production) | Ian, Ishwar, James, Wesley      | No role assigned                                                   | This team is unused and will be deleted in the future. |


