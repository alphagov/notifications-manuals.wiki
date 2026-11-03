
This page specifies the prep work required to get pentesters access to the areas they require for the ITHC. It is part of this [ITHC template ticket.](https://trello.com/c/zoZbcHMG/123-ithc-template) 


> **_NOTE:_** This page was written before we re worked out Terraform projects, so the *where* for some actions happen may have changed. Please correct this page if that is the case. 

## Pre requisites
- Scoping document agreed
- Agreed env the pentesters will use (typically `dev*` and `notify-deploy`)
- IP ranges to be whitelisted
- Github handles that require access
- Email addresses for Notify org / services (for both their normal and admin user)
- Email addresses for the IAM user(s)
- Connectivity test date
- IAM policies required by pentesters
- Confirmation how to send AWS account credentials to them (plaintext email, GPG encrypted etc)

## How pentesters access AWS envs
Pentesters are given an IAM user which can assume a role for their specified account(s) only.
This role has access to 2 managed policies, [SecurityAudit](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/SecurityAudit.html) and [ReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/ReadOnlyAccess.html). These are very permissive. You must confirm with another engineer before granting access to further roles.

The IAM user has a login profile and we send their credentials via their chosen method.


## Github
Add the pentester's Github handle(s) to the [notify-ithc group](https://github.com/orgs/alphagov/teams/notify-ithc)

## Code Changes
You should do this no earlier than the week before the ITHC starts.
### Account-wide Terraform
Follow the example [here](https://github.com/alphagov/notifications-aws-account-wide-terraform/pull/151/changes).

In the relevant `.tfvars` [file](https://github.com/alphagov/notifications-aws-account-wide-terraform/tree/main/terraform/deployments/notify-env/tfvars) add the:
- Email address(es) to the `pentest_users`
- IP(s) to the `pentest_ips` list

Do **not** create their access keys for them.
Once their user has been created for them, when require take the password from state.

```bash
terraform output -raw foo
```


### notifications-aws
Follow the example [here](https://github.com/alphagov/notifications-aws/pull/3117/changes#diff-ba8d6a92cec2bc53a262a850d43d39d7fd8647fbeee1734a4207cdf30c13924e).

In the relevant `.tfvars` [file.](https://github.com/alphagov/notifications-aws/tree/main/terraform/notify-infra/tfvars) add
- IP(s) to the `extra_allowlisted_cidrs` list.


### notifications-concourse 

Follow the example [here](https://github.com/alphagov/notifications-concourse/pull/88/changes). 
<br>

### notifications-concourse-deployment
> **_NOTE:_** How we grant pipeline_viewer permission may have changed. Please update this page if it has.

Grant the pentesters `viewer` permission for the pipelines, following the example [here](https://github.com/alphagov/notifications-concourse-deployment/pull/223/changes).

> **_NOTE:_** no IAC exists for this process yet. It *may* have been done as part of this ticket. But if it has not, please add the functionality for this and update this document.

You must also create a user with the same configuration as the `notifications-aws` user above that is, create a:
- IAM user with a login profile
- IAM user can manage their own access keys
- Create a new role, which this user can assume
- This role is granted access to the `SecurityAudit` and `ReadOnlyAccess` managed role policies only.

To do this via click-ops, it is easier to look at the existing role created by `notifications-aws` and copy paste the permissions



## Notify platform
Each year a new organisation for the ITHC must be created. You must call it `ITHC test organisation YY`, where YY is the year. 

In the new org, create 2 new services. In each service add 2 users, one admin and one non-admin user.

You need to be platform admin to do this. If you're not, create a normal user against the relevant env, then connect to the DB and change your user to platform admin

```
UPDATE users
SET platform_admin = 't'
WHERE email_address = 'your email';
```


## Getting credentials to the pentesters
Find out whether the pentesters have an existing secure method for receiving their credentials (e.g. GPG)
Often you have to default to just email.


## Connectivity Test

### Notify
[] Can you access Notify Admin on your env either https://www.dev-e.notify-dev-e.space/ or https://www.staging-notify.works/ 

[] Have you received and accepted the emails inviting you to the test services?

[] Can you log in as the service admin?

[] Can you log in as the normal service user?

### AWS
[] Can you log into your dev env  `<account name and  ID here>`  as your IAM user?

[] Get the pentesters to change their IAM user password

[] Can you assume the role?
	 top right > switch role > account ID = `<account ID>,  rolename = <role name(s)>

[] Can you log into `notify-deploy 975210404583` as your IAM user?

[] Get the pentesters to change their IAM user password
	[] Can you assume the role?

### Bastion
[] Can you session manager onto the bastion?

[] Can you connect to the DB from the bastion?
	Go to RDS > select the DB > Connectivity & security tab > Connect using heading > Code snippets > Programming languages PSQL (Linux) > follow the Connection steps

### Github
[] Can they see a private repo e.g. [notifications-aws](https://github.com/alphagov/notifications-aws)

[] Check the pentester is in the [notify-ithc team](https://github.com/orgs/alphagov/teams/notify-ithc)


## Contact points
- For help during the ITC you can contact:
	- Lead dev name and email
	- Name 1 and email
	- Name 2 and email
	- Document if contact point is going on leave / NWD then have an alternative


## Troubleshooting

### Can't access Notify site
This means their IPs are not listed in the ip_set resources in notifications_aws

<img src="images/ITHC prep sheet, cloudwatch error.png" width="400"/>

### No permission to access their role
If no MFA enabled and we enforce it and they try to assume the role, then the error will state that they don't have permission to assume that role.