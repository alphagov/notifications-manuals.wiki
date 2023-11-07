# Load tests

We primarily use gatling to run our performance tests. We have a repo here: https://github.com/alphagov/notifications-performance-tests.

Normally, we run load tests on staging, from an EC2 instance (so that we know rates aren't limited by local laptop CPU/Memory/Network constraints) using live API keys. We sometimes send real messages, and sometimes we use provider stubs so that we don't have to pay or worry about deliverability stats.

## Making Staging look like Prod

Staging is much smaller than Production. Normally for load tests, we make Staging look as close to live as possible. If you're only doing a low volume test - say 100 requests per second - you don't need to do everything below, except switching to use stubs for email and SMS.

For high volume load tests - 800+ requests per second - you will need to do *all* of the following.

### PaaS isolation segment

When we've run load tests in the past against staging, we've ended up using lots of the platforms CPU and this has noisy neighboured our production environment and other tenants. Production has now been placed in it's own isolation segment for improved capacity reasons but there is still a chance we will noisy neighbour other tenants if we don't also put our staging environment in an isolation segment. Also, we want to put it in an isolation segment so that it mimics production.

To put staging in an isolation segment, you should request this from the PaaS team - type "paas support" in a new email to find the address to create a Zendesk ticket. It usually takes about a day to do and requires redeploying all the staging apps. It also costs us more money to run in an isolation segment, so after we are done, we should ask to have the isolation segment removed and return to using the normal PaaS host machines.

### Scale down Sentry tracing

We sometimes have Sentry request tracing enabled in Staging to inspect the performance of endpoints. This can often be set to trace 100% of all requests. If we leave this enabled when running a load test we will be at risk of using up a lot of our monthly allowances. Consider disabling Sentry error reporting/request tracing during the load test.

```
cf set-env notify-api SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-api SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-api

cf set-env notify-delivery-worker-sender SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-delivery-worker-sender SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-delivery-worker-sender

cf set-env notify-delivery-worker-retry-tasks SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-delivery-worker-retry-tasks SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-delivery-worker-retry-tasks

cf set-env notify-delivery-worker-receipts SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-delivery-worker-receipts SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-delivery-worker-receipts

cf set-env notify-api-sms-receipts SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-api-sms-receipts SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-api-sms-receipts

# If you are running any letter generation/sending load tests, also consider turning Sentry off for template-preview and antivirus
cf set-env notify-template-preview SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-template-preview SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-template-preview

cf set-env notify-template-preview-celery SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-template-preview-celery SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-template-preview-celery

cf set-env notify-antivirus-api SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-antivirus-api SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-antivirus-api

cf set-env notify-antivirus SENTRY_ERRORS_SAMPLE_RATE 0.0
cf set-env notify-antivirus SENTRY_TRACES_SAMPLE_RATE 0.0
cf restart notify-antivirus
```

### Autoscaling apps

We often have more instances on standby in Production ([example](https://github.com/alphagov/notifications-paas-autoscaler/blob/d3ad19456151157e3bbe4f7a2ccee340d3e3e640/Makefile#L114)), which helps avoid bursts of errors while the autoscaler catches up. In [notifications-paas-autoscaler/Makefile](https://github.com/alphagov/notifications-paas-autoscaler/blob/master/Makefile), copy the settings from the production recipe to the staging. Take care to ensure that `CF_SPACE` and `SQS_QUEUE_PREFIX` remain unchanged. Run `make staging cf-deploy` to apply the change temporarily.

### Database size

Upgrade the DB - Staging is on `medium-11`, which only supports 500 connections.

```sh
export NOTIFY_DB_GUID=$(cf service notify-db --guid)

# takes at least 10 minutes
cf create-service postgres medium-11 notify-db-backup -c "{\"restore_from_latest_snapshot_of\": \"$NOTIFY_DB_GUID\"}"

# takes at least 10 minutes
cf update-service notify-db -p xlarge-11-high-iops
```

### Provider stubs

We have two stubs:

* https://github.com/alphagov/notifications-sms-provider-stub
* https://github.com/alphagov/notifications-email-provider-stub

The repositories include information on how to swap them in on staging. Both stubs also simulate delivery receipts, so functional tests will continue to pass once you switch API to use them. You don't need to switch every API app / worker to use stubs - in particular, keep `notify-delivery-worker-internal` sending for real so people can login!

Suggested apps / workers to deploy with stubs turned on:

- `notify-delivery-worker-sender`
- `notify-delivery-worker-retry-tasks`

```
cf set-env notify-delivery-worker-sender FIRETEXT_URL http://notify-sms-provider-stub-staging.apps.internal:8080/firetext
cf set-env notify-delivery-worker-sender MMG_URL http://notify-sms-provider-stub-staging.apps.internal:8080/mmg
cf set-env notify-delivery-worker-sender SES_STUB_URL http://notify-email-provider-stub-staging.apps.internal:8080/ses
cf restart notify-delivery-worker-sender

cf set-env notify-delivery-worker-retry-tasks FIRETEXT_URL http://notify-sms-provider-stub-staging.apps.internal:8080/firetext
cf set-env notify-delivery-worker-retry-tasks MMG_URL http://notify-sms-provider-stub-staging.apps.internal:8080/mmg
cf set-env notify-delivery-worker-retry-tasks SES_STUB_URL http://notify-email-provider-stub-staging.apps.internal:8080/ses
cf restart notify-delivery-worker-retry-tasks
```

**WARNING:** in the past we've had problems with `-canary` workers being present and actually sending messages. You should check for any unexpected apps / workers by doing `cf service notify-db` and seeing what's bound to the DB.

For small load tests - as in 100 requests per second - you'll typically need to scale the email stub e.g.

```
cf scale notify-email-provider-stub -i 5
```

For larger load tests - as in 800 requests per second - you'll need to scale even higher e.g.

```
cf scale notify-sms-provider-stub -i 10
cf scale notify-email-provider-stub -i 10
```

#### Verify the stubs are working
Consider sending some manual notifications after these stubs are enabled and make sure that they are receiving calls from Notify (i.e. there isn't a misconfiguration that is causing notifications to be sent to the real providers). This can be done manually through the Notify web interface and tailing the provider logs (eg `cf logs notify-sms-provider-stub`)

### Logit stacks

Because we will be sending many logs to Logit during these tests, you may need to upgrade the size of our logit stack for Staging whilst doing the load testing. Logit has a grace period of a few days for stacks exceeding their capacity, so you'll need to think about how many days you're intending to do load tests to decide if it's worth the effort.

### Disable AWS WAF/Shield DDoS mitigation

We have protection configured on CloudFront, which sits in front of our API, to automatically detect and mitigiate DoS/DDoS attacks. These can result in CloudFront returning 403s if there are sudden spikes in requests volumes. If you are running high-volume load tests (800+ requests/second) then you may want to disable this mitigation temporarily.

In the `notifications-aws` repo, run `gds aws notify-staging-admin -- ./scripts/ddos_protection/ddos_protection.sh`, select the API CloudFront instance and choose 'Disable'.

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

Refer to the instructions for enabling the stubs, but use `cf unset-env` instead of `cf set-env`.

```
cf unset-env notify-delivery-worker-sender FIRETEXT_URL
cf unset-env notify-delivery-worker-sender MMG_URL
cf unset-env notify-delivery-worker-sender SES_STUB_URL
cf restart notify-delivery-worker-sender

cf unset-env notify-delivery-worker-retry-tasks FIRETEXT_URL
cf unset-env notify-delivery-worker-retry-tasks MMG_URL
cf unset-env notify-delivery-worker-retry-tasks SES_STUB_URL
cf restart notify-delivery-worker-retry-tasks

cf scale notify-email-provider-stub -i 0
cf scale notify-sms-provider-stub -i 0
```

### Database size

```sh
# get a list of all apps using the DB
IFS=$'\n' APPS=($(cf service notify-db | grep '^notify' | cut -d ' ' -f 1))

# detach all the apps from the DB (they will stop working)
for app in $APPS; do cf unbind-service $app notify-db; done

cf rename-service notify-db notify-db-extra-large-and-expensive-please-delete-me
cf rename-service notify-db-backup notify-db

# make each app pick up the new DB binding
for app in $APPS; do cf bind-service $app notify-db; done 
for app in $APPS; do cf restage $app; done 

# you may want to skip this until you've verified everything still works
cf delete-service notify-db-extra-large-and-expensive-please-delete-me
```

It's a good idea to redeploy API as well, just to check everything works.

### Autoscaling apps

Just redeploy the autoscaler in Concourse.

### Logit stack

Roll back the Logit stack size. It should be at the same size as preview, since they both receive around the same amount of traffic.

You might not be able to do this immediately if we've exceeded the log plan within the last month.

### Re-enable AWS WAF/Shield DDoS Mitigation

In the `notifications-aws` repo, run `gds aws notify-staging-admin -- ./scripts/ddos_protection/ddos_protection.sh`, select the API CloudFront instance and choose 'Enable' (Block).

# Historical load test information

[December 2021](https://docs.google.com/document/d/1ButOgs8M-SNwsaqhrnzt0xaq21uQHzOki3w7qk7z_Nk/edit)

# Future enhancement ideas:

Better reflect callback activity by shaping the traffic to ses simulator to reflect real world patterns eg: 10 OK emails, 1 hard bounce, 1 out of office, ..... (defined in ./user-files/data/simulated_emails.csv)
