Our status page is found at https://status.notifications.service.gov.uk/.

## Log in

To log in use https://manage.statuspage.io/login. 

Try logging in using Google Auth. If that doesn't work (because we don't have enough seats in our StatusPage account to give everyone their own account), use the shared account found in the creds store:

```
notify-pass credentials/statuspage/username
notify-pass credentials/statuspage/password
```

## What to write

We like to include a link to our support form at the bottom of updates:

```If you have any questions or feedback for us, please use our support form at https://www.notifications.service.gov.uk/support.```

## When to send notifications

Statuspage will send a notification to all subscribers of our statuspage by default every time you create or update an incident.

<img width="950" alt="image" src="https://user-images.githubusercontent.com/7228605/199080527-ce14bb2c-41e6-4bba-93a4-54eb203adb60.png">

You must send notifications when you create an incident.

You do not have to send notifications when updating an incident. It is for you to decide whether everyone needs updating. It is not sensible to send notifications for an update that says we are continuing to investigate.



