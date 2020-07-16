Logs for the apps on PaaS are sent to both Logit (SaaS ELK service) and AWS CloudWatch. Logs for things running in AWS are only available in CloudWatch.

### Logit
Logs from PaaS apps get to Logit via a `syslog-drain` service in each PaaS space called `logit-ssl-syslog-drain`. This has been configured with the correct Logit URLs, API keys etc. To get a new app to drain logs to Logit, just add a new binding to `logit-ssl-syslog-drain` in the `services` block of the app manifest.

### CloudWatch Logs
For long term storage and as a result of historical unreliability of the syslog-drain, we also send all of our app logs to CloudWatch Logs. Each PaaS space sends logs to the AWS account of the same name. Logs are sent by running the AWS `cwlogs` agent alongside our applications. The agent is installed as a pip dependency and is run by a script called `run_app_paas.sh` which starts both the app and the logs agent.
> Note: `notify-ftp` does not use a wrapper script and instead uses the new `sidecars` property of CloudFoundry to run the `cwlogs` agent. This is a more modern and reliable way of running the agent and avoids custom wrapper scripts so other apps should probably be migrated to match. See `notifications-ftp` repo for more details/example.
