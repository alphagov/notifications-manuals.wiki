# Table of contents

#### Updating services/orgs
* [Increasing a service’s rate limit or daily limits](#increasing-a-services-rate-limit-or-daily-limits)
* [Update who signed the agreement for an organisation](#update-agreement-for-organisation)
* [Request to remove ability to receive inbound text messages for a service](#request-to-remove-ability-to-receive-inbound-text-messages-for-a-service)
* [Deal with services with high failure rates or sending sms to tv numbers](#deal-with-services-with-high-failure-rates-or-sending-sms-to-tv-numbers)
* [Fixing a service that can't validate reply-to email address](#fixing-a-service-that-cant-validate-reply-to-email-address)
* [Deleting (or "archiving") a service](#deleting-a-service)
* [Restoring (or "unarchiving") a service](#unarchiving-a-service)

#### Letters
* [Letters team manual - how letters work](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Letters/Team%20Manual/Letter%20Team%20Manual.docx?d=wee4e80f6e59b4cdabff9c413bc0300cf&csf=1&web=1&e=ELEYjo)
* [Upload returned letters](#upload-returned-letters)
* [Deal with letter manually printed by postal provider](#deal-with-letter-manually-printed-by-postal-provider) 
* [Deal with letters still in sending](#deal-with-letters-still-in-sending)
* [Deal with Letters still in created](#deal-with-letters-still-in-created)
* [Updating letters or other notifications to technical-failure or permanent-failure](#updating-letters-or-other-notifications-to-either-technical-failure-or-permanent-failure)
* [Fixing letters in technical-failure](#fixing-letters-in-technical-failure)
* [Cancelling letters for a service](#cancelling-letters-for-a-service)
* [Template preview letters incident recovery process](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Notify%20-%20Operations%20Manual/Template%20preview%20incident%20recovery%20processes.docx?d=w42997ebaf4fa4967bc2692360cfe4ab1&csf=1&web=1&e=0OGxjs)

#### Requests for stats
* [Provider 5xx vs 2xx stats](#provider-5xx-vs-2xx-stats)
* [Requests for historical delivery records](#requests-for-historical-delivery-records)
* [Performance/Availability Stats Summary](#performanceavailability-stats-summary)
* [Product group metrics](#product-group-metrics)
* [DWP Monthly Reports](#dwp-monthly-reports)
* [Get a notifications CSV report for a service](#get-a-notifications-csv-report-for-a-service)

#### Infra related stuff (AWS, Redis, etc)
* [Log into the DB as the admin/root postgres user](#log-into-the-db-as-the-adminroot-postgres-user)
* [SSH into one of our ECS instances](#ssh-into-one-of-our-ecs-instances)
* [Query Redis](#query-redis)
* [Deal with Redis outages](#deal-with-redis-outages)
* [Manage SES email sender static IPs](#manage-ses-email-sender-static-ips)
* [Deal with AWS Shield events (DDoS mitigation)](#deal-with-aws-shield-events-ddos-mitigation)
* [Database restore and/or database failover](https://github.com/alphagov/notifications-manuals/wiki/Postgres-databases#backups)

#### Document download
* [429s on document-download-api](#429s-on-document-download-api)
* [Blocking access to document-download files](#blocking-access-to-document-download-files)

#### Other
* [Rerun a task in production](#rerun-a-task-in-production)
* [Add new inbound SMS numbers](#add-new-inbound-sms-numbers)
* [Update provider priority](#update-provider-priority)
* [MMG and Firetext Staging Limits](#mmg-and-firetext-staging-limits)
* [Rotate all yearly credentials](#rotate-all-yearly-credentials)
* [Search events table](#search-events-table)
* [Retry: inbound_sms/callback has retried the max number of times for service](#retry-inbound_smscallback-has-retried-the-max-number-of-times-for-service)
* [Fixing known functional tests failures](#fixing-known-functional-tests-failures)
* [Uploading new crown and non-crown agreements](#uploading-new-crown-and-non-crown-agreements)
* [Get data for an email that contains a bullet point list of services](#get-data-for-an-email-that-contains-a-bullet-point-list-of-services)
* [Rotating local/tools DVLA API credentials](#rotating-localtools-dvla-api-credentials)
* [Handle any security vulnerabilities and dependency updates](#handle-any-security-vulnerabilities-and-dependency-updates)
* [Look at senderID history](#look-at-senderid-history)
* [How to delete files sent to users](https://github.com/alphagov/notifications-manuals/wiki/Support-Runbook#how-to-delete-files-sent-to-users)
* [How to GET email addresses of end users who clicked on the secure link](https://github.com/alphagov/notifications-manuals/wiki/Support-Runbook#how-to-delete-files-sent-to-users)

----



## Handle any security vulnerabilities and dependency updates

[this is not a daily support task *yet*, we need to clean up and prepare for it, so we start with a clean slate]

When you are on support, spend some time making sure that our dependencies are secure and up to date:

1. If there is a Zendesk ticket about security vulnerabilities, action it like you would any other tickets - try to merge in patches that make those dependencies secure again, and if you are too busy, ask other team members for help.
2. Look at the list of open PRs across our repos and process any open dependency update PRs. Again, if you are too busy to do it on your own, ask for help, don’t let it slide.

### How to process a dependency update PR:
1. Skim through the changelog for the dependency to see if there are any things that could obviously affect us
2. Lock down any sub-dependencies
* Python: Check out the branch, run `make-freeze-requirements` and commit the resulting requirements.txt, and fix any errors returned by the Concourse build.
* Node: the Dependabot commit already includes all the changes to package.json and package-lock.json needed to update sub-dependencies
* Terraform: likely Dependabot does it for us, similarly to Node
3. If tests are passing and no obvious issues, merge and deploy the PR
4. If you find some issues, if you have time, try to fix them, if you are busy, either ask the team for help or write up and prioritise a Pivotal ticket for that update.


## Increasing a service’s rate limit or daily limits

Any request to increase a limit should be posted in Slack so the team can comment.

All requests should be recorded in a Zendesk ticket, even if they come from elsewhere. To make the increase temporary, set **Type** to **Task** and **Due date** to when it should expire. Document the previous limits in an internal note and submit as **Pending**.

### Rate limit

The number of API requests to send a message a service can make per second. 

Do not wait for comments from the team or further information from the service if:
* the messages are time-critical, for example two factor texts or covid test results or
* the service is getting 429 responses and can’t handle them (yet)

If the requested increase is not specific (for example if the service is having problems and just needs some more headroom) or the reasoning for a specific increase is unclear, suggest a low initial increase of 50% from the default (for example 3,000/min => 4,500/min).

After taking any immediate action, ask the service how long they need the new limits for and why. Make the increase temporary if possible. You only have to wait for comments from the team if the increase is for longer than a month.

### Daily limits

The number of messages a service can send per day. Shared between API, one off and CSV uploads.

Do not wait for comments from the team or further information from the service if they are:
* asking for less than 5 million emails or text messages per day or
* blocked from sending messages (either by a 429 response or an error when sending messages through the website)

If the user is sending a one-off campaign, ask them how long they need the increase for and make it temporary.

***

It’s worth checking we’re still within our capacity:
* Email: check [daily emails](https://www.notifications.service.gov.uk/performance) are still well below our daily SES capacity (30M)
* Text messages: check [daily texts](https://www.notifications.service.gov.uk/performance) are still well below our daily SMS capacity (~10M)
* Letters: ???

***

Based on [decisions made in a team discussion](https://docs.google.com/document/d/1gY5F8H5T4V-Lto4560kc5pkpR6Fb-8P4jaEnUCJFygA/edit#) [broken link].

## Rerun a task in production
```bash
gds aws notify-preview-admin -- ecs-exec.sh
source /opt/venv/bin/activate
flask shell
```
```python
# then run the appropriate task, for example
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
collate_letter_pdfs_to_be_sent.apply_async(queue='periodic-tasks')
```

## Deal with services with high failure rates or sending text messages to TV numbers

Relates to [an automated ticket in Zendesk](https://github.com/alphagov/notifications-api/pull/2667).

This means the service is wasting a lot of money sending text messages that are not being received. Even though the notifications aren't delivered (`permanent-failure`), we still get billed for them.

Possible reasons for the failures include:

- The service is using a live API key and sending to TV numbers. TV numbers are fake and in the range 07700 900000 to 900999. The service should use a test API key, or use [the specific numbers we give out for smoke testing](https://docs.notifications.service.gov.uk/rest-api.html#smoke-testing).

- The notifications are incorrectly being marked as spam and blocked at the provider/receiver end.

- The service has out-of-date phone records for their users. In this case we should check they're aware of the failures, and use another contact method to update their records.

We do not need to contact these services which are known to have a high failure rate:
- [NHS Patient gone away](https://www.notifications.service.gov.uk/services/5929cb38-f3fb-4058-8f5f-8a4af7f96357) (`5929cb38-f3fb-4058-8f5f-> 8a4af7f96357`)

Do a little investigation to see if there’s a pattern in the failures. Then email the team members from one of these templates:
- [High rate of messages to TV numbers](https://www.notifications.service.gov.uk/services/d6aa2c68-a2d9-4437-ab19-3ae8eb202553/templates/49b315a3-1771-4281-be99-4dfb8b5fcbc1)
- [High rate of failed text messages](https://www.notifications.service.gov.uk/services/d6aa2c68-a2d9-4437-ab19-3ae8eb202553/templates/c19116de-60d1-413a-b477-983c47ed7966)

Send the email to all team members with the ‘Manage settings’ permission.


## Deal with letter manually printed by postal provider

Sometimes we get an email from our postal provider to say they had to manually print a letter. This can be because they have included font small than 6pt for example. If they have manually printed the letter will will not get a delivery receipt for the letter.

Typically they attach the letter to the email, which means we can find the notification id from the db. 

```sql
Select * from notifications where reference=?
```
Then update the letter to delivered.
```sql
UPDATE notifications
SET notification_status = 'delivered', updated_at=now()
where id = ?
```

## Deal with Letters still in sending

We have [an alert](https://github.com/alphagov/notifications-api/blob/cdb43fbaf6f9c1164017cdfc7a221c81678382bc/app/celery/nightly_tasks.py#L184) that runs at 17:00 and creates a Zendesk ticket if there are letters that haven't been sent from several days ago. 

The ticket CCs a Google Group which will automatically notify DVLA about this. Any public replies we make on the ticket will also go to the group. Any replies from DVLA will appear as internal notes on the ticket and the replier will be added to the CC list.

1. Check if the receipts have arrived since the ticket was created. If they have, go to the last step 

    ```sql
    SELECT count(id),  date(sent_at) sent_at, notification_status
       FROM notifications
    WHERE notification_type = 'letter'
        AND key_type='normal'
        AND sent_at >= date(now()) - interval '7 days'
    GROUP BY date(sent_at), notification_status
    ORDER BY 2;
    ```

2. Check the logs for the letter callbacks.

The status of a letter gets updated when we receive a callback from DVLA to say that it has been delivered. We don't have a way of checking the logs for all callbacks sent for letters sent on a particular day, but we do create a log line for each callback received. You can check the logs for any errors when running the [task to process callbacks](https://github.com/alphagov/notifications-api/blob/e97bd2e9c914e12f8e1c5f3a635a07387b08d8aa/app/notifications/notifications_letter_callback.py#L102). You can also check a few of the letters we were expecting to be delivered to see if we have the `"Letter callback for notification id %s received"` log line for that letter.

3. If the callbacks have not arrived, send a public reply to the ticket asking DVLA for an update on the missing callbacks. 

    If DVLA are still having trouble identifying the letters that are still in sending then you could attach a CSV with a list of affected letters:

   ```sql
   SELECT service_id, postage, template_id, array_agg(reference) as references
   FROM notifications
   WHERE
     notification_type = 'letter' AND
     notification_status = 'sending' AND
     key_type='normal' AND
     date(sent_at) = '<date>'
   GROUP BY service_id, postage, template_id
   ```

4. Once DVLA have confirmed that they have sent missing delivery receipts, double-check it in the DB using the query above.

5. Make a public reply in the Zendesk ticket (so DVLA know) and submit it as solved.

## Deal with Letters still in created
We have an alert that runs at 07:00 every morning Monday to Fridays.
There can be more than one reason that the letters did not get picked up in the nightly job to send to the postal provider. Re-running the `collate-letter-pdfs-to-be-sent` task will look for letters due to be sent and is safe to run the next morning but it is not always advisable to re-run this task. This is because DVLA normally leave such letters and merge them with the following afternoon’s batch to ensure they get max postage discount. If the letters are first class and need to be processed they can process those manually. 

It's therefore worth checking the content or postage type of the letter and the service that sent it to help decide, and email DVLA beforehand.

You should consider re-running the task if:
- the content of the letter sent is of high importance (ie. information the user needs to know as soon as possible) or time-based to a near date (ie. about an appointment in the next week)
- any of the letters have first-class postage

It might not be worth running the task if:
- the intent of the letter wouldn't be affected by a day's delay (ie. copies of documents sent for legal purposes or marketing letters)
- the impact to the service is low due to number of letters affected (ie. it's a large-volume service sending a non-critical letter and only a few were still in created)

You can use this query to find all the notifications still in created but should be in sending, you need to use 16:30 the day before during British Summer Time, and 17:30 the day before during Greenwich Mean Time:
```sql
SELECT count(*)
 FROM notifications
WHERE created_at <= '<SOME DATE YYYY-MM-DD> 1<6/7>:30'
  AND notification_status = 'created'
  AND notification_type = 'letter';
```

To send the letters:

Before running the task, let DVLA know by email ([contact details are here](Provider-contact-details)) that this will happen.

```bash
gds aws notify-prod-admin -- ecs-exec.sh -s api-web -a -e "/bin/bash"
source /opt/venv/bin/activate
flask shell
```
```python
from datetime import datetime
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
from notifications_utils.timezones import convert_bst_to_utc

# year/month/day should be the day from which letters are still sending
# if you're here from a morning support ticket, then it's likely yesterday.
print_run_deadline_utc = convert_bst_to_utc(datetime(<year>, <month>, <day>, 17, 30, 0)).isoformat()
collate_letter_pdfs_to_be_sent.apply_async(kwargs={"print_run_deadline_utc_str": print_run_deadline_utc}, queue="periodic-tasks")
```

## Deal with letters not having been sent to DVLA

The letter life cycle is complicated and has many moving parts. When there is an issue with sending the files to DVLA there are a few things to consider and the actions you take will depend on what state everything is in. If you've been alerted that DVLA has not received all the files:

1. Assess what happened: 
* did the letter PDF get virus scanned/sanitised/generated in time? if the letter was created before 5:30, but the updated at was after 5:50, that could be the issue.
* did the task try and send that letter via the https api but crash?
2. Decide whether to resend letters or wait until the next day’s collate task. Questions to ask:
* did 1st class letters got sent before the app failed?
* What is the time of day?
It is worth it to resend in the morning, but maybe not in the afternoon. Late in the afternoon it could even interfere with the regular task at 5:30PM
3. See if letters were sent over successfully. You can do it by checking if those notification changed status from `created` to `sending`. You can use this query:

```sql
SELECT count(id),  date(created_at) sent_at, notification_status
  FROM notifications
 WHERE notification_type = 'letter'
   AND key_type='normal'
GROUP BY date(created_at), notification_status
ORDER BY 2;
```

## Updating letters or other notifications to either technical-failure or permanent-failure
We no longer manually set letters to `technical-failure`.   If you have a letter with the status of `technical-failure` see the [fixing letters in technical-failure](#fixing-letters-in-technical-failure) section.

1. **Check for a delivery receipt for the letter**

Letters that fail to print will still be overridden as `delivered`:

> We tend to send all print requests back in the response if they make it through to print.  We do not currently have it set up to mark the print as rejected in the response file. 
>
> Only time we don't respond within a response file is if the original data fails in Composition (pre-print).

If the letter is still in `sending`, check with DVLA if they would send a delivery receipt for it or not. If not, proceed to update letter status. If we are still waiting for a delivery receipt, create a Zendesk ticket / reminder:

- Set yourself as the requester.
- Assign "3rd Line--Notify Support".
- Set the "Form" to "Notify support".
- Add a tag of "govuk_notify_support" (so it shows up in our filters).
- Set “Type” to “Task”.
- Set “Due date” to the next day.
- Set the title to "Update letter to failed".
- Add all the details to the description.
- Submit the ticket as "Pending".

2. **Now update the letter to `permanent-failure`**

```sql
UPDATE notifications
   SET notification_status = 'permanent-failure', updated_at=now()
 WHERE id = 'id-of-letter';
```

3. **Rebuild `ft_billing` data for that service and day**

Run `flask command rebuild-ft-billing-for-day --service_id <SERVICE_ID> --day YYYY-MM-DD`. This will delete that service's ft_billing data for that day and recalculate it in full.

## Fixing letters in technical-failure

There are multiple reasons why a letter can have the `technical-failure` status. Reasons include

- the tasks to create the PDF for the letter reaching the maximum number of retries without succeeding
- a Boto error when trying to move the file between S3 buckets
- an error when attempting to scan the file
- DVLA sending a "REJECTED" status when sending the letter to them in the evening

We need to work out why the letters are in `technical-failure` so we know how to fix them

### Letters which are in technical-failure due to being rejected by DVLA

If DVLA reject a letter, causing it to have `technical-failure` status, we need to check with them why the letter was rejected and if it can be resent or not.

If the letter it can't be printed, we need to update its status to `permanent-failure` and let the service know.

A couple of examples of past reasons for letters being rejected are below.

#### PDF size above 2mb
Letters can be set with the status of `technical-failure` if the DVLA API rejects letters because the PDF size is significantly above 2mb.  This happens when a service submits a precompiled PDF or letter attachment that inflates in size when Notify use GhostScript to change the file to CYMK colour format.

You can check for this by searching logit for:
* `"template-preview post-sanitise filesize too big"` and `levelname: "ERROR"` *note* this is logged when the letter is converted and will occur before the letter is attempted to be sent to DVLA in the evening and set to technical failure.  If you find these entries, please triage them straight away as if there is more that 100 letters an [out of hours incident](https://docs.google.com/document/d/10L3sR1lA3PEQdgxqRfDsP4o0BJhChXP7M7lFdg3ampQ/edit?tab=t.0) will be triggered.
* `"error"` and `queue_name: "send-letter-tasks"`

If this happens the letters have not been sent to DVLA and will not be retried. DVLA will notice the letter quantity discrepancy as the daily volumes email will not match the number of letters received by the DVLA API, they may make contact to confirm. You will need to contact the service via a Zendesk ticket to explain why the letters have the status `technical-failure`.

In practice, we have seen letters larger than 2Mb sent with no issues, but we should be aware of big files that will be sent so we can monitor, particuarly if there are a large number or they're much large than 2Mb.

We originally thought this would be fixed when [this Trello ticket](https://trello.com/c/iUzmxrq9/233-update-template-preview-docker-image-to-use-debian-bookworm) was complete, but are still seeing the issue occasionally. Previous instructions are left below for reference:

To try and fix the issue, you can use a bookworm version of GhostScript to convert the file.  Instructions provided by Richard Park [in this thread](https://gds.slack.com/archives/C03S5QFTWSD/p1740765298180739) are as follows:

```
git clone git@github.com:alphagov/notifications-template-preview.git
cd notifications-template-preview
git checkout bookworm-2
docker build -t template-preview-bookworm --no-cache -f docker/Dockerfile .
```

create a local directory, `<path to local dir>` that contains the pdf you want to convert, and copy in the contents of `notifications-template-preview/tree/main/app/ghostscript`

your directory should look like:
```
richard.parke:GhostScript Example % ls
control.txt	example.pdf	rgb_to_cmyk.icc
```

edit control.txt so that it points to the local version of `rgb_to_cmyk.icc` it should look like this:
```
richard.parke:GhostScript Example % cat control.txt
Text_RGB	rgb_to_cmyk.icc	0	1	0
Graphic_RGB	rgb_to_cmyk.icc	0	1	0
Image_RGB	rgb_to_cmyk.icc	0	1	0
```

Once you're done, create a container from the image you built at the start and mount the directory
`docker run -it -v <path to local dir>:/conversion_dir template-preview-bookworm sh`

once you have a shell in the container, navigate to the mounted directory and then run the following:
```
cd /conversion_dir
gs -o <inputfile>.new.pdf -dCompatibilityLevel=1.7 -sDEVICE=pdfwrite -sPAPERSIZE=a4 -dFIXEDMEDIA -sColorConversionStrategy=CMYK -sSourceObjectICC=control.txt -dAutoRotatePages=/None -f <inputfile>.pdf
```

*note* the above GS command has been modified to prevent printable area problems.  With this command I needed to run the `<inputfile>.new.pdf` through the ghostscript command a second time to get a file smaller than 2mb.

`gs -o <inputfile>.new2.pdf -dCompatibilityLevel=1.7 -sDEVICE=pdfwrite -sPAPERSIZE=a4 -dFIXEDMEDIA -sColorConversionStrategy=CMYK -sSourceObjectICC=control.txt -dAutoRotatePages=/None -f <inputfile>.new.pdf`


#### Validation failure
Letters can be rejected by DVLA if they fail validation e.g. they don't have the `NOTIFY` tag, or because of international characters (Urdu has been problematic previously). This will cause them to be in `technical-failure`.  On occasion this is [due to a bug](https://gds.slack.com/archives/C010BPLQ4CE/p1778532093943929). It _may_ be possible to resend these letters if DVLA have managed to put in a workaround or agreed that the letters can be resent, but this must be agreed with them first.

To do this:

1. Ensure there are no other letters stuck in created for the affected date. You should get a count of `0` if this is the case.

```sql
SELECT count(*)
 FROM notifications
WHERE created_at <= '<SOME DATE YYYY-MM-DD> 1<6/7>:30'
  AND notification_status = 'created'
  AND notification_type = 'letter';

 count
-------
     0
(1 row)
```

2. Ensure the count of affected letters in `technical-failure` is correct. This is the total of all affected services' letters.

```sql
SELECT count(*)
 FROM notifications
WHERE created_at <= '<SOME DATE YYYY-MM-DD> 1<6/7>:30'
  AND notification_status = 'technical-failure'
  AND notification_type = 'letter'
  AND service_id IN ('<service_id_1>','<service_id_n>');

 count
-------
   xyz
(1 row)
```

3. Write your query to update these letters' status to created.  You **must** get 2 eyes approval and a cyberthumb for this query before running it. Your cyberthumb approval message should mention that you will be exec'ing onto an `api-web` container.

```sql
UPDATE notifications
SET
    notification_status = 'created',
    updated_at = now()
WHERE id IN (
    SELECT notifications.id
    FROM notifications
    WHERE created_at <= '<SOME DATE YYYY-MM-DD> 1<6/7>:30'
    AND notification_status = 'technical-failure'
    AND notification_type = 'letter'
    AND service_id IN ('<service_id_1>','<service_id_n>')
);
```

4. Run a query to confirm those letters are now in created. Your count should match the count from step 2.
```
SELECT count(*)
 FROM notifications
WHERE created_at <= '<same date as above>
  AND notification_status = 'created'
  AND notification_type = 'letter';

 count
-------
   xyz
(1 row)
```


5. Exec onto the api web container, select the `api-web` container
```bash
gds aws notify-prod-admin -- ecs-exec.sh -s api-web -a -e "/bin/bash"
```

6. Activate the venv and start a Flask shell
```bash
source /opt/venv/bin/activate
flask shell
```

7. Run the follow commands to resend the letters

```python
from datetime import datetime
from app.celery.letters_pdf_tasks import collate_letter_pdfs_to_be_sent
from notifications_utils.timezones import convert_bst_to_utc

# year/month/day should be the day from which letters are still sending
# if you're here from a morning support ticket, then it's likely yesterday.
print_run_deadline_utc = convert_bst_to_utc(datetime(<year>, <month>, <day>, 17, 30, 0)).isoformat()
collate_letter_pdfs_to_be_sent.apply_async(kwargs={"print_run_deadline_utc_str": print_run_deadline_utc}, queue="periodic-tasks")
```

## Cancelling letters for a service

If a service sent a batch of letters by CSV, they should be able to cancel that job by themselves. But if they sent the letters by API, there
is no easy way to cancel a large number of letters in the Notify interface, except one by one. In that case, we can help the service user cancel the letters by running following queries:

1. Check if you get the scope right, based on number of letters the user told you to cancel:

```sql
SELECT count(*) FROM notifications
WHERE notification_status = 'created'
AND service_id = '04cca2c6-3352-4da9-8c64-8782d7e47bf6'
AND notification_type = 'letter'
AND created_at BETWEEN '<start datetime>' AND '<end datetime>';
```

Only letters in `created` status can be cancelled, and only before the 5:30PM cut-off (unless they were created after the cut-off). 

2. If scope is right, cancel the letters (you will need to make a security notification for this query):

```sql
UPDATE notifications
SET notification_status = 'cancelled', updated_at = now()
WHERE notification_status = 'created'
AND service_id = '04cca2c6-3352-4da9-8c64-8782d7e47bf6'
AND notification_type = 'letter'
AND created_at BETWEEN '<start datetime>' AND '<end datetime>';;
```


## Log into the DB as the admin/root postgres user

This is not our standard way to [access our database](https://github.com/alphagov/notifications-manuals/wiki/Production-access#database-access) and should only be used for special debugging when you need to see specific queries being run by one of our applications.

Run:

```gds aws notify-prod-admin -- db-connect.sh --role admin notifydb -- psql```

## Add new inbound SMS numbers

We may run out of inbound numbers from time to time. If we do, we'll need to provision more from MMG. Email their support email address requesting additional numbers. They'll send back a CSV containing new numbers.

First, you'll need to go into the CSV and make sure all numbers are written `07xxxxxxxxx` rather than `447xxxxxxxxx` or any other variant.

To upload them, run the following to ssh to an ECS instance and then run the following commands. (Note: The app chosen to ssh on to is not important as long as it is an API app, but reporting is chosen since it doesn't do any work during the day.).  Please note as you are using a prod privileged account, you will need to complete the cyber-security-notifications slack workflow to get a cyber thumb before running these commands.

```
gds aws notify-prod-admin -- ecs-exec.sh -s api-web -a -e "/bin/bash"
```
Follow the on screen prompts to login to the api-reporting task and run the following commands:

```
# install VIM
apt update
apt install vim

# paste numbers into a local file
vim ./new_inbound_numbers.csv

flask command insert-inbound-numbers -f ./new_inbound_numbers.csv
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

## SSH into one of our ECS instances

Follow installation instructions as found here: https://github.com/alphagov/notifications-aws/blob/main/scripts/ecs-exec/README.md

```bash
gds aws notify-prod-admin -- ecs-exec.sh -s api-web -a -e "/bin/bash"
```
Note that you'll need to run a cyber security notification process if you're logging on to production

## Query Redis

We don't offer a direct connection to Redis at the moment. Instead you need to SSH into the admin app and query it using it the redis python package.

```bash
gds aws notify-prod-admin -- ecs-exec.sh -s api-web -a -e "/bin/bash"
source /opt/venv/bin/activate
flask shell
```
You can then use any redis-cli commands listed in this link https://redis-py.readthedocs.io/en/latest/commands.html. For example:
```python
from app.extensions import redis_client
redis_client.redis_store.keys("*")
redis_client.redis_store.get("your-key-name")
redis_client.redis_store.delete("your-key-name)
```

## Deal with Redis outages

When Redis is down, you do not need to do anything. This is because Notify doesn't need redis to run:

- [Rate limits are lifted while Redis is offline](https://github.com/alphagov/notifications-utils/blob/76742931b0de6b0c2653d59fe0bfc319019b1113/notifications_utils/clients/redis/redis_client.py#L109).
- [Queries go direct to the DB (may be slower)](https://github.com/alphagov/notifications-utils/blob/76742931b0de6b0c2653d59fe0bfc319019b1113/notifications_utils/clients/redis/__init__.py#L57).

Avoid processing support tickets while Redis is down, as this will increase the impact when it comes back.

Data in Redis may be stale when it comes back. You need to:

- Use [the platform admin page](https://www.notifications.service.gov.uk/platform-admin/clear-cache) to clear the whole cache.
- Assess the impact and decide if it's an incident.

To assess the impact, look for logs of the form ["Redis error performing delete on"](https://kibana.logit.io/s/9423a789-282c-4113-908d-0be3b1bc9d1d/app/kibana#/discover?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-4h,mode:quick,to:now))&_a=(columns:!(message,access.response_code),index:'logstash-*',interval:auto,query:(query_string:(query:'%22Redis%20error%20performing%20delete%20on%22')),sort:!('@timestamp',desc))). A deletion happens when the original record is being changed; the cache is then repopulated with "set" the next time the record is queried.

For each failed deletion, you will need to figure out where the data for the key is used, for example:

- `template` keys [will affect outgoing messages sent via the API](https://github.com/alphagov/notifications-admin/pull/4162#issuecomment-1048941578)

- `service` keys should only affect preview of the service SMS prefix.

This runbook was written following a 5 second outage.

## Manage SES email sender static IPs

We send from a pool of static IPs in SES. This is so that we can more tightly. Each IP address can send up to x emails per second (how much?), so we have 25 IP addresses so that we can support a burst volume of up to x concurrent email sends. 

If we need to increase this amount, we have to create a manual support ticket with AWS support. IP addresses take a while (how long?) to "warm up" (where they ramp up sending emails via them so that mailboxes dont view their sending patterns as suspicious), so we should try and do this in advance if possible.

The IP addresses can be viewed here:

> https://eu-west-1.console.aws.amazon.com/ses/home?region=eu-west-1#/dedicated-ips?tabId=standard-pools

If the IP addresses are amended (either new ones added or old ones removed) we should contact Egress, who maintain CJSM (Criminal Justice Secure Mail). Ask in the team for the email address of who to contact for that.

## Deal with AWS Shield events (DDoS mitigation)

We have configured [AWS Shield Advanced](https://aws.amazon.com/shield/) on our public-facing Cloudfront distributions, and enabled automatic application layer DDoS mitigation. This means that when AWS detects something that looks like an application-layer DDoS attack (for example, a request flood), a WAF rule will automatically be added to the ACL for that Cloudfront distribution to try to stop the attack. When this happens, a CloudWatch alarm will be triggered, which in turn will raise an incident on PagerDuty.

If this happens, the first thing you'll want to do is figure out if this is a genuine DDoS attack, as this alarm can sometimes be triggered by large volumes of requests from a single one of our users (potentially due to a service team testing their integration with our API). You might do this by checking if the traffic originates from one or a small number of IP addresses, and querying the logs for requests from those addresses to see if they all relate to the same service.

If it _is_ a genuine DDoS attack, and the automatic mitigation is working, then you don't need to take any further action other than monitoring the situation.

If it's _not_ a genuine DDoS attack, and you want to allow the traffic, you will need to disable automatic DDoS mitigation for that Cloudfront distribution (there doesn't appear to be a way to disable the automatic mitigation for a specific event).

## Fixing a service that can't validate reply-to email address
Sometimes the service is having trouble getting the reply-to email address to validate properly because of delays to delivery receipts. As a platform admin you can add the reply-to email address for the service, the validation step will be skipped.

## Deleting a service

We allow users to delete a trial service themselves. The main concern with deleting a live service is billing:

- It's OK to delete a live service as long as they are within their free allowance. Make sure the person making the request is an admin for it.

- Otherwise, advise the service team to just stop using it. They should keep at least two admin team members in case we need to contact them.

Deleting a service doesn't actually affect billing: deleting a service will rename it, archive its templates and prevent the team members from being able to access it. However, if there's a problem with the bill for a service, we want the service to be "intact" in case we need to refer to it.

## Unarchiving a service

We, in rare cases, may want to unarchive a service.

It's normally easier if the user can just create a new service. But they may need old template content, etc. The script is a little nuanced to ensure that templates that were archived during the process are restored, but not those that were manually deleted previously.

You'll need to run a cyber notification, ecs-exec on to a notify-api instance, run the following script from a `flask shell`, and then clear the users, services and templates cache via the platform admin

```python
import datetime
from app import db
from app.models import Service

services_to_restore = [
    '12341234-1234-1234-1234-123412341234',
    ...
]
# the date of notify's bulk archiving process
time = datetime.time(12, 41, 31)
date = datetime.date(2024, 8, 6)
date_of_archive = datetime.datetime.combine(date, time).strftime("%Y-%m-%d-%H:%M:%S")

# ===================================================

for service_id in services_to_restore:
    service = Service.query.get(service_id)
    print(f'Restoring {service_id=} {service.name=}')
    service.active = True
    service.name = service.name.replace(f'_archived_{date_of_archive}_', '')
    service.normalised_service_name = service.normalised_service_name.replace(f'_archived_{date_of_archive}_', '')
    for api_key in service.api_keys:
        if api_key.expiry_date.date() == date_of_archive:
            print(f'Unexpiring {api_key.id=}')
            api_key.expiry_date = None
    for template in service.templates:
        if template.archived and template.updated_at.date() == date_of_archive:
            print(f'Unarchiving {template.id=}')
            template.archived = False
    print('===')
db.session.commit()
print('dont forget to clear the cache!')
```

## Provider 5xx vs 2xx stats

We need to fetch quarterly stats on our SMS provider's HTTP status responses. 

* Log in to production AWS
* Navigate to [Cloudwatch > Logs > Insights](https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights)
* Click on the queries tab on the right
* Choose "SMS provider request success and failure".
* Set the date range to the desired range and click run.
* Clear service and template cache from platform admin

Note: after April 2024, we can remove the old log groups from the search query

You'll then need to work out a percentage for each provider value by dividing `(num successes / (num successes + num failures)) * 100`. 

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

## Performance/Availability Stats Summary

Every ~fortnight Caley needs single number summaries for two values:

#### Platform Availability

For this we need to get the X% of requests successfully processed.

You'll need to log in to production AWS (read-only access, no security notification needed) (`gds aws notify-prod -l`).

Head to the saved queries in Athena https://eu-west-1.console.aws.amazon.com/athena/home?region=eu-west-1#/query-editor/saved-queries and on the right, change the `Workgroup` to athena. This will save results to the `arn:aws:s3:::production-athena-results-b6quix0t` automatically. 

Then click on the `cloudfront_notify_api_availability_stats_for_fy_to_date` query.

On the left ensure the `Database` is set to `athena_results_database` and the `cloudfront_api` table exists.

Double check the date in the query matches the start of this financial year, and click run to get the percentage of successful HTTP requests to Notify API.

#### Processing Performance

For this we need to retrieve Y% of messages being sent within 10 seconds of request

log in to the production notify-db

```sql
SELECT
sum(messages_within_10_secs)::float / sum(messages_total)::float * 100.0
FROM ft_processing_time 
WHERE bst_date >= '<some date>';
```

## Product group metrics

Product group will ask for usage, performance and availability metrics on a monthly basis (5 sets of data).  

**NB - the query below returns sms messages and not sms frags, and the total notifications also counts sms messages vs frags. We need to use frags for the reporting, so the query needs to be amended**

We need to provide:

#### 1. No longer needed - Total number of notifications sent in a month

This is now collected from a platform admin report

#### 2. No longer needed - Total number of notifications sent in a month broken down by notification type

This is now collected from a platform admin report

#### 3. Pingdom availability

> [!IMPORTANT]
> In July 2026 it was found that the pingdom subscription has expired.  P&S business ops are investigating.  In the mean time go to the [Grafana slos-and-error-budgets](https://grafana.notifications.service.gov.uk/d/slos/slos-and-error-budgets) dashboard, set the correct interval, and supply the admin availability SLI, and api-web availability SLI.  These do not measure quite the same thing, but can be used while pingdom is unavailable.

> [!NOTE]
> Old pingdom instructions to be used when pingdom is fixed.

Login to [pingdom](https://www.pingdom.com) using the credentials in the credentials store:

``` 
notify-pass credentials/pingdom/username
notify-pass credentials/pingdom/password 
```

Click `uptime` to open the uptime page.  From the filters at the top of the page, choose a custom date range.  Choose the month that we need data for in the date picker.  Scroll to the bottom of the list of uptime checks (you will need to click the `display more` button.  Record the uptime percentages for:

* Notify API
* Notify: Admin check

#### 4. API requests processed successfully

Go to the [Grafana slos-and-error-budgets](https://grafana.notifications.service.gov.uk/d/slos/slos-and-error-budgets) dashboard, set the correct interval, and supply the api-web availability SLI.

#### 5. Processing performance

Go to the [Grafana slos-and-error-budgets](https://grafana.notifications.service.gov.uk/d/slos/slos-and-error-budgets) dashboard, set the correct interval, and supply the notification-sending Handoff Latency < 10s less than 10s value.

## DWP Monthly Reports

Once per month, we have a meeting with DWP. The product team need two reports for their slide deck. Both of these reports are focused on the [DWP Notifications Product - PROD](https://www.notifications.service.gov.uk/services/0cc696c6-b792-409d-99e9-64232f461b0f) service.

### Delivery report

This is an adaption of a [more generic query](https://github.com/alphagov/notifications-manuals/wiki/Useful-queries#for-an-organisation-show--delivery-times-for-sms-by-day-for-the-previous-month-by-buckets) to give us the time buckets for how long it took to deliver notifications.

Please note that this is a slow query, and you may suffer timeouts when [guardrail statement timeouts](https://github.com/alphagov/notifications-manuals/wiki/Databases-(PostgreSQL)#guardrails-before-querying-the-database) are applied to your PSQL connection.  Therefore you may wish to run this query on a smaller window of time (try weekly) and then manually aggregate the data together.

```sql

WITH notif_timings AS (
    SELECT
        EXTRACT(EPOCH FROM n.updated_at) - EXTRACT(EPOCH FROM n.created_at) AS "duration"
    FROM notification_history AS n
    WHERE
        service_id = '0cc696c6-b792-409d-99e9-64232f461b0f'
        AND key_type = 'normal'
        AND notification_type = 'sms'
        AND n.created_at >= date_trunc('month', NOW() - interval '1 month')::date  /* First day of last month */
        AND n.created_at < date_trunc('month', NOW())::date  /* First day of this month */
        AND notification_status = 'delivered'
)
SELECT
    COUNT(*) FILTER(WHERE duration < 60) AS "< 60 seconds (#)",
    ROUND(((COUNT(*) FILTER(WHERE duration < 60)) / COUNT(*)::float * 100)::numeric, 2) AS "< 60 seconds (%)",
    COUNT(*) FILTER(WHERE duration >= 60 AND duration < 300) AS "1 - 5 minutes (#)",
    ROUND(((COUNT(*) FILTER(WHERE duration >= 60 AND duration < 300)) / COUNT(*)::float * 100)::numeric, 2) AS "1 - 5 minutes (%)",
    COUNT(*) FILTER(WHERE duration >= 300 AND duration < 600) AS "5 - 10 minutes (#)",
    ROUND(((COUNT(*) FILTER(WHERE duration >= 300 AND duration < 600)) / COUNT(*)::float * 100)::numeric, 2) AS "5 - 10 minutes (%)",
    COUNT(*) FILTER(WHERE duration >= 600 AND duration < 1800) AS "10 - 30 minutes (#)",
    ROUND(((COUNT(*) FILTER(WHERE duration >= 600 AND duration < 1800)) / COUNT(*)::float * 100)::numeric, 2) AS "10 - 30 minutes (%)",
    COUNT(*) FILTER(WHERE duration >= 1800) AS "30 minutes plus (#)",
    ROUND(((COUNT(*) FILTER(WHERE duration >= 1800)) / COUNT(*)::float * 100)::numeric, 2) AS "30 minutes plus (%)"
FROM notif_timings;
```

If you also need the month before, change:

```sql
        AND n.created_at >= date_trunc('month', NOW() - interval '1 month')::date  /* First day of last month */
        AND n.created_at < date_trunc('month', NOW())::date  /* First day of this month */
```

...to:

```sql
        AND n.created_at >= date_trunc('month', NOW() - interval '2 months')::date  /* First day of month before the last month */
        AND n.created_at < date_trunc('month', NOW() - interval '1 month')::date  /* First day of the last month */
```

If you also need the month before that, change it to:


```sql
        AND n.created_at >= date_trunc('month', NOW() - interval '3 months')::date  /* First day of month before the month before the last month */
        AND n.created_at < date_trunc('month', NOW() - interval '2 month')::date  /* First day of month before the last month */
```

### Notification Status Summary

Here's a list of the notification statuses, their counts sent in the previous calendar month, and the percentage that each status represents

```sql

SELECT 
sum(notification_count) as "Count Sent",
sum(case when (notification_status = 'delivered') then notification_count else 0 end) as "Count delivered",
sum(case when (notification_status = 'technical-failure') then notification_count else 0 end) as "Count technical-failure",
sum(case when (notification_status = 'temporary-failure') then notification_count else 0 end) as "Count temporary-failure",
sum(case when (notification_status = 'permanent-failure') then notification_count else 0 end) as "Count permanent-failure",
sum(case when (notification_status = 'sent') then notification_count else 0 end) as "Count sent internationally"
FROM ft_notification_status
WHERE service_id = '0cc696c6-b792-409d-99e9-64232f461b0f'
AND bst_date >= date_trunc('month', NOW() - interval '1 month')::date  /* First day of last month */
AND bst_date < date_trunc('month', NOW())::date  /* First day of this month */
UNION
SELECT 
100 as "Count Sent",
round(sum(case when (notification_status = 'delivered') then notification_count else 0 end)::numeric / sum(notification_count)::numeric * 100.0, 1) as "Count delivered",
round(sum(case when (notification_status = 'technical-failure') then notification_count else 0 end)::numeric / sum(notification_count)::numeric * 100.0, 1) as "Count technical-failure",
round(sum(case when (notification_status = 'temporary-failure') then notification_count else 0 end)::numeric / sum(notification_count)::numeric * 100.0, 1) as "Count temporary-failure",
round(sum(case when (notification_status = 'permanent-failure') then notification_count else 0 end)::numeric / sum(notification_count)::numeric * 100.0, 1) as "Count permanent-failure",
round(sum(case when (notification_status = 'sent') then notification_count else 0 end)::numeric / sum(notification_count)::numeric * 100.0, 1) as "Count sent internationally"
FROM ft_notification_status
WHERE service_id = '0cc696c6-b792-409d-99e9-64232f461b0f'
AND bst_date >= date_trunc('month', date_trunc('month', NOW())::date - interval '1 day')::date  /* First day of last month */
AND bst_date < date_trunc('month', NOW())::date  /* First day of this month */
ORDER BY 1 desc
```

If you need the month before, change both uses of these lines:

```sql
AND bst_date >= date_trunc('month', date_trunc('month', NOW())::date - interval '1 day')::date  /* First day of last month */
AND bst_date < date_trunc('month', NOW())::date  /* First day of this month */
```

...to:

```sql
AND bst_date >= date_trunc('month', NOW() - interval '2 months')::date  /* First day of month before the last month */
AND bst_date < date_trunc('month', NOW() - interval '1 month')::date  /* First day of the last month */
```

If you also need the month before that, change it to:

```sql
AND bst_date >= date_trunc('month', NOW() - interval '3 months')::date  /* First day of month before the month before the last month */
AND bst_date < date_trunc('month', NOW() - interval '2 months')::date  /* First day of month before the last month */
```

## Get a notifications CSV report for a service

Query to extract notification data for a specific service into a CSV file. The process includes handling multiple runs by appending data to the same file and using the last created_at timestamp from each run to avoid duplicate rows.

**Before we start the process it might be useful to run a count of all notifications available for the service so you know how many rows are expected**
```
SELECT COUNT(*) FROM notifications where service_id = 'your-service-id'
```

**1. Set Parameters for the Query**
Before running the query, you must set the following parameters:

* :service_id: Replace this placeholder with the actual service_id for the service you are querying
* :notification_type: Define which notification types you are interested in ('sms', 'email', 'letter'). You can include multiple types.
* :start_time: Replace this with the earliest data you want to return from your query. 
```
WHERE n.service_id = 'your-service-id'
AND n.notification_type IN ('sms', 'email')
AND n.created_at >= '2024-08-24 00:00:00'
```

**2. First Run: Export Data and Write CSV with Headers**
Please note this query must be run with the pgcli tool, not psql.

In the first query run, you will generate the CSV file with the column headers included. This will export up to 250K rows, at a time. At this moment we have this limitation because when we try to retrieve higher numbers, our application is affected.

```
\copy (
    SELECT
        n.to AS "Recipient",                          -- Recipient
        n.client_reference AS "Reference",            -- Reference
        t.name AS "Template",                         -- Template
        n.notification_type AS "Type",                -- Type
        u.name AS "Sent by",                          -- Sent by (Created by name)
        u.email_address AS "Sent by email",           -- Sent by email (Created by email)
        j.original_file_name AS "Job",                -- Job (Job original file name)
        CASE
            WHEN n.notification_type = 'email' THEN
                CASE n.notification_status
                    WHEN 'failed' THEN 'Failed'
                    WHEN 'technical-failure' THEN 'Technical failure'
                    WHEN 'temporary-failure' THEN 'Inbox not accepting messages right now'
                    WHEN 'permanent-failure' THEN 'Email address doesn’t exist'
                    WHEN 'delivered' THEN 'Delivered'
                    WHEN 'sending' THEN 'Sending'
                    ELSE n.notification_status
                END
            WHEN n.notification_type = 'sms' THEN
                CASE n.notification_status
                    WHEN 'failed' THEN 'Failed'
                    WHEN 'technical-failure' THEN 'Technical failure'
                    WHEN 'temporary-failure' THEN 'Phone not accepting messages right now'
                    WHEN 'permanent-failure' THEN 'Phone number doesn’t exist'
                    WHEN 'delivered' THEN 'Delivered'
                    WHEN 'sending' THEN 'Sending'
                    ELSE n.notification_status
                END
            WHEN n.notification_type = 'letter' THEN
                CASE n.notification_status
                    WHEN 'technical-failure' THEN 'Technical failure'
                    WHEN 'permanent-failure' THEN 'Permanent failure'
                    WHEN 'sending' THEN 'Accepted'
                    WHEN 'created' THEN 'Accepted'
                    WHEN 'delivered' THEN 'Received'
                    ELSE n.notification_status
                END
            ELSE n.notification_status
        END AS "Status",                              -- Status
        n.created_at AS "Time",                       -- Time (Created at)
        a.name AS "API key name"                      -- API key name
    FROM notifications n
    LEFT JOIN templates_history t ON n.template_id = t.id AND n.template_version = t.version
    LEFT JOIN users u ON n.created_by_id = u.id
    LEFT JOIN jobs j ON n.job_id = j.id
    LEFT JOIN api_keys a ON n.api_key_id = a.id
    WHERE n.service_id = :service_id
        -- Filter by notification_type
        AND n.notification_type IN (:notification_type)
        AND n.created_at >= :start_timestamp
    ORDER BY n.created_at ASC -- Sorting by time so we can keep adding date manually
    LIMIT 250000  -- Limit to 250k rows for each batch
) TO '~/Downloads/batch_report.csv' DELIMITER ',' CSV HEADER;
```

* Output: This will generate a CSV file (batch_report.csv) in the ~/Downloads/ folder, complete with headers.

**3. After First Run:**

**3. 1. Use the Last created_at Value**

Once the first query run completes:

3. 1.1.  Open the CSV File:
* * Open the CSV file generated in the first run and navigate to the last row.
* * Find the Time (Created at) column and copy the value of the last created_at timestamp (e.g., '2024-09-01 12:34:56').

3. 1.2.  Modify the Query for the Next Run:
* * In subsequent runs, update the n.created_at timestamp in the following line in the WHERE clause:

```
AND n.created_at > '2024-09-01 12:34:56'  -- Replace with the actual last created_at value of the last row from the previous run
```

**3. 2.  Export Data Without Headers for Subsequent Runs**
For subsequent query runs, remove the CSV HEADER option to append the new rows to the same CSV file.

From: 
```
TO '~/Downloads/batch_report.csv' DELIMITER ',' CSV HEADER;
```

To:
```
TO '~/Downloads/temp_batch_report.csv' DELIMITER ',' CSV;
```
* Output: The new rows will overwrite existing ones on temp_batch_report.csv file.

**3. 3.  Append Data to the Existing CSV File Using cat**

After each manual query run, you need to append the data from the temporary file to the main CSV file. Use the following command:

```
cat ~/Downloads/temp_batch_report.csv >> ~/Downloads/batch_report.csv
```

By following these steps, you can extract and append notification data to the same CSV file across multiple runs.

**4. Split and Compress CSV Files into a ZIP**

Use the following script to split and compress large CSV files into multiple smaller parts, ensuring they don't exceed 25 MB, and then compress them into a ZIP file.
The 25MB limit is in place because that's the max file size we can send via email.

```bash
zip -j ~/Downloads/batch_report.zip ~/Downloads/batch_report.csv
```

**5. Delete existing files from your env**
* Don't forget to remove the downloaded reports as these are personal details from users.



## Request to remove ability to receive inbound text messages for a service

When a service no longer wishes to receive text messages we need run some updates in the database and determine if it's okay to reuse the inbound number for another service. The only time it's okay to release the inbound number is if the service is in trial mode and the inbound number has never been used. You can check `inbound_sms` and `inbound_sms_history` to see if any messages for the service have been received. 

The service will need to have at least 1 more text message sender set up for their service for us to turn off receiving text messages. If there is not a suitable alternative already in place, add a text message sender called 'GOVUK', which is the standard default.

### Let the user know of the impact

Ask the user again to confirm that they actually want to do it and highlight the impact that it will have with something like:
 
> Just to highlight that turning off receiving text messages for your service will mean that any of your users who send a text message to that number will not get an error and may not realise that you have not received it.
> 
> Please could you confirm that you'd like us to go ahead with turning off receiving text messages for your service?

### Query to remove the ability to receive text messages
It is now possible to remove an inbound number from a service by switching off the 'receive text messages' setting in the setting panel in the admin portal. Simply disable the setting for a given service, and follow the on screen workflow to archive the inbound number. There is no longer a need to edit the database directly.

## MMG and Firetext Staging Limits

We have sms limits in place in Staging currently set to 5000 sms messages per month each. This limit is in place to prevent accidentally spending large amounts of money while performing load tests.

If we do hit this limit we should get the following errors:

- MMG: Error 208
- Firetext: 7: Insufficient credit

Unfortunately, as of the time of writing, there is currently no way to increase these limits via the website. A support request must be made.

## Rotate all yearly credentials

TBC but we should put in place a list of credentials that need to be rotated every year and instructions here for how to do it.

## Upload returned letters

On the first of every month we get a list of letter file names that have been returned. We need to upload that list using [returned letters page](https://www.notifications.service.gov.uk/platform-admin/returned-letters). This list is usually in .xlsx format so you will need to convert to .csv before cutting and pasting into the textbox.  

Paste up to 10,000 lines into the text box and submit, repeating as many times as needed for the whole file. 

[API will process the references in batches on 5K](https://github.com/alphagov/notifications-api/blob/6495b192a60a2a1757391770d69b518c2a5584c6/app/letters/rest.py#L13). You can check [Kibana](https://kibana.logit.io/s/9423a789-282c-4113-908d-0be3b1bc9d1d/app/kibana#/discover?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-4h,mode:quick,to:now))&_a=(columns:!(message,access.response_code),index:'logstash-*',interval:auto,query:(query_string:(query:'%22process-returned-letters-list%22%20AND%20took')),sort:!('@timestamp',desc))) to see if all the tasks processed as expected.


## Search events table

If a user questions why something happened, for instance why am I no longer on a service. You can search the events table using a query like below.

```sql
select data, data ->> 'user_id' from events where event_type = 'remove_user_from_service' and data ->> 'user_id' = '7e230e3d-0f42-4594-9fd2-98cecd978058' order by created_at desc;
```

The data field in the events table is json, you can search the json for a specific attribute like user_id by using that syntax above. 

### What events to do we have?

Other than looking in the code for the events we save you can query for distinct event_types

```sql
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


# Update agreement for organisation

If you need to update who signed an agreement for an organisation, you will have to run an update query on the organisation table. 

The query will look something like:

```sql
UPDATE organisation 
SET
agreement_signed_at = now(),
agreement_signed_version = '5.2',
agreement_signed_on_behalf_of_email_address = 'email@domain.gov.uk',
agreement_signed_on_behalf_of_name = 'Name Surname',
updated_at = now()
WHERE id = 'that-organisation-uuid';
```

### Things to note:
- `agreement_signed_by_id` can be left blank - it is only needed when the agreement is being accepted by someone using the admin app
- check which agreement version this is for

## Retry: inbound_sms/callback has retried the max number of times for service

We often get these logs in Kibana.

It's OK to ignore them as ultimately it's the service's responsibility to monitor their own systems (but we know many services don't do this). If you have time you can contact the services affected and ask them to look into it.

Note: we recognise that these logs create noise that makes other, genuine errors harder to see. In future we would like to iterate how we handle callback and inbound SMS failures.

## Fixing known functional tests failures

When functional tests fail, the take a screenshot of the last page they saw and caused the failure and upload them to s3 in a `put functional-tests-screenshots` step, where you can also get a URL to it.

### The email has not been validated recently

If the test failed because the test user logged in with an email that has not been recently validated, the solution is to bump that user's `email_access_validated_at` field to a more recent date, or to the future. For example:

```sql
UPDATE users 
    SET email_access_validated_at = '2025-05-05 12:10:00' 
    WHERE email_address = 'notify-tests-preview+example@digital.cabinet-office.gov.uk'
```

## 429s on document-download-api

If we get 429s from the document-download-api it indicates that someone is trying to confirm their email address too many times - probably more than any normal user would. This might suggest ongoing malicious behaviour and should be investigated. Check Kibana to see which URL is being rate-limited and investigate the user-agent/other indicators of where the traffic is coming from. Consider IP blocking that user temporarily, or removing the document if there are indications it's been compromised.

If traffic looks legit, discuss with devs/product around either removing this alert/support entry or increasing the rate limit.

## Blocking access to document download files

If a service needs to block access to a file they've sent out to users, we can add a `blocked` S3 Object Tag to the file with a value of `true`.

If you only have a URL for the affected files, you will need to turn the base64-encoded-uuids back into real UUIDs in order to find the object in S3. The URL for a file on document-download-frontend looks like this:

`https://documents.service.gov.uk/d/<SERVICE_UUID_AS_BASE64>/DOCUMENT_UUID_AS_BASE64>?key=ENCRYPTION_KEY`

To turn the base64 representation back into the UUID so that you can look the object up in S3/build the ARN to block, do the following in a Python shell:

```python
from notifications_utils.base64_uuid import base64_to_uuid

print('service uuid:', base64_to_uuid('SERVICE_UUID_AS_BASE64'))
print('document uuid:', base64_to_uuid('DOCUMENT_UUID_AS_BASE64'))
```

If there's only a few files, log into the AWS console with `gds aws notify-prod-admin -l` (**remember to log a cyber security notification**), navigate to the S3 bucket and find the object, scroll down to tags and click 'Edit', then add a new tag with key `blocked` and value `true`. Save.

The file will be immediately unavailable for download. The document-download-frontend pages may take up to 30 minutes to reflect the file is actually no longer available for download due to caching.

## Uploading new crown and non-crown agreements

You will need to have admin access to AWS to do upload new copies of the agreements so make sure you have someone else to do [the two eye process for production access](Production-access) with.

Get the new copies of the document and check they are:
- the right versions
- dated correctly

For confidence, you might want to upload them to preview first (so the notify.works-mou bucket) and check https://www.notify.works/agreement/crown.pdf and https://www.notify.works/agreement/non-crown.pdf.

When you're ready:
1. sign into the production AWS console
2. upload both copies of the agreement to the `notifications.service.gov.uk-mou` bucket
3. check https://www.notifications.service.gov.uk/agreement/crown.pdf and https://www.notifications.service.gov.uk/agreement/non-crown.pdf to make sure they download the expected agreements

## Get data for an email that contains a bullet point list of services

Sometimes you want to send an email that says

```
You are part of the following services:

* service 1
* service 2
* service 3
```

where the number of services may change for every user.

The best way to do this is to create a template like

```
You are part of the following services:

((service_name))
```

and provide it a CSV of data in the following format

```
email_address, service_name, service_name, service_name
email@email.com, service 1, service 2, service, 3
email2@email.com, service 4,,
```

To get data from our database in that format is a two step process.

Firstly, get your data so that you have a new row for every service that a user belongs to, for example

```sql
select users.email_address, services.name
from users
join user_to_service on users.id = user_to_service.user_id
join services on user_to_service.service_id = services.id
where services.active = True
and users.state = 'active'
order by 1, 2;
```

returns something like

```
email_address, name
email@email.com, service1 
email@email.com, service2
email@email.com, service3
email2@email.com, service 4  
```

Secondly, put the data into Google Sheets. You can then transpose the data in a new sheet using:

* Set cell B1 to `=UNIQUE((rawdata!A2:A1000))`
* Set cell B2 to `=TRANSPOSE(QUERY(rawdata!$A$2:$B$1000, "select B where A='"&A2&"'"))`

This will put it into the final format for you to upload to Notify.

## Rotating local/tools DVLA API credentials

We have a set of credentials for the DVLA API for letter printing that we use for our local accounts. These are made up of an API key and a password. The password needs to be rotated every 90 days and the API key every year.

We will get an email from the DVLA API when the password is 2 weeks away from expiring. When that happens, a developer needs to open a local notify API shell and run:

```python
from app import dvla_client
dvla_client.rotate_password()
dvla_client.rotate_api_key()
```

These tasks are automatically scheduled and run for our deployed environments, so those are self-healing.

## Slow SMS delivery

If you have got here from a Sentry alert flagging slow SMS delivery (over 10% of text messages sent in the last 15 minutes have taken over 5 minutes to deliver), then take a look at grafana: [https://grafana.notifications.service.gov.uk](https://grafana.notifications.service.gov.uk/d/icjsQ-MWk2/notify-summary?var-sample_rate=1m&orgId=1&from=now-5m&to=now&timezone=Europe%2FLondon)

View the Slow SMS delivery graphs and see if the issue is persisting, and/or seems to be getting worse. Monitor and take action as needed. This may mean raising issues with one or both of our text message providers for them to investigate, or flagging on our public statuspage so that our users can be proactively made aware of the issue.

## Look at senderID history
Attach to the database in question and run the following query
```
select * from service_sms_senders where service_id='$SERVICE_ID';
```

## How to delete files sent to users

1. Get explicit permissions from the service that they are happy with the file being deleted. Inform them that Notify host the file and them deleting or updating their affected template will not prevent the file being accessed.

2. Query to see how many files were sent. Each notification produces a separate document download link.
Depending on how long ago the notifications were sent you may have to query `notificatons_history` or `notifications`

```sql
SELECT count(*) FROM notification_history
WHERE service_id = 'ae8c0a51-7c61-40f5-b748-3ae6427a9901'
   AND template_id = 'b7173dc2-cfac-4cd9-883d-7692fb80743b'
   AND template_version = 5
LIMIT 10000; # Safeguard
```


Depending on whether this service has **only** sent these files via its service accidentally you do one of the below. Both are 2 eyes processes.

3a. Delete all items in that service's directory.

- Assume the admin role for the prod account
- Go to S3 > `document-download-ie` bucket
- search in that bucket for the service ID 
- Check the number of files in the bucket matches the count from the above query
- If it does, then you can delete the whole bucket.

3b. Delete only the affected files.,
Work is currently in-progress to make this easier, so this space is intentionally left blank for now.


## How to GET email addresses of end users who clicked on the secure link

Note: This will not work if we are outside the services data retention period and is much more fiddly if we are outside logit’s retention period.

1. Get the personalisation field for all notifications for all jobs that sent the file
```sql
\copy (SELECT _personalisation FROM notifications WHERE job_id IN (<TUPLE OF JOB IDs>)) TO '~/Downloads/personalisation.csv';
```

2. 64-encode the service_id and query logit for `GET` requests to the `download_document` endpoint in `document_download_frontend` for the path.

B64 encoding the service id:
```python
from notifications_utils.base64_uuid import uuid_to_base64
print(uuid_to_base64(<service id>))
<base 64 encoded service id>
```

3. Querying logit for the path:

<img src="images/support-runbook-logit-query-path.png" width="400"/>

Use the base64 encoded service id as a query string (using opensearch dashboards query language) and filter by `method:GET, status:200, endpoint: main.docwnload_document`. Then just select the path field.

Save this query and then download as a csv using the reporting tab (you can’t download until you save the query). Save it as something helpful like “list of paths”.

Check the downloaded csv just contains lines of the form `/d/<b64 encoded service id>/<b64 encoded file id>/download`.


4. Navigate to the version of the template with the file and get the filename (this corresponds to the placeholder name and we will need this later)

<img src="images/support-runbook-get-filename.png" width="400"/>

In this case the placeholder key name will be “added.jpg”.

5. Run this python script:

```python
from itsdangerous import URLSafeSerializer
accessed_files_file_ids = []
with open("<path to file we downloaded from logit containing paths>", "r") as f:
	accessed_files = f.readlines()
for file in accessed_files:
	try:
		accessed_files_file_ids += [file.split("/")[3]]
	except:
		print(f"index error on line {file}")
list_of_email_addressed = []
with open("<path to file containing personalisation we got from postgres>, "r") as f:
	serializer = URLSafeSerializer("secret key", "auth")
for line in f:
		_, personalisation = serializer.loads_unsafe(line)
		for id in accessed_files_file_id:
			if id in personalisation['<file name>']:
				list_of_email_addresses += [personalisation['emailaddress']]
```

The var list_of_email_addresses is as implied, a list of email addresses. You can either print it out or save it to a file
