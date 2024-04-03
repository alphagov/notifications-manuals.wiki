## Alerting
We use the following alerting systems:

* Emails to notify-support@
  * Elastalert (configured as part of the Logit ELK stack and stored as code in [notifications-aws](https://github.com/alphagov/notifications-aws/tree/master/logit/elastalert)).
  * Cronitor ([configured in our code](https://github.com/alphagov/notifications-api/blob/f85dad5acfa7e6da4bb64aaa82e918c114b6dd5f/app/cronitor.py)).

* CloudWatch Alarms (configured in our terraform code)
  * The [alarms for sqs queue](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/sqs-queue-alerts/main.tf#L28)
  * The [alarms for 5xx monitoring](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/paas-cloudfront/cloudwatch.tf#L5)
  * The [alarms for rds monitoring](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/rds/cloudwatch.tf)
  * The [alarms for document-download-api-failed-downloads](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/document-download/alerts.tf#L17)

* Slack
  * Functional tests.
  * PagerDuty alerts.

* Zendesk tickets
  * Automated tickets from checks in the API app.
  * Automated tickets generated from Cyber Security team's splunk (see [Production Access](https://github.com/alphagov/notifications-manuals/wiki/Production-access) for more information)

## Monitoring

We run a Grafana instance to visualise our metrics: https://grafana.notify.tools/. 

We have various dashboards for monitoring application system health, individual applications and other services (such as Redis & PostgreSQL).

Our main datasources are Prometheus and AWS CloudWatch. We also have StatsD, which feeds in to Prometheus.

Our [Prometheus and Grafana deployment](https://github.com/alphagov/notifications-aws/tree/main/terraform/notify-monitoring) runs on AWS ECS.

We use a local prometheus in each ecs cluster for endpoint discovery. These prometheus's forward metrics to a cetral aws managed prometheus instance in the monitoring account. 

### Data Source: AWS CloudWatch

We also export some metrics to AWS Cloudwatch. These can be viewed directly in Cloudwatch, or via Grafana.

### Data Source: Prometheus

We host our own AWS Managed Prometheus instance running on the notify monitoring account. Unfortunately with the aws managed service you don't get the normal prometheus UI, so we use Grafana to visualise the data.

#### Database level metrics provided by the aws cloudwatch

Database metrics are collected by aws and stored in cloudwatch. You can query these metrics from the aws console or from grafana.

#### Application level metrics provided by adding `gds-metrics-python` to our flask apps

For some of our Flask applications we have added the [gds-metrics-python](https://github.com/alphagov/gds_metrics_python) library. This exposes flask level metrics for our python apps at a /metrics endpoint on the application. It is also easy to add our own custom application level metrics using this. Applications that use the gds-metrics-python library will need to be configured as "internal apps" in the [notifications-cf-monitoring](https://github.com/alphagov/notifications-cf-monitoring/blob/master/deployment/input.tf) repo so their metrics are scraped by Prometheus.

#### Redis metrics provided by AWS Elasticache

We use the Redis backing service provided by AWS Elasticache. Metrics for this service are provided by AWS Cloudwatch

### Data Source: StatsD

Celery workers can't expose a `/metrics` endpoint to Prometheus, since they have no web frontend. Instead, we have a StatsD sidecar (`statsd-exporter`), which acts as an intermediary in AWS ECS.

Using StatsD as a way to get metrics into Prometheus isn't ideal, since StatsD does its own manipulation of the data. **We should only use StatsD in code run by Celery workers.**

### Data Source: OTEL

We currently use the open telemetery sidecar in ECS to allow us to get metrics on a container level instead of the AWS default of the task level.

#### StatsD client

We have several ways we use StatsD in our worker code:

- Inside [our celary source code](https://github.com/alphagov/notifications-api/tree/d8f3463081788189c24746e9571d8f940f49ad08/app/celery). This means we get timing and counter data about all tasks.

- Ad-hoc uses of the `@statsd` decorator on lower-level functions. The decorator is provided by [notifications-utils](https://github.com/alphagov/notifications-utils/blob/b0b420f1de9f1f4de06c769e2976d57e53c495bc/notifications_utils/statsd_decorators.py).

In order to send stats to our StatsD server, Celery workers are [configured](https://github.com/alphagov/notifications-api/blob/f3fdd3b09b15f9ce6787073f892d3a38df5eee14/manifest.yml.j2#L132) with `STATSD_HOST` and `STATSD_PORT` environment variables. All data is sent over UDP, to avoid the connection to the server becoming a bottleneck in critical worker code.

### Monitoring Concourse

You can view metrics around our concourse CPU usage, worker count, etc at https://grafana.monitoring.concourse.notify.tools/. Sign in via your github account.
