## Introduction
Protected sender ids is the concept of having some sender IDs that should be restricted to only be associated with certain services and could be used maliciously. It is also called Trusted Brands. BT maintains a list that extra protections are put in place for that we use to populate our list of protected sender ids. It has government and non-government sender IDs, we parse this spreadsheet and put the non-governmental sender IDs in a table that we put extra protections around.

## Database Population Method

*To be determined* we will get excel spreadsheet in some fashion. It should be uploaded to google drive and saved to `GOV.UK Notify/Operations Team/Protected Sender IDs`. Then export and download this as a csv. There is a [script in api](https://github.com/alphagov/notifications-api/blob/main/scripts/process_sender_names.sh). When you 

``` cat $CSV_DOWNLOADED_FROM_BT | python process_sender_names.py  ```

You will get a set of inserts. Give this list a once over to make sure there are no sender ids used by government (this would indicate a breaking change between the script and the data).
If you are happy with the list run the Insert in preview, staging in production using [write access](https://github.com/alphagov/notifications-manuals/wiki/Postgres-databases#write-access) wrapped in BEGIN and COMMIT commands. It should be idempotent, that is it can be run multiple times with out erroring. 

This assumes that the list is always increasing, which might not always be true. It is left as an exercise for the reader to figure out what to do if the list shrinks.

## Protections

When a sender id is added to the database, we prevent our services from setting their sender id to it in the validation stage of the admin app. We also raise a zendesk ticket as we suspect that their might be malicious activity on the account.