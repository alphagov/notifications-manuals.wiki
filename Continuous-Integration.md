## Concourse

Our apps are all deployed and our smoketests are run through our own self-managed concourse instance. 

This can be found at https://concourse.notify.tools/




## Making changes to our concourse pipelines

Please see the concourse pipelines and associated readme over at https://github.com/alphagov/notifications-aws/tree/master/concourse for information on how to make changes to pipelines

## Monitoring our concourse instance

You can view metrics around our concourse CPU usage, worker count, etc at https://grafana.monitoring.concourse.notify.tools/. Sign in via your github account.


## Making changes to our concourse instance

Our concourse instance is defined in two terraform repositories. They're split for legacy reasons.
Once changes are merged to either of these repos, concourse will automatically deploy the terraform and restart itself. You can view the progress on concourse via the ["deploy" pipeline](https://concourse.notify.tools/teams/main/pipelines/deploy). This will take 20 mins or so and may interrupt running jobs as the worker instances scale, but is otherwise zero-downtime.
Concourse runs within the `notify-deploy` AWS environment.

### [notifications-concourse-deployment](https://github.com/alphagov/notifications-concourse-deployment)

This repo defines the variables that you might expect to change for a given team's concourse, such as the definition of the info pipeline for the notify team, how many AWS instances concourse has (and of what instance type), which github teams have permission to view/edit the pipelines, the GDS IP addresses to allow access from and other similar variables.

This repo also contains instructions for how we created the concourse from scratch and thoughts from Reliability Engineering on how to manage it.

### [notifications-concourse](https://github.com/alphagov/notifications-concourse)

This larger repo contains terraform that defines how concourse is hosted and how it interacts with itself e.g. ec2 instances, security groups, route53 DNS records, IAM roles, etc.

## Troubleshooting

### If a worker gets stuck

You can restart all the notify workers here:

> https://concourse.notify.tools/teams/notify/pipelines/info/jobs/start-worker-refresh/

That job requires a notify worker to function - if it doesn't work, a notify admin (leo, david, becca) can restart from the "main" pipeline:

> https://concourse.notify.tools/teams/main/pipelines/roll-instances/jobs/roll-notify-concourse-workers/