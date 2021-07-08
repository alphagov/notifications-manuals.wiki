* [Emergency alerts runbook](#Emergency-alerts-runbook)
* [Replay notification callbacks](#Replay-notification-callbacks)
* [Rerun a task in production](#Rerun-a-task-in-production)
* [Deal with services with high failure rates or sending sms to tv numbers](#Deal-with-services-with-high-failure-rates-or-sending-sms-to-tv-numbers)
* [Deal with letter pending virus scan for 90 minutes](#Deal-with-letter-pending-virus-scan-for-90-minutes)
* [Deal with letter manually printed by postal provider](#Deal-with-letter-manually-printed-by-postal-provider) 
* [How to run tests on Concourse for a third-party PR](#How-to-run-tests-on-Concourse-for-a-third-party-PR)
* [Deal with letters still in sending](#deal-with-letters-still-in-sending)
* [Deal with Letters still in created](#deal-with-Letters-still-in-created)
* [Updating letters or other notifications to technical-failure or permanent-failure](#updating-letters-or-other-notifications-to-either-technical-failure-or-permanent-failure)
* [Log into the DB as a particular postgres user](#Log-into-the-DB-as-a-particular-postgres-user)
* [Add new inbound SMS numbers](#Add-new-inbound-SMS-numbers)
* [Update provider priority](#Update-provider-priority)
* [FTP upload failed resend notifications in technical failure](#FTP-upload-failed-resend-notifications-in-technical-failure)
* [SSH into one of our EC2 instances](#SSH-into-one-of-our-EC2-instances)
* [Query redis](#query-redis)
* [Insert reply-to email address](#insert-reply-to-email-address)
* [Provider 5xx vs 2xx stats](#provider-5xx-vs-2xx-stats)
* [Requests for historical delivery records](#requests-for-historical-delivery-records)
* [Request to remove ability to receive text messages for a service](#Request-to-remove-ability-to-receive-text-messages-for-a-service)
* [Rotate all yearly credentials](#Rotate-all-yearly-credentials)
* [Upload returned letters](#Upload-returned-letters)
* [Performance/Availablity Stats Summary](#performanceavailability-stats-summary)
* [Search events table](#search-events-table)

## Emergency Alerts runbook
https://docs.google.com/document/d/1J99yOlfp4nQz6et0w5oJVqi-KywtIXkxrEIyq_g2XUs/edit

Contains runbook plays for everything to do with emergency alerts. Private due to contact details in there.


## Replay notification callbacks

If callbacks have failed to be sent to a service, for example because their service was down and we have retried the maximum number of times, the service may ask to have the callbacks sent again. To do this:

1. Find the client references for all the notifications that need to be replaced and put these in a CSV file without a header e.g.

```
\copy (select client_reference
from notifications
where notification_type = 'email'
and service_id = 'your-service-id'
and updated_at >= '2019-12-04 05:45'
and updated_at <= '2019-12-04 07:25') To 'callbacks.csv';
```
Your file should look like:
```
client-reference-uuid-1
client-reference-uuid-2
client-reference-uuid-3
```

2. Run the replay-service-callbacks command from the API

```
cat callbacks.csv | cf ssh notify-api -i 0 -c "cat > remote_path.csv" # copy your local file to instance
cf ssh notify-api -i 0
/tmp/lifecycle/shell # source the environment
flask command replay-service-callbacks -f ../remote_path.csv -s your-service-id
```

## Rerun a task in production
```
cf ssh notify-delivery-worker-periodic
/tmp/lifecycle/shell # source the environment
flask shell

# then run the appropriate task, for example
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
collate_letter_pdfs_to_be_sent.apply_async(queue='periodic-tasks')
```

## Deal with services with high failure rates or sending sms to tv numbers

Relates to [an automated ticket in Zendesk](https://github.com/alphagov/notifications-api/pull/2667).

This means the service is wasting a lot of money sending SMS notifications that aren't being received. Even though the notifications aren't delivered (`permanent-failure`), we still get billed for them.

Possible reasons for the failures include:

- The service is using a live API key and sending to TV numbers. TV numbers are fake and in the range 07700 900000 to 900999. The service should use a test API key, or use [the specific numbers we give out for smoke testing](https://docs.notifications.service.gov.uk/rest-api.html#smoke-testing).

- The notifications are incorrectly being marked as spam and blocked at the provider/receiver end.

- The service has out-of-date phone records for their users. In this case we should check they're aware of the failures, and use another contact method to update their records.

You should do a little investigation to see if there's a pattern in the failures. In all cases, you should email the service from your normal work email to explain the problem and suggest a next step. Send the email to at least two of the admins for the service in question.

## Deal with letter manually printed by postal provider
Sometimes we get an email from our postal provider to say they had to manually print a letter. This can be because they have included font small than 6pt for example. If they have manually printed the letter will will not get a delivery receipt for the letter.

### Action
Typically they attach the letter to the email, which means we can find the notification id from the db. 
```
Select * from notifications where reference=?
```
Then update the letter to delivered.
```
UPDATE notifications
SET notification_status = 'delivered', updated_at=now()
where id = ?
```

## Deal with letter pending virus scan for 90 minutes

1. Get the reference for the notification from the zendesk ticket
2. Log into AWS and look in the `production-letters-scan` to check that the file is in there. You are looking for the file which contains the reference from the previous step in the name
3. Copy the filename for the notification from the file in S3.
4. Rerun the scan file task. Follow the instructions to [Rerun a task in production](#Rerun-a-task-in-production) with the following task. **Change the filename before you paste into the shell**, as it will likely run without you having to press "Enter")
```
from app import notify_celery
notify_celery.send_task(name='scan-file', kwargs={'filename': letter_filename}, queue='antivirus-tasks')
```

Note, it is possible for the letter not to be in the scan bucket but to have a status of `pending-virus-check`. We keep letters in that status while they are sanitised by template preview, so you may need to check the logs to see where the letter "got stuck" and to run a different task.

## How to run tests on Concourse for a third-party PR

If a third-party user creates a PR against any of our repos, concourse won't automatically run any tests against it. This is because it would be simple for that user to edit the PR to perform malicious actions in the test script. For these pull requests, the process should be two-stage.

* Manually look through the PR. At this stage we're just interested in does the PR seem honest and well intentioned, or does it look like it'll do something malicious. You don't need to create and publish a github review at this point.
* Pull the branch and then push it.
  ```sh
  export PULL_REQUEST_ID=123 # grab this ID from the URL of their pull request
  git fetch origin pull/$PULL_REQUEST_ID/head:concourse-test-pr-$PULL_REQUEST_ID
  git checkout concourse-test-pr-$PULL_REQUEST_ID
  git push
  ```
* Follow the link from the output to open the new PR.

Because the new PR is created from within the repo rather than from a fork, concourse will run. Then, because the head commit has the same code sha as the third party's branch, concourse will update their PR with a ✅ or a ❌ too! Note that the third party isn't able to see the actual test run details, so you'll need to tell them what went wrong.

If you rebase, merge, or add commits to your branch (or if they add commits to their branch) this won't work.

## Deal with Letters still in sending
We have [an alert](https://github.com/alphagov/notifications-api/blob/7c304f67532400c99098911742d5cb2b58bbce6d/app/celery/nightly_tasks.py#L181) that triggers at 15:30 to check if we have a delivery response file from our postal providers. The postal providers do receive this Zendesk ticket as well, so we should expect a response from them anyway for this. If letters are still in sending a few hours after this alert and we haven't heard from them, then send them a chaser email.

Query to find letters still in sending
```psql
SELECT count(id),  date(sent_at) sent_at, notification_status
  FROM notifications
 WHERE notification_type = 'letter'
   AND key_type='normal'
GROUP BY date(sent_at), notification_status
ORDER BY 2;
```

If there are unsent letters going back multiple days, the following query can be used to get an overview of which organisations are affected, to assess the impact and point towards queries to run next.

```
select date(sent_at), organisation.name, postage, count(*) from notifications
inner join services on notifications.service_id = services.id
inner join organisation on services.organisation_id = organisation.id
where notification_type = 'letter'
and key_type = 'normal'
and notification_status = 'sending'
and notifications.sent_at between localtimestamp - interval '14 days' and localtimestamp - interval '2 days'
group by organisation.name, date(sent_at), postage
order by date(sent_at) asc;
```

Write a note on Zendesk ticket if you contact DVLA in this matter. This will help the person who is on support after you. We suspect the alert is often because DVLA haven't yet uploaded any delivery receipts for a particular day. On the other hand, if there are just a few letters still sending, then it's worth investigating further and including a report in the email.

```
SELECT service_id, postage, template_id, array_agg(reference) as references
FROM notifications
WHERE
  notification_type = 'letter' AND
  notification_status = 'sending' AND
  key_type='normal' AND
  date(sent_at) = '<date>'
GROUP BY service_id, postage, template_id
```

## Deal with Letters still in created
We have an alert that runs at 09:00 every morning Monday to Fridays.
There can be more than one reason that the letters did not get picked up in the nightly job to send to the postal provider but typically it is usually a problem with sending the files via SFTP. I recommend re-running the `collate-letter-pdfs-to-be-sent` task. This will look for letters due to be sent and is safe to run the next morning. 

You can use this query to find all the notifications still in created but should be in sending.
```psql
SELECT count(*)
 FROM notifications
WHERE created_at <= '2021-10-06 16:30'
  AND notification_status = 'created'
  AND notification_type = 'letter';
```
The created_at filter should use the right timestamp, 16:30 if we are in BST or 17:30 if we are not.

```bash
cf ssh notify-delivery-worker-periodic
#source environment
/tmp/lifecycle/shell # source the environment
flask shell
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
collate_letter_pdfs_to_be_sent.apply_async(queue='periodic-tasks')
```

Once the tasks on the ftp application are complete you can run the query again, the count should be zero. 

## Updating letters or other notifications to either technical-failure or permanent-failure
We have had situations where a letter can not be printed and delivered, which means we need to update the notification status of the letter to either technical-failure or permanent-failure. Any time you are altering production data make sure to have a pair.

Whether you update the letter to technical-failure or permanent-failure depends on whether we can fix the issue for that letter or not. When DVLA tell us they can't print the letter, update it to permanent-failure

Query to update the letter to permanent-failure

```psql
UPDATE notifications
   SET notification_status = 'permanent-failure', updated_at=now()
 WHERE id = 'id-of-letter';
```

We will need to fix ft_billing, the table that aggregates billing data for a whole day, by service, template, etc. Before doing that you'll need to check if today is after the data retention for the service. If this has happened 7 days after the letter was created it is possible some of the notifications have been purged and moved to notification_status. If that is the case you'll need to follow the instructions below the day after you've updated the notifications to permanent-failure or technical-failure.

Delete rows in ft_billing and re-run the task, where bst_date is the day the notification was created (make sure to take BST into account if the letter is created around 23:00 in the summer.

Make a copy of the relevant rows from the ft_billing table before you delete them.

```psql
CREATE TABLE back_up_ft_billing_15_10_20 AS (SELECT * FROM ft_billing WHERE bst_date = '2020-10-15');
```

```psql
delete from ft_billing
where bst_date = '2020-10-15'
and notification_type = 'letter';
```

```bash
cf ssh notify-delivery-worker-reporting
/tmp/lifecycle/shell # source the environment
flask shell
from app.celery.reporting_tasks import create_nightly_billing_for_day
create_nightly_billing_for_day.apply_async(kwargs={"process_day": "2020-10-15"}, queue="reporting-tasks")
```

Re-run the query to check billing.
```psql
SELECT *
  FROM ft_billing
 WHERE bst_date = '2020-10-15'
   AND service_id = 'notification.service'
   AND template_id = 'notification.template_id';
```

Compare to back up table
```psql
SELECT *
  FROM back_up_ft_billing
 WHERE bst_date = '2020-10-15'
   AND service_id = 'notification.service'
   AND template_id = 'notification.template_id';
```

Drop the back up table once you are happy with the results. PLEASE be careful and double/triple check you have the right table name.

```psql
DROP TABLE back_up_ft_billing;
```

Any time you are altering production data make sure to have a pair. 

## Log into the DB as a particular postgres user
Run `cf env <app name>` to get the postgres host (for example `cf env notify-api`). In the VCAP_APPLICATION env var there will be the postgres host, name, username and password.

Use the host string to run:

```cf ssh  -L 15432:<db host>:5432 notify-api```

This will ssh to one of the notify-api instances, open a tunnel and expose the db port on 15432.

In another window connect psql to localhost on 15432:

```psql -h localhost -U <username> -p 15432 <name>```

## Add new inbound SMS numbers

We may run out of inbound numbers from time to time. If we do, we'll need to provision more from MMG. Email their support email address requesting additional numbers. They'll send back a CSV containing new numbers.

First, you'll need to go into the CSV and make sure all numbers are written `07xxxxxxxxx` rather than `447xxxxxxxxx` or any other variant.

To upload them, make sure you're logged in to cloudfoundry and pointing at prod. Then run the following. (Note: The app chosen to ssh on to is not important as long as it is an API app, but reporting is chosen since it doesn't do any work during the day.)

```
cat <FILENAME>.csv | cf ssh notify-delivery-worker-reporting -i 0 -c "cat > new_inbound_numbers.csv" # copy your local file to instance

cf ssh notify-delivery-worker-reporting -i 0

/tmp/lifecycle/shell
flask command insert-inbound-numbers -f /home/vcap/new_inbound_numbers.csv
```

You should then test the numbers are good by sending a message to them using the CSV (you'll need to add a `phone_number` header row) and this template:

https://www.notifications.service.gov.uk/services/d6aa2c68-a2d9-4437-ab19-3ae8eb202553/templates/39d2f2d6-90eb-40b1-893a-5557868af95f.

You should expect to see delivery receipts for the messages sent. The messages won't go anywhere as they won't be assigned to services yet, but there should be logs in kibana reading `Inbound number "{}" from mmg not associated with a service`

## Update provider priority
To update the resting priority points for the SMS providers, update the [configuration](https://github.com/alphagov/notifications-api/blob/master/app/config.py#L146) and redeploy. 

### How it works
When we send a SMS we choose which provider to send using a random selection with a weighting based on the priorities set for each provider. Each provider has a resting priority set in the config file at start up of the app. There are a couple ways the priority levels can change. 

If the provider is returning a 500 when we post we reduce this priority level. Or we can manual change the priority levels from the [platform admin provider page]( https://www.notifications.service.gov.uk/provider/edit-sms-provider-ratio)

Every five minutes there is a task that will reset the priority to the resting levels if the priorities have been updated because of an exception from the provider or been updated by a platform admin user. 

## FTP upload failed resend notifications in technical failure
If the FTP upload fails we will have a number of letters with a `technical-failure` status. In order to resend the letters we need to update the status to `created` and then re-run the `collate_letter_pdfs_to_be_sent` task.

Query
```psql
UPDATE notifications
   SET notification_status = 'created', updated_at=now()
WHERE notification_type = 'letter'
AND notification_status = 'technical-failure'
AND created_at > 'previous deadline';
```
`previous deadline` is 17:30 BST 2 days ago, for instance if it's 2020-07-21 09:00 and you want to re-run yesterdays print run, then use 2020-07-19 16:30 (timestamp in UTC) as the `previous deadline`

Re-run the task
```
cf ssh notify-api # any app will be ok
/tmp/lifecycle/shell # source the environment
flask shell
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
collate_letter_pdfs_to_be_sent.apply_async(queue='periodic-tasks')
```

## SSH into one of our EC2 instances

Save the following file as your `~/.ssh/config`.

```
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa

Host preview
    ForwardAgent yes
    HostName <REPLACE WITH THE PUBLIC DNS FOR THE PREVIEW BASTION EC2>
Host staging
    ForwardAgent yes
    HostName <REPLACE WITH THE PUBLIC DNS FOR THE STAGING BASTION EC2>
Host prod
    ForwardAgent yes
    HostName <REPLACE WITH THE PRIVATE DNS FOR THE PREVIEW BASTION EC2>

Host preview-ftp
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PREVIEW FTP EC2>
  ProxyCommand ssh -W %h:%p preview
Host preview-paas-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PREVIEW PAAS PROXY EC2>
  ProxyCommand ssh -W %h:%p preview
Host preview-egress-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PREVIEW EGRESS PROXY EC2>
  ProxyCommand ssh -W %h:%p preview

Host staging-ftp
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE STAGING FTP EC2>
  ProxyCommand ssh -W %h:%p staging
Host staging-paas-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE STAGING PAAS PROXY EC2>
  ProxyCommand ssh -W %h:%p staging
Host staging-egress-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE STAGING EGRESS PROXY EC2>
  ProxyCommand ssh -W %h:%p staging

Host prod-ftp
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PROD FTP EC2>
  ProxyCommand ssh -W %h:%p prod
Host prod-paas-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PROD PAAS PROXY EC2>
  ProxyCommand ssh -W %h:%p prod
Host prod-egress-proxy
  Hostname <REPLACE WITH THE PRIVATE IP FOR THE PROD EGRESS PROXY EC2>
  ProxyCommand ssh -W %h:%p prod
```

You will need to replace the values with IP and DNS addresses for the environment and instance of your choice. You will find the values in the AWS user interface in details for the EC2 instances.

Note, the public DNS addresses for the bastion will always remain the same but the private IP addresses for the instances will regularly rotate so may need updating every time you want to SSH.

You can then ssh by doing `ssh preview-ftp` or `ssh prod-paas-proxy`

## Query redis

To query redis, you need to do it from one of the admin instances:

```
cf ssh notify-api
/tmp/lifecycle/shell
flask shell
from app import redis_store
```

Then you can query keys
```
redis_store.redis_store.keys('user-*')
```

## Insert reply-to email address 
Sometimes the service is having trouble getting the reply-to email address to validate properly because of delays to delivery receipts. As a platform admin you can add the reply-to email address for the service, the validation step will be skipped.

## Provider 5xx vs 2xx stats

We need to fetch quarterly stats on our SMS provider's HTTP status responses. You'll need to log in to AWS, then head to Cloudwatch > Logs > Insights: https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights

From here you can load up the query by clicking on the queries tab on the right and choosing "SMS provider http response status counts". Set the date range to the desired range and click run.

Note: Cloudwatch Insights will time out after 15 minutes so may not get a full picture, but should hopefully be enough of a random spread to get a good idea. If you want exact figures you'll need to run the query month by month (or some other smaller length of time) and then sum them.

You'll then need to work out a percentage for each provider value by dividing `(1 - ((num failures) / (num successes + num failures))) * 100`. Note that MMG can fail and still return 200, so you'll need to make sure you're including that in the number of failures.

## Requests for historical delivery records

Sometimes we get asked for records of notifications after they've been archived and are no longer visible in the service dashboard. This could be in response to a legal challenge about whether we sent a notification, for example.

**WARNING: the `notification_history` table can be slow to query due to its size, so use as many `WHERE` clauses as possible.**

```
\x # turn on extended display to format output

select                                                                          
  notification_history.id as notification_id,                                                                                    
  client_reference,                                                                                                              
  service_id,                                                                                                                   
  services.name as service_name,                                                                                                 
  notification_status,                                                                                                           
  notification_history.created_at as created_at,                                                                                 
  sent_at,                                                                                                                       
  updated_at as delivery_time                                                                                                  
from notification_history                                                                                                      
inner join services on service_id = services.id                                                                                
where                                                                                                                            
  service_id='<service_id>' and  
  notification_type='email' and                                                                        
  client_reference in ('<ref_1>')                                                                                                                                                       
```

## Request to remove ability to receive text messages for a service

When a service no longer wishes to receive text messages we need run some updates in the database and determine if it's okay to reuse the inbound number for another service. The only time it's okay to release the inbound number is if the service is in trial mode and the inbound number has never been used. You can check `inbound_sms` and `inbound_sms_history` to see if any messages for the service have been received. 

#### Queries to update the service to remove the ability to receive text messages and release the inbound number. It's always good to take a copy of the data before running update/delete statements, so I have included the selects here as well

```psql

select * from service_sms_senders where service_id= 'service_id';
select * from inbound_numbers where service_id = 'service_id';

select * from service_permissions where service_id= 'service_id';

delete from service_permissions where service_id = 'service_id' and permission = 'inbound_sms';

update inbound_numbers 
set service_id = null, updated_at = now()
where id = 'inbound_number_id_from query 2';

delete from service_sms_senders where id = 'service_sms_senders_id from query 1';
```

You will need to clear the service cache in order to see the permission update on the front end. 

#### Queries to update the service to remove the ability to receive text messages and archive the inbound number. It's always good to take a copy of the data before running update/delete statements, so I have included the selects here as well

```psql

select * from service_sms_senders where service_id= 'service_id';
select * from inbound_numbers where service_id = 'service_id';

select * from service_permissions where service_id= 'service_id';

delete from service_permissions where service_id = 'service_id' and permission = 'inbound_sms';

update inbound_numbers 
set service_id = null, updated_at = now(), active = false
where id = 'inbound_number_id_from query 2';

delete from service_sms_senders where id = 'service_sms_senders_id from query 1';
```

You will need to clear the service cache in order to see the permission update on the front end. 
Notice the only difference in the queries is to mark the inbound number as inactive. 

## Rotate all yearly credentials

TBC but we should put in place a list of credentials that need to be rotated every year and instructions here for how to do it. An example credential that we want to rotate every year is the GOV.UK Fastly API keys

## Upload returned letters

On the first of every month we get a list of letter file names that have been returned. We need to upload that list using [returned letters page](https://www.notifications.service.gov.uk/platform-admin/returned-letters).
The list of letters is now too long to copy in one go, we get SQS error that the message is too big. If you save the XLS file as CSV, then split the file with 2000 rows in each file. 

```bash
split -l 2000 returned-letters.csv
``` 

## Performance/Availability Stats Summary

Every ~fortnight Caley needs single number summaries for two values:

#### Platform Availability

For this we need to get the X% of requests successfully processed.

You'll need to log in to production AWS (`gds aws notify-prod -l`). Go to the cloudwatch insights page, and make sure you're on the region "eu-west-1".

Then run the following insight query for the date range requested, against the log group `paas-api-nginx-access`.

```
fields status
| filter request like /\/v2\/notifications/
| stats count(*) as status_count by status
```

You'll then need to sum up all the 2xx, 3xx, 4xx results (except 499!) vs 499, 500, 502, 503 or 504, to find the percentage of failed requests. (`100 * sum_good_requests / (sum_good_requests + sum_bad_requests)`).

##### Processing Performance

For this we need to retrieve Y% of messages being sent within 10 seconds of request

log in to the production notify-db

```sql
SELECT
sum(messages_within_10_secs)::float / sum(messages_total)::float * 100.0
FROM ft_processing_time 
WHERE bst_date >= '2021-04-01';
```

# Search events table

If a user questions why something happened, for instance why am I no longer on a service. You can search the events table using a query like below.

```psql
select data, data ->> 'user_id' from events where event_type = 'remove_user_from_service' and data ->> 'user_id' = '7e230e3d-0f42-4594-9fd2-98cecd978058' order by created_at desc;
```

The data field in the events table is json, you can search the json for a specific attribute like user_id by using that syntax above. 

### What events to do we have?

Other than looking in the code for the events we save you can query for distinct event_types

```psql
select distinct event_type from events;
          event_type           
-------------------------------
 sucessful_login_remember_me
 sucessful_login
 add_user_to_service
 update_user_mobile_number
 update_user_email
 remove_user_from_service
 change_broadcast_account_type
 archive_user
(8 rows
```

It's also worth remembering that the services/{id}/history page gives us a lot of information about what changes have happened. 
