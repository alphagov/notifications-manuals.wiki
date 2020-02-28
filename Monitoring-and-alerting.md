## Logs
Logs for the apps on PaaS are sent to both Logit (SaaS ELK service) and AWS CloudWatch. Logs for things running in AWS are only available in CloudWatch.

### Logit
Logs from PaaS apps get to Logit via a `syslog-drain` service in each PaaS space called `logit-ssl-syslog-drain`. This has been configured with the correct Logit URLs, API keys etc. To get a new app to drain logs to Logit, just add a new binding to `logit-ssl-syslog-drain` in the `services` block of the app manifest.

### CloudWatch Logs
For long term storage and as a result of historical unreliability of the syslog-drain, we also send all of our app logs to CloudWatch Logs. Each PaaS space sends logs to the AWS account of the same name. Logs are sent by running the AWS `cwlogs` agent alongside our applications. The agent is installed as a pip dependency and is run by a script called `run_app_paas.sh` which starts both the app and the logs agent.
> Note: `notify-ftp` does not use a wrapper script and instead uses the new `sidecars` property of CloudFoundry to run the `cwlogs` agent. This is a more modern and reliable way of running the agent and avoids custom wrapper scripts so other apps should probably be migrated to match. See `notifications-ftp` repo for more details/example.

## Metrics
We collect the following kinds of metrics:
* Service metrics (tooled inside the apps)
* Platform metrics (CPU, memory etc. from PaaS)
* Database metrics
* IaaS/SaaS metrics (SQS, ELB etc. from AWS)
### Service Metrics
Service metrics (mostly) use the `statsd` metrics system. The apps use some custom `@statsd` wrappers from `notifications-utils` that allow functions to be timed, counted etc. The apps are then configured with a `STATSD_HOST` and `STATSD_PORT` which the host + port of a UDP server to receive the metrics. On PaaS, this is another app called `notify-statsd-exporter`. All these metrics are then available in the shared/Observe [Prometheus](https://prom-1.monitoring.gds-reliability.engineering/) + [Grafana](https://grafana-paas.cloudapps.digital/?orgId=2) (these are supported by the `#re-autom8` team). 
> Note: `document-download-api` is natively tooled with Prometheus and so is bound/scraped directly.
#### Statsd exporter
The `notify-statsd-exporter` is an app maintained by the Prometheus community which acts as a statsd server and then maps these metrics into labelled Prometheus metrics which are then exposed on `/metrics`. The mappings and deployment tasks for the exporter we deploy into each space can be found [here](https://github.com/alphagov/notifications-aws/tree/master/paas). To provide UDP routing, the exporter runs on an `apps.internal` domain in the PaaS (using container-to-container networking). To allow the apps to access the exporter, there needs to be a CloudFoundry `network-policy` between the app and the exporter. These network policies and a script to manage them can also be found [here](https://github.com/alphagov/notifications-aws/tree/master/paas). The exporter is configured to be scraped by Prometheus by binding it to the `notify-prometheus` service.

### Platform + Database Metrics
Platform metrics (CPU, memory, responses etc.) are collected by deploying the [paas-prometheus-exporter](https://github.com/alphagov/paas-prometheus-exporter). Database metrics are collected by the [paas-postgres-exporter](https://github.com/alphagov/postgres-exporter-paas) (this is likely very old - PaaS are hoping to provide more metrics from backing services soon). These metrics are then available in the shared Prometheus + Grafana.

### IaaS/SaaS metrics
Most of the AWS services we use export some metrics to CloudWatch by default. These can be viewed either through the service homepage (e.g. SQS) directly or via the CloudWatch homepage.

## Alerting
We use the following alerting systems:
* CloudWatch Alarms
* Elastalert
* Functional tests
* Zendesk tickets (through admin app)