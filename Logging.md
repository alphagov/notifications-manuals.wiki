We have three logging systems:

- [Logit / Kibana](https://dashboard.logit.io/a/1c6b2316-16e2-4ca5-a3df-ff18631b0e74) - logs for ECS apps and cloudfront. Limited to 14 days.
- [AWS Cloudwatch](https://eu-west-1.console.aws.amazon.com/cloudwatch/home) - logs for ECS apps and things in AWS, such as EC2 instances.
- [AWS Athena](https://eu-west-1.console.aws.amazon.com/athena/home) - logs for CloudFront and AWS load balancers

## Logit / Kibana

This is our preferred way to search logs for ECS apps, since it's easier to search across all logs or a subset of them. You may need to switch to CloudWatch if you need logs over a longer period (more than 14 days), or if you want to do additional stats processing.

### Shipping logs

Logs from ECS apps get to Logit via a lambda deployed from notifications-aws.

Cloudwatch logs are shipped to Logit via a Logstash input on the logit side. They pull from the s3 buckets where the logs are stored. This means you will always have some delay in the logs appearing in Kibana.

## AWS CloudWatch

While Kibana logs should be reliable, CloudWatch is still useful for long term storage (1 year vs. 14 days) and may be easier to do some advanced processing on data within log messages.

## AWS Athena

Athena is a query interface on top of structured log files stored in S3 buckets:

- `*-paas-cloudfront-proxy-logs` - request logs for the Admin, API or Document Download apps
- `*-paas-forwarder-logs-bucket` - legacy request logs (now going to `-cloudfront-` buckets)
- `notifications.service.gov.uk-elb-access-logs` - legacy request logs (pre-Cloudfront)
- `production-document-download-logs` - S3 logs for Document Download (no table in Athena)
