Load tests runbook
===================

We primarily use gatling to run our performance tests. We have a repo here: https://github.com/alphagov/notifications-performance-tests.

Normally, we run load tests on staging, from an EC2 instance (so that we know rates aren't limited by local laptop CPU/Memory/Network constraints) using live API keys. We sometimes send real messages, and sometimes we use provider stubs so that we don't have to pay or worry about deliverability stats.

### Making staging look like prod

Staging is much smaller than Production. Normally for load tests, we make Staging look as close to live as possible. If you're only doing a low volume test - say 100 requests per second - you don't need to do everything below, except switching to use stubs for email and SMS.

For high volume load tests - 800+ requests per second - you will need to do *all* of the following.

#### PaaS isolation segment

When we've run load tests in the past against staging, we've ended up using lots of the platforms CPU and this has noisy neighboured our production environment and other tenants. Production has now been placed in it's own isolation segment for improved capacity reasons but there is still a chance we will noisy neighbour other tenants if we don't also put our staging environment in an isolation segment. Also, we want to put it in an isolation segment so that it mimics production.

To put staging in an isolation segment, you should request this from the PaaS team - type "paas support" in a new email to find the address to create a Zendesk ticket. It usually takes about a day to do and requires redeploying all the staging apps. It also costs us more money to run in an isolation segment, so after we are done, we should ask to have the isolation segment removed and return to using the normal PaaS host machines.

#### Apps

We often have more instances on standby in Production ([example](https://github.com/alphagov/notifications-paas-autoscaler/blob/d3ad19456151157e3bbe4f7a2ccee340d3e3e640/Makefile#L114)), which helps avoid bursts of errors while the autoscaler catches up. In [notifications-paas-autoscaler/Makefile](https://github.com/alphagov/notifications-paas-autoscaler/blob/master/Makefile), copy the settings from the production recipe to the staging one. Take care to ensure that `CF_SPACE` and `SQS_QUEUE_PREFIX` remain unchanged. Deploy this change through to staging.

#### Database

Decide whether to upgrade the DB. staging is on `medium-11`, which only supports 500 connections.

You can see plans here: `cf marketplace -e postgres`.

```sh
export NOTIFY_DB_GUID=$(cf service notify-db --guid)

# takes at least 10 minutes
cf create-service postgres medium-11 notify-db-backup -c "{\"restore_from_latest_snapshot_of\": \"$NOTIFY_DB_GUID\"}"

# takes at least 10 minutes
cf update-service notify-db -p xlarge-11-high-iops
```

#### Provider stubs

If you are sending many messages as part of your load testing, you should likely use the provider stubs. This will avoid the costs from our providers of doing this, which grow rapidly, especially for text messages. Similarly, if you need to send emails at a higher rate than staging supports (500 per second), you should use the provider stub too.

We have two stubs:
* https://github.com/alphagov/notifications-sms-provider-stub
* https://github.com/alphagov/notifications-email-provider-stub

The repositories include information on how to swap them in on staging. Both stubs also simulate delivery receipts, so functional tests will continue to pass once you switch API to use them. You don't need to switch every API app / worker to use stubs - in particular, keep `notify-delivery-worker-internal` sending real emails so people can login!

Suggested apps / workers to deploy with stubs turned on:

- `notify-api`
- `notify-delivery-worker-sender`
- `notify-delivery-worker-retry-tasks`

For small load tests - as in 100 requests per second - you'll typically need to scale the email stub e.g.

```
cf scale notify-email-provider-stub -i 5
```

For larger load tests - as in 800 requests per second - you'll need a much larger number of instances. This is less about the number of CPUs - you may notice each instance doesn't do much - and more about the number of network connections available.

```
cf scale notify-sms-provider-stub -i 15
cf scale notify-email-provider-stub -i 30
```

#### Logit stacks

Because we will be sending many logs to logit during these tests, you may need to upgrade the size of our logit stack for staging whilst doing the load testing.

### Getting access to the load testing box

* Log in to AWS staging `gds aws notify-staging -l`
* Find the "Load test" instance in the EC2 dashboard
* Copy the public IP address
* Run the following in a local shell
    ```sh
    notify-pass show credentials/staging/performance_tests_ssh_key > ~/.ssh/id_perf_tests
    chmod 600 ~/.ssh/id_perf_tests
    ssh -i ~/.ssh/id_perf_tests -l ubuntu $PUBLIC_IP_ADDRESS
    ```

### Running performance tests from the load test box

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

### Viewing results

After a performance test is finished, a timestamped folder is created containing an html based report. Download the folder by running the following command from a local bash shell (not inside the ssh)
```sh
scp -i ~/.ssh/id_perf_tests -r ubuntu@$PUBLIC_IP_ADDRESS:~/notifications-performance-tests/results/$RESULTS_FOLDER ~/Downloads/perf-test-results
```

If you have several to download you can use glob patterns if you put quotes round the `-r` argument. For example, to download everything for October the 29th, run `scp -i ~/.ssh/id_perf_tests -r 'ubuntu@$PUBLIC_IP_ADDRESS:/home/ubuntu/notifications-performance-tests/results/*20201029*' ~/Downloads`

## Rolling Back

#### provider stubs

```sh
# for SES_STUB_URL, FIRETEXT_URL, MMG_URL
# for notify-api, notify-delivery-worker-sender, notify-delivery-worker-retry-tasks, notify-delivery-worker-priority, notify-delivery-worker-internal
cf unset-env $APP_NAME $ENV_VAR
```

#### database

```sh
cf service notify-db

# for every bound app listed above:
cf unbind-service $APP_NAME notify-db

cf rename notify-db notify-db-extra-large-and-expensive-please-delete-me
cf rename notify-db-backup notify-db

# you can skip this command or run it later if you're not sure, or want to keep it for some reason like debugging.
cf delete-service notify-db-extra-large-and-expensive-please-delete-me

cf bind-service notify-api notify-db
cf bind-service notify-paas-postgres-exporter notify-db
cf bind-service notify-paas-autoscaler notify-db

# this is required so that the "check migrations" step doesn't fail.
cf restart notify-api
```

#### apps

Then kick off the staging deploy again https://cd.gds-reliability.engineering/teams/notify/pipelines/apps/jobs/deploy-api-staging. 
You might need to do this twice if there have been migrations since the backup was made. If there are migrations, it'll run that step, then run functional tests, which will fail because all the other apps are crashing. Then, run again, it'll detect there are no migrations to run, and should deploy all the apps. If you still get issues you may need to `cf restart` every DB app.

You will also need to revert any autoscaler changes, and merge that.

#### logit

Then roll back the logit log size. It should be at the same size as preview, since they both receive around the same amount of traffic.

You might not be able to do this immediately if we've exceeded the log plan within the last month.


# Future enhancement ideas:

Better reflect callback activity by shaping the traffic to ses simulator to reflect real world patterns eg: 10 OK emails, 1 hard bounce, 1 out of office, ..... (defined in ./user-files/data/simulated_emails.csv)