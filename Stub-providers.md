# Stub providers

The Dev, preview, staging and prod instanced of Notify are configured to make calls to Notify SMS providers for sending SMS, and AWS Simple Email Service (SES) for sending emails.

In some circumstances it may be desirable to configure a dev environment not to send live SMS or email notifications.  The Notify [provider stubs](https://github.com/alphagov/notifications-sms-provider-stub/), are GO applications that mimic the API endpoints used by SES and our SMS providers, and provide valid responses.  When enabled, Notify can be used with live API keys (and users can also use the admin interface) to send notifications, which will be sent to the provider stub and never delivered.

This is useful when debugging issue and completing performance tests.

The [Load testing](https://github.com/alphagov/notifications-manuals/wiki/Load-tests) document has detailed instructions about how to enable the provider stubs and other settings needed for performance testing on the staging environment.  

This document has short instructions on how to enable the provider stubs in dev environments.

### Setup your testing orgs
As mentioned above, the provider stubs mimic the supplier API endpoints for SMS and emails.  Once enabled, the Notify instance you are testing will no longer be able to send emails or SMS to external recipients, and therefore you are unable to set up new users or sign in to the admin interface using a SMS or Email based 2FA code.  

This means it is important to fully configure the test environment before enabling the stub-providers. Log in to the platform and set up the required test organisation, user, template, and API key required for the test.  It is also recommended to have platform admin rights, and configure your yubikey as a second factor (so you can use this to log in to the admin app during a test if needed).  More information can be found in the [joiners process](https://github.com/alphagov/notifications-manuals/wiki/Joiners-Process#govuk-notify-services-and-platform-admin) on how to do this.

## Enable the provider stubs
To enable to provider stubs, create a new branch from the [notifications-aws](https://github.com/alphagov/notifications-aws) repo.  Edit the terraform/notify-apps/tfvars/dev-[env].tfvars file.  Towards the bottom of the file there is a section with load test setting:

```
### LOAD TESTING SETTINGS
stubs_enabled          = false
sentry_traces_disabled = false
stubs_deployed         = false
### END LOAD TESTING SETTINGS
```

Set all three settings to true.  Push the branch to github and then follow the [Controlling inputs to the deploy-notify pipeline](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment#controlling-inputs-to-the-deploy-notify-pipeline) instructions to deploy the notifications-aws change to the dev environment.

This change updates the provider API URLS to point to the provider stubs, rather than to our supplier's APIs.

## Check the stubs are working
Before running any tests, check the provider stubs are working correctly.  I recommend using the Notify admin interface to send a SMS and email to yourself.  You should see these messages marked as delivered, but no SMS or email is delivered.

You can also check the log output of the ECS provider stubs task.  To do this, login to the AWS console for the dev environment using the GDS AWS tool, and navigate to the ECS service.
