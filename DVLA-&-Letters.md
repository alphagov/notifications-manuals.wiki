General resources:

- [Google Drive folder for DVLA](https://drive.google.com/drive/folders/0B4LzWFFIubCTQWcyQ0s0ZHhra1k?resourcekey=0-yupGwLeqGXEpCj4AF-RsTA)
- [Template Preview docs](https://github.com/alphagov/notifications-template-preview/tree/master/docs)

# FTP vs API

Currently we send letters to DVLA via FTP and receive responses the same way. Ideally we would use an API instead. DVLA have confirmed an API exists that could meet our needs, but their may be security barriers to overcome.

See email chain: "Question about processing time"

# Letter timings

- 5:30PM - Cutuff for new letters to be sent the next day.
- 5:50PM - Collation process starts. The 20 min delay is to allow for any delays in processing letters created before the cutoff.
- 9:00PM - DVLA start processing 1st class letters. We collate / send these first, so most should arrive before this time.
- 5:30AM (next day) - DVLA process any remaining 1st class letters, as well as all other letters.

Queries to check performance:

```
# latest 1st class letter (CloudWatch)
fields @timestamp, @message
| sort @timestamp desc
| filter message like "Starting to zip"
| filter message like ".1."
| stats fromMillis(sortsLast(@timestamp)) as last1stClassFTP by bin(1d)

# latest over all letters
fields @timestamp, @message
| sort @timestamp desc
| filter message like "Celery task zip-and-send"
| stats fromMillis(sortsLast(@timestamp)) as lastFTP by bin(1d)
```

Over the last month (December 2021), the latest we've finished processing 1st class letters was 7:20PM, and all letters 7:45PM.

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