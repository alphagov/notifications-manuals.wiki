Load tests runbook
===================

We primarily use gatling to run our performance tests. We have a repo here: https://github.com/alphagov/notifications-performance-tests.

Normally, we run load tests on staging, from an EC2 instance (so that we know rates aren't limited by local laptop CPU/Memory/Network constraints) using live API keys. We sometimes send real messages, and sometimes we use provider stubs so that we don't have to pay or worry about deliverability stats.

### Making staging look like prod

Staging is much smaller than prod. Normally for load tests, we make staging look as close to live as possible.

#### Apps

In [notifications-paas-autoscaler/Makefile](https://github.com/alphagov/notifications-paas-autoscaler/blob/master/Makefile), copy the settings from the production command to the staging one. Take care to ensure that `CF_SPACE` and `SQS_QUEUE_PREFIX` remain unchanged. Deploy this change through to staging.

#### Database

decide whether to upgrade the DB. staging is on medium-11, which only supports 500 connections (you can see plans here: cf marketplace -e postgres)

```
export NOTIFY_DB_GUID=$(cf service notify-db --guid)
cf create-service postgres medium-11 notify-db-backup -c '{"restore_from_latest_snapshot_of": "$NOTIFY_DB_GUID"}'
cf update-service notify-db -p large-11
```

#### Provider stubs

If you are sending many messages as part of your load testing, you should likely use the provider stubs. This will avoid the costs from our providers of doing this, which grow rapidly, especially for text messages. Similarly, if you need to send emails at a higher rate than staging supports (500 per second), you should use the provider stub too.

We have two stubs:
* https://github.com/alphagov/notifications-sms-provider-stub
* https://github.com/alphagov/notifications-email-provider-stub

The repositories include information on how to swap them in on staging.

#### Logit stacks

Because we will be sending many logs to logit during these tests, you may need to upgrade the size of our logit stack for staging whilst doing the load testing. Afterwards it can be downgraded.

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

we've sometimes done these in the past via crontab - you can use `crontab -e` from the load test box to see what's going on.
This is best if you want to quit the shell and go about your day, or schedule, say, a long test over the weekend. The `%4` at the end of each line is to let crontab select the 4th option in the interactive prompt.

If you want to run manually, you can copy one of those commands and run them from within the `~/notifications-performance-tests` folder on the load tests box. There may be a variety of pre-made simulation config files on the box based on simulating key Notify users traffic loads. If none of them suit, you can create your own. You can define which one is run by setting the `SIMULATION_CONF` environment variable, for example:

`SIMULATION_CONF=simulation_govuk.conf make run`

### Viewing results

After a performance test is finished, a timestamped folder is created containing an html based report. Download the folder by running the following command from a local bash shell (not inside the ssh)
```sh
scp -i ~/.ssh/id_perf_tests -r ubuntu@$PUBLIC_IP_ADDRESS:~/notifications-performance-tests/results/$RESULTS_FOLDER ~/Downloads/perf-test-results
```

If you have several to download you can use glob patterns if you put quotes round the `-r` argument. For example, to download everything for October the 29th, run `scp -i ~/.ssh/id_perf_tests -r 'ubuntu@$PUBLIC_IP_ADDRESS:/home/ubuntu/notifications-performance-tests/results/*20201029*' ~/Downloads`


# Future enhancement ideas:

Better reflect callback activity by shaping the traffic to ses simulator to reflect real world patterns eg: 10 OK emails, 1 hard bounce, 1 out of office, ..... (defined in ./user-files/data/simulated_emails.csv)