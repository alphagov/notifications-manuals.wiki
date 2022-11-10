* [Log in](#log-in)
* [Guidance for writing incident communications](#guidance-for-writing-incident-communications)
* [When to send notifications](#when-to-send-notifications)


## Log in

Our status page is found at https://status.notifications.service.gov.uk/.

To log in use https://manage.statuspage.io/login. 

Try logging in using Google Auth. If that doesn't work (because we don't have enough seats in our StatusPage account to give everyone their own account), use the shared account found in the creds store:

```
notify-pass credentials/statuspage/username
notify-pass credentials/statuspage/password
```

## Guidance for writing incident communications

When there’s an incident, we need to tell our users:
* what has happened
* what the likely impact is
* what (if anything) they need to do
* when they can expect an update

### How to write

Write in [plain English](https://www.gov.uk/guidance/content-design/writing-for-gov-uk#plain-english). Do not use formal, technical or long words when easy or short ones will do.

Try to communicate one idea per sentence. The average sentence length should be between 15 and 20 words.

Avoid negative contractions like can’t, don’t or won’t – use cannot, do not or will not instead.

Dates should be written in the format Wednesday 30 June 2022. Do not add suffixes to dates (st, nd, rd, th).

Format times according to the [GOV.UK style guide](https://www.gov.uk/guidance/style-guide/a-to-z-of-gov-uk-style#times), for example: 11am, midday, 4:30pm.

For date and time ranges, use ‘to’ instead of a dash or slash in date ranges. For example, from 11:30am to 2:30pm, or from Monday 7 to Wednesday 9 November.

Use ‘for example’ instead of eg.

Follow the [GOV.UK Notify style guide](https://github.com/alphagov/notifications-manuals/wiki/A-to-Z-of-style).

### Incident name

The incident name should describe the problem as simply as possible. 

Example names for our [most severe incidents](https://github.com/alphagov/notifications-manuals/wiki/What-to-do-during-an-incident#severity-of-incidents): 

* GOV.UK Notify is unavailable
* The GOV.UK Notify API is unavailable
* The GOV.UK Notify website is unavailable
* Cannot send emails
* Cannot send text messages
* Cannot send letters
* Cannot tell you if messages are being delivered
* API callbacks are not available
* Cannot receive text messages
* Cannot send files by email
* Recipients cannot download files sent by email
* Emails are delayed
* Text messages are delayed
* Letters are delayed

### Message body

When you report a new incident, use the first line of the message body to provide additional information about the issue.

For example:

* The Notify website and API were unavailable for 6 minutes, from 2:25pm to 2:31pm on Friday 4 November.
* Our print provider is not able to print and post letters.
* Vodafone has an outage of their systems.

Then describe the impact on the user, for example:

* Our text messages are usually delivered in under 1 minute. We currently have an average delivery time of almost 10 minutes.
* There may be a delay in text messages sent to or from Vodafone users.

If we already know that Notify is operating correctly and that the issue is with one of the third parties we depend on, we can say:

> Notify itself is working as normal.

Next tell users what, if anything, they need to do.

For example:
* You will need to try sending your messages again.
* We recommend that you choose first class postage to reduce the chance of delays.

Finally, tell the user when we will provide more information:

> We will update you by midday.

### Sign off
We should try to save our apologies for when an incident is resolved. Or, if it’s a big incident, apologise during later updates when the impact becomes clearer.

For the first message about a new incident, say: 

> Thank you for your patience.
> 
> The GOV.UK Notify team

In later updates we can say:

> Sorry for the inconvenience to you and your users.

## When to send notifications

Statuspage will send a notification to all subscribers of our statuspage by default every time you create or update an incident.

<img width="950" alt="image" src="https://user-images.githubusercontent.com/7228605/199080527-ce14bb2c-41e6-4bba-93a4-54eb203adb60.png">

You must send notifications when you create an incident.

You must send notifications either when the incident moves into monitoring or into resolved. This is so the user knows the incident is finished.

You do not have to send notifications when updating an incident. It is for you to decide whether everyone needs updating. It is not sensible to send notifications for an update that says we are continuing to investigate.
