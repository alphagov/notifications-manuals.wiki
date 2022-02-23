## Concourse

All our apps are deployed and our smoketests run through our own self-managed concourse instance. 

This can be found at https://concourse.notify.tools/ (requires VPN to access)


## Logging in to Concourse

Concourse authentication is handled via Github - depending on what teams you're a member of on github, you'll have different permissions on concourse. See [this terraform file](https://github.com/alphagov/notifications-concourse-deployment/blob/main/terraform/deployments/concourse/team-notify.tf#L1-L20) for which teams get which permissions. Note, this is for the "Notify" team, which controls our pipelines for deploying notify. There is also the "main" team which controls changes to the actual concourse infrastructure itself. The access for the main team is controlled in [this terraform file](https://github.com/alphagov/notifications-concourse-deployment/blob/master/terraform/deployments/concourse/site.tf#L58-L64).

## Making changes to Notify's concourse pipelines

### Adding new secrets

Some resources and pipelines within concourse need access to secrets. Concourse has its own secrets management using AWS SSM (under the notify-deploy account) - they can be referenced in resources by using the `((double-bracket syntax))`. For example, to reference the github private key needed for concourse to access our private repos we can refer to it as follows:

```yaml
  - name: credentials
    type: git
    source:
      private_key: |
        ((govuk-notify-ci-github-ssh-key))
      uri: git@github.com:alphagov/notifications-credentials.git
```

Secrets are pulled automatically from our credentials via a specific concourse pipeline. They're available to all pipelines within the notify team.

New credentials can be added by updating the dictionary at https://github.com/alphagov/notifications-aws/blob/master/concourse/concourse-secrets-pipeline.yml.j2

### Modifying the pipelines themselves

Please see the concourse pipelines and associated readme over at https://github.com/alphagov/notifications-aws/tree/master/concourse for information on how to make changes to pipelines

## Monitoring our concourse instance

You can view metrics around our concourse CPU usage, worker count, etc at https://grafana.monitoring.concourse.notify.tools/. Sign in via your github account.

## Making changes to our concourse instance

Our concourse instance is defined in two terraform repositories. They're split for legacy reasons.
Once changes are merged to either of these repos, concourse will automatically deploy the terraform and restart itself. You can view the progress on concourse via the ["deploy" pipeline](https://concourse.notify.tools/teams/main/pipelines/deploy). This will take 20 mins or so and may interrupt running jobs as the worker instances rotate, but is otherwise zero-downtime.

Concourse runs within the `notify-deploy` AWS environment, and the role can be assumed using the gds cli by senior developers.

### Updating the concourse version

Concourse will update itself to the latest version if you unpin the resource here: https://concourse.notify.tools/teams/main/pipelines/deploy/resources/concourse-release (Only notify admins can view and edit this pin)

### [notifications-concourse-deployment](https://github.com/alphagov/notifications-concourse-deployment)

This repo defines some of the variables that you might expect to change, such as the definition of the info pipeline, how many AWS instances concourse has (and of what instance type), which github teams have permission to view/edit the pipelines, the GDS IP addresses to allow access from and other similar variables.

This repo also contains instructions for how we created the concourse from scratch and thoughts from Reliability Engineering on how to manage it.

### [notifications-concourse](https://github.com/alphagov/notifications-concourse)

This repo contains terraform that defines how concourse is hosted and how it interacts with itself e.g. ec2 instances, security groups, route53 DNS records, IAM roles, etc.

## Troubleshooting

### If a concourse deploy gets stuck

When applying terraform changes, concourse sometimes gets into a race condition e.g.

```
no workers satisfying: resource type 'git', version: '2.3'
```

We think this is because all the existing workers have been killed as part of the deployment. It's worth waiting a few minutes to see if new workers become available - try manually starting a new run of the job.

Otherwise, rotating the EC2 workers may have failed. Get a senior developer to log in to the AWS console (`gds aws notify-deploy-admin -l`) and manually start an instance refresh on the autoscaling groups.

If this becomes an issue more commonly, GOV.UK Pay have implemented some changes to make the pipeline more robust that we might want to look in to:

* [pull/48](https://github.com/alphagov/pay-concourse/pull/48), [pull/49](https://github.com/alphagov/pay-concourse/pull/49)
* [pull/50](https://github.com/alphagov/pay-concourse/pull/50), [pull/51](https://github.com/alphagov/pay-concourse/pull/51), [pull/52](https://github.com/alphagov/pay-concourse/pull/52)
* [pull/53](https://github.com/alphagov/pay-concourse/pull/53)

### If a worker gets stuck

You can restart all the notify workers here:

> https://concourse.notify.tools/teams/notify/pipelines/info/jobs/start-worker-refresh/

That job requires a notify worker to function - if it doesn't work, a notify admin (leo, david, becca) can restart from the "main" pipeline:

> https://concourse.notify.tools/teams/main/pipelines/roll-instances/jobs/roll-notify-concourse-workers/

If _that_ doesn't work then a notify admin can log into AWS from the vpn (`gds aws notify-deploy-admin -l`) and manually initiate an instance refresh for the worker instances in the ec2 autoscaling groups.