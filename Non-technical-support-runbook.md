- [Common replies](#common-replies)
- [Deleting a service](#deleting-a-service)
- [Making a service live](#making-a-service-live)
- [Reset MFA](#reset-mfa)
- [Give more permissions to a user](#give-more-permissions-to-a-user)
- [Set up email authentication for a service](#set-up-email-authentication-for-a-service)

## Common replies

See the [Support process overview manual](https://github.com/alphagov/notifications-manuals/wiki/Support-process-overview#zendesk-macros)

## Deleting a service

If a user wishes, we can delete services for them. Checklist:

* Check to see if they have other services. Get them to confirm the exact name of the service they wish to archive if you're worried there might be other similar services.
* Make sure the user raising the ticket is a member of the service, and make sure they have the "manage settings, team and usage" permission.
* Make sure the service hasn't sent any billable messages (for example over its free allowance in SMS, or any letters) that we might need to invoice them for.
* Check if the service has an inbound number associated with it. If there is one, if it hasn't been used as a sms sender 

Once you're happy that this service should be deleted, then you can click the "Delete this service" on the service settings page. This will disable the service from sending, archive all their templates and revoke all their API keys, and rename the service name so it's free for other services to use in the future. It will also stop the service being visible in the users' lists of available services.

Open questions for the team:
* Should we ever delete a service that has historic billable units? (even if we would have already billed them by now)?
* Should we ask for second approval from another service member?
* Should we release any inbound numbers they have, especially if the service was low usage in the end? Do we have a process for this written down?

## Making a service live

TODO: revise and move instructions here

https://docs.google.com/document/d/12zofU5AKerOUDEEKpDFtz7GQETBQ1GH0oT7j42ELMTQ

## Reset MFA

TODO: but essentially, we shouldn't support requests for bypassing MFA if someone has lost access to their second factor. They need a team member to do this for them

## Give more permissions to a user

1. write to team members with permissions to see if they really have quit - if they did, they will either not respond to emails or respond that they indeed changed team or service they work for.

Example email content:

```
Hello,

We are writing because all of you are team members of "XXXX" service on GOV.UK Notify with "Manage settings, team and usage" permission.

If you do get this message, could you confirm if you are still working for this service, or have you moved to another team/service?

We are asking this because apparently there are no active team members with "Manage settings, team and usage" permission left on that service. As a result, another team member, XXXX XXXXX, has asked to be given this permission and for security reasons we need to check if this is right.

If none of you respond within a week, or if it turns out all your email accounts have been closed down and messages go undelivered, we will assume that you all left the service.

Best wishes,
```

2. wait a week
3. if no one replies, then give requested permission to the user

## Set up email authentication for a service

TODO. We have the macro but what other further checks do we need