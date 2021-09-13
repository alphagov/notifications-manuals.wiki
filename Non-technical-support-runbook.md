- [Reset MFA](#reset-mfa)
- [Give more permissions to a user](#give-more-permissions-to-a-user)
- [Set up email authentication for a service](#set-up-email-authentication-for-a-service)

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