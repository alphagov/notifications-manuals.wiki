# AWS accounts

This is a guide to the AWS accounts Notify uses and what they are for.

## GDS Users

gds-users is the main account for all GDS AWS users.

### Who operates it?

It's operated by Reliability Engineering.

### What's it for?

You should use this whenever you're working in the web interface.

### What is my GDS Users user name?

Your gds-users user name will match your GDS email address. This user can assume any role (typically admin or readonly) on any of our AWS accounts.

## Notify Tools

notify-tools is one of the environments Notify uses. We all need additional accounts on this, because gds-users access keys don't work well with local development for a variety of reasons, including that they expire very quickly.

### What is my Notify Tools user name?

The user name for this account will match the text to the left of your GDS email address. For example leo.hemsted@digital.cabinet-office.gov.uk will have the user leo.hemsted.

### What's it for?

This account has the AWS credentials that you:
- have in the environment.sh file for most of the apps
- use when you're running locally to connect to ses/sqs/s3

## Which accounts to use for specific work

### S3 Buckets

If you want to log in to check stuff out in the S3 buckets, you should log in to your gds-users account and switch roles. Go to https://signin.aws.amazon.com/switchrole and select:
- the notify-tools account
- a role of admin