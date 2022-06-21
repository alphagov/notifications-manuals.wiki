We have three logging systems:

- [Logit / Kibana](https://dashboard.logit.io/a/1c6b2316-16e2-4ca5-a3df-ff18631b0e74) - logs for PaaS apps.
- [AWS Cloudwatch](https://eu-west-1.console.aws.amazon.com/cloudwatch/home) - logs for PaaS apps and things in AWS, such as EC2 instances.
- [AWS Athena](https://eu-west-1.console.aws.amazon.com/athena/home) - logs for CloudFront and AWS load balancers

## Logit / Kibana

This is our preferred way to search logs for PaaS apps, since it's easier to search across all logs or a subset of them. You may need to switch to CloudWatch if you need logs over a longer period (more than 14 days), or if you want to do additional stats processing.

### Shipping logs

Logs from PaaS apps get to Logit via a `syslog-drain` service in each PaaS space called `logit-ssl-syslog-drain`. This has been configured with the correct Logit URLs, API keys etc. To get a new app to drain logs to Logit, just add a new binding to `logit-ssl-syslog-drain` in the `services` block of the app manifest.

## AWS CloudWatch

We originally started using CloudWatch due to an issue with the syslog-drain mechanism we use for Kibana. While Kibana logs should be reliable, CloudWatch is still useful for long term storage (1 year vs. 14 days) and may be easier to do some advanced processing on data within log messages.

Each PaaS space sends logs to the AWS account of the same name.

### Shipping logs

Logs are sent by running the AWS `cwlogs` agent alongside our applications. The agent is installed as a pip dependency and is run by a script called `run_app_paas.sh` which starts both the app and the logs agent.

> Note: `notify-ftp` does not use a wrapper script and instead uses the new `sidecars` property of CloudFoundry to run the `cwlogs` agent ([example](https://github.com/alphagov/notifications-ftp/blob/master/manifest.yml.j2)). This is a more modern and reliable way of running the agent and avoids custom wrapper scripts so other apps should probably be migrated to match.

## AWS Athena

Athena is a query interface on top of structured log files stored in S3 buckets:

- `*-paas-cloudfront-proxy-logs` - request logs for the Admin, API or Document Download apps
- `*-paas-forwarder-logs-bucket` - legacy request logs (now going to `-cloudfront-` buckets)
- `notifications.service.gov.uk-elb-access-logs` - legacy request logs (pre-Cloudfront)
- `production-document-download-logs` - S3 logs for Document Download (no table in Athena)

Note that, at the time of writing, API traffic is not yet going through CloudFront, so request logs are still going to the legacy bucket.
