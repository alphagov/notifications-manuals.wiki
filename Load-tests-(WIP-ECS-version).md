We primarily use gatling to run our performance tests. We have a repo here: https://github.com/alphagov/notifications-performance-tests.

Normally, we run load tests on staging, from an EC2 instance (so that we know rates aren't limited by local laptop CPU/Memory/Network constraints) using live API keys. We sometimes send real messages, and sometimes we use provider stubs so that we don't have to pay or worry about deliverability stats.

## Making Staging read for load tests

Normally for load tests, we make Staging look as close to live as possible. If you're only doing a low volume test - say 100 requests per second - you don't need to do everything below, except switching to use stubs for email and SMS.

For high volume load tests - 800+ requests per second - you will need to do *all* of the following.

### Scale down Sentry tracing

We sometimes have Sentry request tracing enabled in Staging to inspect the performance of endpoints. This can often be set to trace 100% of all requests. If we leave this enabled when running a load test we will be at risk of using up a lot of our monthly allowances. Consider disabling Sentry error reporting/request tracing during the load test.

Update the following feature flag in the terraform tfvars file:

[sentry_traces_disabled = true](https://github.com/alphagov/notifications-aws/blob/d6ae58a5d62ae0709b1b44498e91d2af86d9039f/terraform/notify-apps/tfvars/staging.tfvars#L251)

and deploy the terraform.

Please note as of today you also are required to deploy all the applications again once this terraform has been deployed. Kick off the staging concourse jobs again:

https://concourse.notify.tools/teams/notify/pipelines/admin/jobs/deploy-admin-staging
https://concourse.notify.tools/teams/notify/pipelines/api/jobs/deploy-api-staging
https://concourse.notify.tools/teams/notify/pipelines/document-download-api/jobs/deploy-document-download-api-staging
https://concourse.notify.tools/teams/notify/pipelines/document-download-frontend/jobs/deploy-document-download-frontend-staging

https://concourse.notify.tools/teams/notify/pipelines/template-preview/jobs/deploy-template-preview-staging


### Autoscaling apps

TBD - We need to see if autoscaling settings in staging can be set in such a way that test ramps will be enough to autoscale it to a large number.

### Provider stubs

We have two stubs:

* https://github.com/alphagov/notifications-sms-provider-stub
* https://github.com/alphagov/notifications-email-provider-stub

Both stubs also simulate delivery receipts, so functional tests will continue to pass once you switch API to use them. You don't need to switch every API app / worker to use stubs - in particular, keep `notify-delivery-worker-internal` sending for real so people can login!

Suggested apps / workers to deploy with stubs turned on:

- `notify-delivery-worker-sender`
- `notify-delivery-worker-retry-tasks`

Update the following feature flag in the terraform tfvars file:

[stubs_enabled          = true](https://github.com/alphagov/notifications-aws/blob/d6ae58a5d62ae0709b1b44498e91d2af86d9039f/terraform/notify-apps/tfvars/staging.tfvars#L250C26-L250C31)


and deploy the terraform.

Please note as of today you also are required to deploy all the applications again once this terraform has been deployed. Kick off the staging concourse jobs again:

https://concourse.notify.tools/teams/notify/pipelines/api/jobs/deploy-api-staging

You will also need to deploy the latest stubs by running (You do not need to run these as part of the backout):

https://concourse.notify.tools/teams/notify/pipelines/email-provider-stub/jobs/deploy-email-provider-stub-staging
https://concourse.notify.tools/teams/notify/pipelines/sms-provider-stub/jobs/deploy-sms-provider-stub-staging

#### Verify the stubs are working

Consider sending some manual notifications after these stubs are enabled and make sure that they are receiving calls from Notify (i.e. there isn't a misconfiguration that is causing notifications to be sent to the real providers). This can be done manually through the Notify web interface and tailing the provider logs through the aws console.

### Disable AWS WAF/Shield DDoS mitigation

We have protection configured on CloudFront, which sits in front of our API, to automatically detect and mitigiate DoS/DDoS attacks. These can result in CloudFront returning 403s if there are sudden spikes in requests volumes. If you are running high-volume load tests (800+ requests/second) then you may want to disable this mitigation temporarily.

In the `notifications-aws` repo, run `gds aws notify-staging-admin -- ./scripts/ddos-protection/ddos-protection.sh`, select the API CloudFront instance and choose 'Disable'.

## Actually running a load test

### Get access to the load test box

* Log in to AWS staging `gds aws notify-staging -l`
* Find the "Load test" instance in the EC2 dashboard
* Copy the public DNS name: `export LOAD_TEST_BOX="<DNS>"`
* Alternatively run:
    ```sh
    LOAD_TEST_BOX=$(gds aws notify-staging -- aws ec2 describe-instances --filters Name=tag:Name,Values="Load Test" | jq '.Reservations[].Instances[].PublicDnsName' -r)
    ```
* Run the following in a local shell
    ```sh
    notify-pass show credentials/staging/performance_tests_ssh_key > ~/.ssh/id_perf_tests
    chmod 600 ~/.ssh/id_perf_tests
    ssh -i ~/.ssh/id_perf_tests -l ubuntu $LOAD_TEST_BOX
    ```

### Configure and run a simulation

The simulation needs a `simulation.conf` file in order to run. You can copy and edit [the default config](https://github.com/alphagov/notifications-performance-tests/blob/master/simulation_example.conf) or copy an existing profile on the machine (if there is one) e.g. `cp simulation_uk_gov.conf simulation.conf`. If you're making a new profile you'll need to populate all the missing values manually. 

If you want to run the test against ecs only. Add `use-ecs-apps = true` under `notify->basic` in the simulation config file. 

If you're running a long load test then you may lose connection to the box. To ensure the load tests keep running, use `screen` e.g.

```
screen
... # normal load test stuff
Ctrl+A Ctrl+D # background process

screen -x # come back later on
exit # quit the screen
```

You can also schedule load tests using Cron: run `crontab -e` from the load test box to see what's going on. Note: the `%4` at the end of each line is to let crontab select the 4th option in the interactive prompt.

### Viewing results about requests

After a performance test is finished, a timestamped folder is created containing an html based report. Download the folder by running the following command from a local bash shell (not inside the ssh).

```sh
scp -i ~/.ssh/id_perf_tests -r ubuntu@$LOAD_TEST_BOX:~/notifications-performance-tests/results/$RESULTS_FOLDER ~/Downloads/perf-test-results
```

### Measuring Celery performance

Gatling only measures the duration of requests it makes to API. You can use the DB to understand the impact of a change on e.g. the time it takes to create, send and mark a notification as delivered.

```sql
select
  count(*),
  round(sum(case when time <= 1 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_1,
  round(sum(case when time <= 3 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_3,
  round(sum(case when time <= 5 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_5,
  round(sum(case when time <= 10 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_10,
  round(sum(case when time <= 30 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_30,
  round(sum(case when time <= 60 then 1 else 0 end)::decimal / count(*), 2) * 100 as under_60
from (
  select extract (epoch from (updated_at - created_at)) as time
  from notifications
  where service_id='1a9d1d3d-f13f-434c-a135-cc30daebf5dd'
  and created_at >= '2021-10-27 14:00' and created_at <= '2021-10-27 15:00'
  and notification_status='delivered'
) as subquery;
```

## Rolling Back

**🚨 Ensure all traffic has finished processing (including making sure any sender queues being empty) before rolling back! 🚨**

### Provider stubs

WARNING! Check the sqs queues are empty and everything is processed before reverting the stubs. Even though the gatling tests have finished,  messages could be backed up on the queue and will go out to the live services if you back out too soon.

Refer to the instructions for `Provider stubs`. Change `stubs_enabled          = true` to `stubs_enabled          = false`

### Sentry 

Refer to the instructions for 'Scale down Sentry tracing'. Change `sentry_traces_disabled = true` to `sentry_traces_disabled = false`

### Re-enable AWS WAF/Shield DDoS Mitigation

In the `notifications-aws` repo, run `gds aws notify-staging-admin -- ./scripts/ddos-protection/ddos-protection.sh`, select the API CloudFront instance and choose 'Enable' (Block).

