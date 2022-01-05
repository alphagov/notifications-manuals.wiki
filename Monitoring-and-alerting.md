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
  * Prometheus alerts sent through AlertManager (configured [in a Reliability Engineering repo](https://github.com/alphagov/prometheus-aws-configuration-beta/blob/master/terraform/modules/prom-ec2/alerts-config/alerts/notify-alerts.yml)).

## Monitoring

Reliability Engineering provide Grafana for us to use at https://grafana-paas.cloudapps.digital/. 

We have a couple of folders that contain dashboards for Notify. 

Our main datasources are Prometheus and AWS CloudWatch. We also have StatsD, which feeds in to Prometheus.

### Data Source: AWS CloudWatch

Non-PaaS services in AWS automatically export their metrics to AWS Cloudwatch. These can be viewed directly in Cloudwatch, or via Grafana.

### Data Source: Prometheus

Reliability Engineering provide Prometheus for us to use at https://prom-1.monitoring.gds-reliability.engineering/. Most of the time you won't need to interact with this as instead you will use Grafana for visualising our metrics.

#### PaaS level metrics for our apps and services provided by the `paas-prometheus-exporter`

Platform metrics for apps and services are provided by deploying the [paas-prometheus-exporter](https://github.com/alphagov/paas-prometheus-exporter). We only deploy one of these, called the `notify-metric-exporter`, as it provides metrics from all PaaS spaces. This has been done manually and this infrastructure is not yet managed in code.

The paas-prometheus-exporter gives us metrics such as CPU, memory, disk space, requests counts and request times for our applications. It also provides database metrics such as CPU, DB connections and IO for our databases. **For any exporter or application that we wish to have it's metrics scraped then you need to bind that app to the `notify-prometheus` service in PaaS**: `cf bind-service <app> notify-prometheus`.

#### Database level metrics provided by the `prometheus-postgres-exporter`

Database metrics are collected by running the [paas-postgres-exporter](https://github.com/alphagov/notifications-aws/tree/master/paas). This is a wrapper around https://github.com/wrouesnel/postgres_exporter. It exposes metrics for our databases. There is now a lot of duplication between the metrics provided by this and the database metrics provided by the paas-prometheus-exporter so we may be able to retire this in the future.

#### Application level metrics provided by adding `gds-metrics-python` to our flask apps

For some of our Flask applications we have added the [gds-metrics-python](https://github.com/alphagov/gds_metrics_python) library. This exposes flask level metrics for our python apps at a /metrics endpoint on the application. It is also easy to add our own custom application level metrics using this. Applications that use the gds-metrics-python library will need to be bound to the `gds-prometheus` service so their metrics are scraped by Prometheus.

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
