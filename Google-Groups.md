# [notify-dvla@](https://groups.google.com/a/digital.cabinet-office.gov.uk/g/notify-dvla)

This group is used for sending automated messages to DVLA. Using a group means we avoid hard-coding lists of emails elsewhere.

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