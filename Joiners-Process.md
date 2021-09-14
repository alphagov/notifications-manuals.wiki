# Joiners process

These steps need to be done after the new starter has a gov email address. Not all of these steps are relevant to all roles, so consider whether each one is needed.

## Confirm security clearance

If the joiner does not have security clearance, then do not follow the below steps and instead ask for help to figure out what they should and shouldn't be given access to (we haven't had this situation happen in a long time so that is why we don't know the answers yet).

## Create Pivotal ticket to track these tasks

Make a pivotal 'joiners ticket' with a task list for each of the steps below so you don't forget anything and it's clear to the rest of the team what has been completed and what has not.

## Google groups

You can find a list of our google groups by searching for 'notify' on https://groups.google.com/my-groups. From there, one of Becca, Leo and David are able to add them to each relevant group.

## Google Drive

Add them to [our shared GOV.UK Notify folder](https://drive.google.com/drive/folders/0B4LzWFFIubCTZVJLUjdWckswc00). Click on the folder name, then "Share", and then start typing their email.

## Slack channels

Add the new joiner to Notify slack channels, and the x-gov slack channel. It may also be useful for them to join the Unboxed Slack channel. If so, you will need to ask someone from Unboxed to invite them.

## Trello

We have a team workspace for Trello. Any team member should be able to invite you at https://trello.com/gds_govuk_notify/members

## Yubikey

They need to get a Yubikey to use as an hardware token. Instructions on how to get a yubikey, how to use it and when to use it are found in the [Yubikeys section of this team manual](Yubikeys).

## Github teams

Even those not contributing code will need a Github account.

You'll first need a github owner to add them to the organisation. Contact an org owner ([see list of org owners](https://github.com/orgs/alphagov/people?query=role%3Aowner)). David and Becca are on this list.

You'll then need to add them to all relevant [Notify github teams](https://github.com/orgs/alphagov/teams?query=notify):

- `notify-wiki-editors` - if they should not contribute code but should be able to edit the team wiki
- `notify` - if they should contribute code
- `notify-deployers` - if they should deploy code

Depending on their role, they may also need to be added to `notify-infra-deployers`. This enables them to edit deployment pipelines and merge PRs on certain restricted repos, such as [notifications-broadcasts-infra](https://github.com/alphagov/notifications-broadcasts-infra).

This can be done by David, Becca and Leo.

## Commit signing

If the user is expected to contribute to certain repos, such as [notifications-broadcasts-infra](https://github.com/alphagov/notifications-broadcasts-infra), they will need to start signing their commits with a GPG key.

See [here](https://github.com/alphagov/notifications-manuals/wiki/GPG-Keys) for instructions on generating new GPG keys. Once they have generated their key, they will need to [add it to their GitHub account](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-gpg-key-to-your-github-account), using the following commands to export the public key:

```
# get the key fingerprint
gpg -K

# print the public key
gpg --armor --export <fingerprint>
```

## VPN

The new user will have to set up their VPN. https://sites.google.com/a/digital.cabinet-office.gov.uk/gds/working-at-the-white-chapel-building/it-the-white-chapel-building/how-to/gds-vpn.

## PaaS access

Ask David, Becca or Leo to add the user account. They'll need to go to https://admin.cloud.service.gov.uk/organisations/55b1eb7d-e4c5-4359-9466-dd3ca5b0e457/users and add the user from there.

When they have accepted their invitation, they need to log in to https://www.cloud.service.gov.uk/ and activate Google Single Sign On so they have to use their Google account which uses MFA.

## Grafana

We give access to everyone in the team. David should be able to invite new people.

Invite the user by adding them here: https://grafana-paas.cloudapps.digital/org/users/invite. You'll see an SMTP error message, however, they'll now be able to sign in to grafana using their google account.

## AWS access

Instructions found in the [AWS accounts section of this team manual](aws-accounts)

## Ansible / SSH access to EC2 instances

You'll need to add their SSH key to https://github.com/alphagov/notifications-aws/tree/master/ansible/files/ssh_keys, 
and then create a user account for them here: https://github.com/alphagov/notifications-aws/blob/master/ansible/inventory/group_vars/all/main.yml
([details in this commit](https://github.com/alphagov/notifications-aws/commit/6223ccd2813faaf14698684b1912d9f5f96e7b87#diff-e6dea753310ded2c91bd18060943c9aa08184269d640224329f8867cc9896d8f)).

You'll then need to redeploy jobs in Ansible pipelines on all environments (bastion, ftp server, paas proxy and egress proxy).

Test it works by asking them to SSH into the "bastion" jumpboxes ([instructions are here](https://github.com/alphagov/notifications-manuals/wiki/Support-Runbook#ssh-into-one-of-our-ec2-instances)).

## Platform admin

Invite them to the "GOV.UK Notify" service in each environment, they don't need any permissions. Accepting the invite will give them access to the WebAuthn feature, so they can register their Yubikey.

When they register their Yubikey, their login method should automatically change to `webauthn_auth`. Ask them to log out and log in again to check that this has been set up successfully.

Once they've registered their Yubikey and checked they can log in with it, you can promote them to a Platform Admin. To do this, you should log in to the database with read_only turned off, and run:

```sql
# check they are using a security key
select auth_type from users where email_address = 'firstname.lastname@digital.cabinet-office.gov.uk';

update users set platform_admin = true where email_address = 'firstname.lastname@digital.cabinet-office.gov.uk';
```

You will then need to clear the user Redis cache for this to take effect - https://www.notifications.service.gov.uk/platform-admin/clear-cache.

You may want to do this for them on Preview and Staging as well.

## Pivotal

Ask Becca, David, Leo, Chris Hill-Scott, Pete or Caley to add them here: https://www.pivotaltracker.com/projects/1443052/memberships

## Logit

Non-developers shouldn't need this.

Ask David to do it. They should sign in by typing their email, not using the google SSO option.

## Credentials

Make sure they create and upload a GPG key following the instructions at https://github.com/alphagov/notifications-credentials/blob/master/README.md. 

Then get their GPG ID (by asking them to run `gpg -K`) and add to https://github.com/alphagov/notifications-credentials/blob/master/.gpg-id.

## Zendesk

Add new joiner to Zendesk. Create a Zendesk ticket with your request and assign to 2nd/3rd Line Zendesk Administration.
Include new joiner's full email and what Zendesk groups they need to be added to.

## Pagerduty (optional)

We have limited seats on Pagerduty. Pagerduty accounts are managed centrally by GDS. Generally as a new joiner you won't need an account for Pagerduty. After a while of being on the team you may end up being asked to get an account as part of helping support Notify.

## StatusPage (optional)

We have limited seats (currently 10) on our StatusPage. Historically, we use StatusPage to:

- Tell people about a technical incident with Notify. If the new joiner is likely to be a comms lead on future incidents, then they'll need access (or someone else will have to update StatusPage on their behalf).
- Tell people about issues with our providers, such as delays with sending letters. If the new joiner is going to be liaising with our providers, they'll need access - often this falls to developers on support.

## Google Analytics (optional)

...

## Splunk (optional)

We are currently trying to avoid using Splunk or requiring access to it as we already have several logging tools. If you do want access then speak to David.

## Twilio

You don't need to be added to our Twilio account. We use a shared account for it generally instead.

## SMS registry

...

## Let new developer know everything is set up for them

Make sure they know everything is set up and they know how to and have checked that they can access each of the above. This is also a good time to talk them through how we work as a team (the Tech Lead may also do this). 

Some talking points:

- How the Pivotal board works (stages of a story)
- How standup works (what to do, when to speak)
- What meetings we have and why we have them
- What goes in the backlog and how is it prioritised
- What story to pick up from the backlog
- How to get your PRs reviewed