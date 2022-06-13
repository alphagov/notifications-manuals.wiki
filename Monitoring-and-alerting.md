## Alerting
We use the following alerting systems:

* Emails to notify-support@
  * Elastalert (configured as part of the Logit ELK stack and stored as code in [notifications-aws](https://github.com/alphagov/notifications-aws/tree/master/logit/elastalert)).
  * Cronitor ([configured in our code](https://github.com/alphagov/notifications-api/blob/f85dad5acfa7e6da4bb64aaa82e918c114b6dd5f/app/cronitor.py)).

* CloudWatch Alarms (configured in our terraform code)
  * The [alarms for Celery workers](https://github.com/alphagov/notifications-aws/blob/master/terraform/modules/logging-alerts/main.tf) are pretty much identical to those in Elastalert. We currently have both because (at the time) we didn't trust all logs were making it to Logit, yet the Logit alerts have more context than CloudWatch.

* Slack
  * Functional tests.
  * PagerDuty alerts.

* Zendesk tickets
  * Automated tickets from checks in the API app.
  * Automated tickets generated from Cyber Security team's splunk (see [Production Access](https://github.com/alphagov/notifications-manuals/wiki/Production-access) for more information)
  * Prometheus alerts sent through AlertManager (configured via [Grafana Alerting](https://grafana-notify.cloudapps.digital/alerting/list)).

## Monitoring

We run a Grafana instance to visualise our metrics: https://grafana-notify.cloudapps.digital/. 

We have various dashboards for monitoring application system health, individual applications and other services (such as Redis & PostgreSQL).

Our main datasources are Prometheus and AWS CloudWatch. We also have StatsD, which feeds in to Prometheus.

Our [Prometheus and Grafana deployment](/alphagov/notifications-cf-monitoring) runs on GOV.UK PaaS.

Prometheus is configured to store metrics using InfluxDB, provided by GOV.UK PaaS. Metric data stored in InfluxDB has a 4-week retention period.

### Data Source: AWS CloudWatch

Non-PaaS services in AWS automatically export their metrics to AWS Cloudwatch. These can be viewed directly in Cloudwatch, or via Grafana.

### Data Source: Prometheus

We host our own Prometheus instance running on GOB.UKL PaaS. This can be accessed at: https://prometheus-notify.cloudapps.digital/. Most of the time you won't need to interact with this as instead you will use Grafana for visualising our metrics.

#### PaaS level metrics for our apps and services provided by the `paas-prometheus-exporter`

Platform metrics for apps and services are provided by deploying the [paas-prometheus-exporter](https://github.com/alphagov/paas-prometheus-exporter). We only deploy one of these, called the `paas-prometheus-exporter-notify` to the `monitoring` space, as it provides metrics from all PaaS spaces. This is configured and deployed via the [notifications-cf-monitoring](/alphagov/notifications-cf-monitoring/tree/master/paas_prometheus_exporter) repo.

The paas-prometheus-exporter gives us metrics such as CPU, memory, disk space, requests counts and request times for our applications. It also provides database metrics such as CPU, DB connections and IO for our databases.

#### Database level metrics provided by the `prometheus-postgres-exporter`

Database metrics are collected by running the [paas-postgres-exporter](https://github.com/alphagov/notifications-aws/tree/master/paas). This is a wrapper around https://github.com/wrouesnel/postgres_exporter. It exposes metrics for our databases sourced directly from PostgreSQL.

#### Application level metrics provided by adding `gds-metrics-python` to our flask apps

For some of our Flask applications we have added the [gds-metrics-python](https://github.com/alphagov/gds_metrics_python) library. This exposes flask level metrics for our python apps at a /metrics endpoint on the application. It is also easy to add our own custom application level metrics using this. Applications that use the gds-metrics-python library will need to be configured as "internal apps" in the [notifications-cf-monitoring](https://github.com/alphagov/notifications-cf-monitoring/blob/master/deployment/input.tf) repo so their metrics are scraped by Prometheus.

#### Redis metrics provided by GOV.UK PaaS

We use the Redis backing service provided by GOV.UK PaaS. Metrics for this service are provided by GOV.UK PaaS using a Prometheus-compatible endpoint. [Full documentation](/alphagov/paas-prometheus-endpoints/tree/main/src/redis).

The Prometheus data source is configured as an external service in the [notifications-cf-monitoring](/alphagov/notifications-cf-monitoring/blob/master/deployment/input.tf#L30) repo.

### Data Source: StatsD

Celery workers can't expose a `/metrics` endpoint to Prometheus, since they have no web frontend. Instead, we have a StatsD server (`notify-statsd-exporter`), which acts as an intermediary. 

Using StatsD as a way to get metrics into Prometheus isn't ideal, since StatsD does its own manipulation of the data. **We should only use StatsD in code run by Celery workers.**

#### StatsD client

We have several ways we use StatsD in our worker code:

- In [a common base class for Celery tasks](https://github.com/alphagov/notifications-api/blob/master/app/celery/celery.py). This means we get timing and counter data about all tasks.

- Ad-hoc uses of the `@statsd` decorator on lower-level functions. The decorator is provided by [notifications-utils](https://github.com/alphagov/notifications-utils/blob/b0b420f1de9f1f4de06c769e2976d57e53c495bc/notifications_utils/statsd_decorators.py).

In order to send stats to our StatsD server, Celery workers are [configured](https://github.com/alphagov/notifications-api/blob/f3fdd3b09b15f9ce6787073f892d3a38df5eee14/manifest.yml.j2#L132) with `STATSD_HOST` and `STATSD_PORT` environment variables. All data is sent over UDP, to avoid the connection to the server becoming a bottleneck in critical worker code.

#### StatsD exporter

The `notify-statsd-exporter` is an app maintained by the Prometheus community which acts as a statsd server and then maps these metrics into labelled Prometheus metrics which are then exposed on [`/metrics`](https://notify-statsd-exporter-preview.cloudapps.digital/metrics). The mappings and deployment tasks for the exporter we deploy into each space can be found [here](https://github.com/alphagov/notifications-aws/tree/master/paas). To provide UDP routing, the exporter runs on an `apps.internal` domain in the PaaS (using container-to-container networking). To allow the apps to access the exporter, there needs to be a CloudFoundry `network-policy` between the app and the exporter. These network policies and a script to manage them can also be found [here](https://github.com/alphagov/notifications-aws/tree/master/paas).

### Monitoring Concourse

You can view metrics around our concourse CPU usage, worker count, etc at https://grafana.monitoring.concourse.notify.tools/. Sign in via your github account.
