## Alerting
We use the following alerting systems:

* Emails to notify-support@
  * Elastalert (configured as part of the Logit ELK stack and stored as code in [notifications-aws](https://github.com/alphagov/notifications-aws/tree/master/logit/elastalert)).
  * Cronitor (see instructions [here](#cronitor)).

* CloudWatch Alarms (configured in our terraform code)
  * The [alarms for sqs queue](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/sqs-queue-alerts/main.tf#L28)
  * The [alarms for 5xx monitoring](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/paas-cloudfront/cloudwatch.tf#L5)
  * The [alarms for rds monitoring](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/rds/cloudwatch.tf)
  * The [alarms for document-download-api-failed-downloads](https://github.com/alphagov/notifications-aws/blob/c3cedaf8064dc19e443ce3a8c90623808e4613d1/terraform/modules/document-download/alerts.tf#L17)

* Slack
  * Functional tests.
  * [PagerDuty alerts](https://github.com/alphagov/notifications-manuals/wiki/Pagerduty).

* Zendesk tickets
  * Automated tickets from checks in the API app.
  * Automated tickets generated from Cyber Security team's splunk (see [Production Access](https://github.com/alphagov/notifications-manuals/wiki/Production-access) for more information)

## Monitoring

We run a Grafana instance to visualise our metrics: https://grafana.notifications.service.gov.uk/. 

We have various dashboards for monitoring application system health, individual applications and other services (such as Redis & PostgreSQL).

Our [Prometheus and Grafana deployment](https://github.com/alphagov/notifications-aws/tree/main/terraform/notify-monitoring) runs on AWS ECS using AWS's managed prometheus in a dedicated monitoring account (notify-monitoring) which all other accounts forward metrics to.

We use a local prometheus in each ecs cluster for endpoint discovery. These prometheus's forward metrics to a central aws managed prometheus instance in the monitoring account. We do not query these prometheus servers directly.

## Metrics Data Sources

### Data Source: AWS CloudWatch

We also export some metrics to AWS Cloudwatch. These can be viewed directly in Cloudwatch, or via Grafana.

### Data Source: Prometheus

We host our own AWS Managed Prometheus instance running on the notify monitoring account. Unfortunately with the aws managed service you don't get the normal prometheus UI, so we only use Grafana to visualise the data.

## Stateful Services Monitoring

### Database level metrics provided by the aws cloudwatch

Database metrics are collected by aws and stored in cloudwatch. You can query these metrics from the aws console or from grafana.

### Redis metrics provided by AWS Elasticache

We use the Redis backing service provided by AWS Elasticache. Metrics for this service are provided by AWS Cloudwatch

## Application Monitoring

Application metrics are available from prometheus and cloudwatch.

## Metric collection

The diagram below shows how we collect metrics to our central AWS managed Prometheus instance:

![log collection](https://github.com/alphagov/notifications-manuals/assets/2338074/44b94930-2b93-44a2-8b5a-03f429d0079c)

<!---
https://play.d2lang.com/


environment: environment {
  style.multiple: true
  prometheus: {
    style.multiple: true
  }
  prometheus -> appa.web.otel sidecar: /metrics
  prometheus -> appb.worker.otel sidecar: /metrics

  appa: example web service {
    web: web task {
      style.multiple: true
      otel sidecar
      application
      otel sidecar -> application: /metrics
      otel sidecar -> aws ecs metadata: http scrape
      application -> otel sidecar: otlp(grpc & http)
    }
  }
  appb: example worker service {
    worker: worker task {
      style.multiple: true
      otel sidecar
      statsd-exporter
      application
      otel sidecar -> statsd-exporter: /metrics
      application -> statsd-exporter: udp
      otel sidecar -> aws ecs metadata: http scrape
      application -> otel sidecar: otlp(grpc & http)
    }
  }
}

monitoring: {
  grafana
  managed_prometheus: aws managed prometheus
  grafana -> managed_prometheus
}

monitoring.managed_prometheus <- environment.prometheus: remote_write
--->

Notes:

- A task (web or worker) is a single instance of an application and runs multiple containers (think kubernetes pod). For example; api-web could be running 30 tasks each having 3 containers.
- We run more than one prometheus in each environment. The AWS managed Prometheus deduplicates the metrics and stores them.
- We have a different worker and web setup because the workers don't have a listening http port. As such we use a statsd-exporter to collect and expose the metrics.
- As of the time of the writing I don't believe any of the apps are pushing otlp information to the otel sidecar. This is something we could look into in the future.

### ECS Prometheus Task Discovery

We use [the prometheus-sdconfig-reloader](https://github.com/aws-samples/prometheus-for-ecs/blob/a9aaa21232f32d8e21281e8aebdd873dff9852c7/cmd/main.go#L1) to dynamically add services and tasks to be scraped by prometheus.

The prometheus-sdconfig-reloader is deployed as a sidecar to the prometheus container in the ecs task definition. It uses the aws sdk to generate a prometheus scrape config file. This config file is then written to a shared volume that the prometheus container reads from.

Unfortunately the prometheus-sdconfig-reloader truncates the ecs-services.json file before writing to it. This can trigger a prometheus load of an empty file. As such we have another sidecar to mv the ecs-services.json file to a ecs-services-real.json file that prometheus reads.

### Adding new application to be scraped

The prometheus-sdconfig-reloader uses AWS Cloud Map to discover services to scrape. Services that want to be scraped will need to register themselves with AWS Cloud Map and add tags to the service. Tags are METRICS_PATH and METRICS_PORT. The METRICS_PATH is the path to the metrics endpoint and the METRICS_PORT is the port the metrics endpoint is running on.

If you are using [the ecs-service terraform module](https://github.com/alphagov/notifications-aws/blob/5c5f4812a3ed9ce18ac46e04fbfd10bb6bb46647/terraform/modules/ecs-service/main.tf#L41) with the otel sidecar you just need to have `prometheus.enabled` set.

### Application level metrics provided by adding `gds-metrics-python` to our flask apps

For some of our Flask applications we have added the [gds-metrics-python](https://github.com/alphagov/gds_metrics_python) library. This exposes flask level metrics for our python apps at a /metrics endpoint on the application. It is also easy to add our own custom application level metrics using this.

### AWS ECS Metadata

Metadata is exposed by aws about the ecs task. This is scraped by the otel sidecar. Information on the ecs metadata endpoints can be found [in the aws documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-metadata-endpoint-v4-fargate.html).

### Data Source: StatsD

Celery workers can't expose a `/metrics` endpoint to Prometheus, since they have no web frontend. Instead, we have a StatsD sidecar (`statsd-exporter`), which acts as an intermediary in AWS ECS.

Using StatsD as a way to get metrics into Prometheus isn't ideal, since StatsD does its own manipulation of the data. **We should only use StatsD in code run by Celery workers.**

### Data Source: OTEL

We currently use the open telemetery sidecar in ECS to allow us to get metrics on a container level instead of the AWS default of the task level. 

The otel sidecar scapes the metrics from either the application's /metric endpoint or the statsd-exporter's /metrics endpoint 

#### StatsD client

We have several ways we use StatsD in our worker code:

- Inside [our celary source code](https://github.com/alphagov/notifications-api/tree/d8f3463081788189c24746e9571d8f940f49ad08/app/celery). This means we get timing and counter data about all tasks.

- Ad-hoc uses of the `@statsd` decorator on lower-level functions. The decorator is provided by [notifications-utils](https://github.com/alphagov/notifications-utils/blob/b0b420f1de9f1f4de06c769e2976d57e53c495bc/notifications_utils/statsd_decorators.py).

In order to send stats to our StatsD server, Celery workers are [configured](https://github.com/alphagov/notifications-api/blob/f3fdd3b09b15f9ce6787073f892d3a38df5eee14/manifest.yml.j2#L132) with `STATSD_HOST` and `STATSD_PORT` environment variables. All data is sent over UDP, to avoid the connection to the server becoming a bottleneck in critical worker code.

## Monitoring Concourse

You can view metrics around our concourse CPU usage, worker count, etc at https://grafana.monitoring.concourse.notify.tools/. Sign in via your github account.

# Cronitor
[Cronitor](cronitor.io) is used to monitor celery beat scheduled tasks (such as update-ft-billing-for-today) have run successfully.  Cronitor monitoring of celery beat tasks is configured [in notifications-api](https://github.com/alphagov/notifications-api/blob/f85dad5acfa7e6da4bb64aaa82e918c114b6dd5f/app/cronitor.py).

All celery beat scheduled tasks should have cronitor monitors configured.  To add a new schedule task to cronitor, login to cronitor.io using the support email address and password in the notifications-credentials store.  From the jobs menu, create a new job.  Use a similar job as a reference / template.  Make a note of the job name and key.  Recommend disabling the alert until the first run of the scheduled tasks is detected.

Add the new cronitor job (celery beat task name and cronitor key) to the JSON configuration in the `credentials/production/ssm/cronitor_keys` entry in notifications-credentials repo.  Instructions on editing an existing value can be found [here](https://github.com/alphagov/notifications-credentials#decrypt-and-change-credentials).  Once reviewed and merged, you will need to get a cyber thumb and run the [upload-credentials.sh script](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment#run-upload-credentials-to-set-environment-specific-variables-needed-by-the-app-at-runtime) against production.  

Once the API instances are rolled (or deployment goes out) the new cronitor_keys settings will be picked up and you should see the activity in the cronitor.io task.  At this point you can enable cronitor alerting.
