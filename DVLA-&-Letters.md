General resources:

- [Sharepoint folder with DVLA specs](https://beisgov.sharepoint.com/:f:/r/sites/Govuknotify/Shared%20Documents/General/Letters/Team%20Manual?d=w71e2937273354cc087f1a887a60aa4c1&csf=1&web=1&e=JTC9qr)
- [Template Preview docs](https://github.com/alphagov/notifications-template-preview/tree/main/docs)
- [Template Preview letter incident recovery doc](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Notify%20-%20Operations%20Manual/Template%20preview%20incident%20recovery%20processes.docx?d=w42997ebaf4fa4967bc2692360cfe4ab1&csf=1&web=1&e=7zeXcC)
- [Letter sending - team manual](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Letters/Team%20Manual/Letter%20Team%20Manual.docx?d=wee4e80f6e59b4cdabff9c413bc0300cf&csf=1&web=1&e=Uls8we)

# Overview

Notify Letters are printed and posted by DVLA. We send them fully formed PDFs, and they print them, fold them, put them in envelopes, lick the back of the envelopes, and load them onto royal mail trucks.

We send letters to DVLA via an HTTPS JSON API. We send them in a batch job every evening including weekends and bank holidays.

You can see the DVLA Print API documentation here: https://developer-portal.driver-vehicle-licensing.api.gov.uk/apis/printhub-request-api/printhub-request-api-description.html

# Authentication

We authenticate with the DVLA API via long-lived JWT tokens. We send a username and password to DVLA's auth server, and they respond with a JWT token that lasts for an hour. We then use that JWT token along with an API key when sending requests to their print server.

The password and API keys are rotated every month. This is done automatically via scheduled tasks and should not need any human intervention.

You can see the DVLA Auth API documentation here: https://developer-portal.driver-vehicle-licensing.api.gov.uk/apis/authentication-api/authentication-api-description.html#first-time-setup-and-usage

# Letter timings

Letters are processed by DVLA every working day. They are not printed or processed on weekends or bank holidays.

- 5:30PM - Cutuff for new letters to be sent the next day.
- 5:50PM - Collation process starts. The 20 min delay is to allow for any delays in processing letters created before the cutoff.
- 9:00PM - DVLA start processing 1st class letters.
- 5:30AM (next day) - DVLA process any remaining 1st class letters, as well as all other letters.

A large day of ~150k letters takes about an hour to process (so finishing at ~6:50pm London time)

# Dispatch callback
Once a letter has been printed and moved into their staging area ready to go on a truck, DVLA send a callback to the /notifications/letter/status notify endpoint to the confirm the letter reference, postage, costs etc.  Details of the callback data structure can be found on the [DVLA API Developer Portal here](https://developer-portal.driver-vehicle-licensing.api.gov.uk/apis/printhub-request-api/printhub-request-api-description.html#print-job-status-notification).  A diagram showing the software flow can be found in the [notifications-architecture repo here](https://github.com/alphagov/notifications-architecture/blob/main/doc/diagrams/images/letter_dispatch_receipt.png)

The change to replace SFTP with a callback was made in December 2024.  Details of the change can be found in the [ADR](https://github.com/alphagov/notifications-architecture/blob/main/doc/arch/adr-026-DVLA%20delivery%20receipts%20API.md) in the notifications-architecture repo.

# Automated emails

We use the [notify-dvla@](https://groups.google.com/a/digital.cabinet-office.gov.uk/g/notify-dvla) group to send automated messages to DVLA. Using a group means we avoid hard-coding lists of emails elsewhere.

Notes about how this group is setup:

- Only group members can post, to avoid spammers abusing the group.
   - This is a compromise to support members outside digital.cabinet-office@.
- Replies go to the author, not the group - not all group members receive email.
   - For Zendesk tickets the reply will become internal note and the replier an additional CC on it.
- gov.uk.notify@ is a member so it can send [a daily email about letter volumes](https://github.com/alphagov/notifications-api/blob/770d323274adc305c33b8e85bf0c45b6168145b6/app/celery/letters_pdf_tasks.py#L137).
   - This member doesn't receive group emails as it's a functional account.
- support@zendesk is a member so we can CC this group on [tickets related to letters](https://github.com/alphagov/notifications-api/blob/770d323274adc305c33b8e85bf0c45b6168145b6/app/celery/nightly_tasks.py#L198).
   - This member doesn't receive group emails as this would create new tickets.
- notify@ is a member of the group so the whole team can see what's in it.
   - This member doesn't receive emails to avoid spamming the team with emails.

# Non-prod environments

Locally, there is no link to DVLA.

On staging we connect to their UAT server. We have separate Notify accounts per environment. DVLA do not normally print or process any files we send on staging, but they can manually if we request (For example if we're testing out new PDF functionality).

If the change you want to test is not one that is deployed, you will need to test in `dev-livemail` with the relevant branch deployed there.