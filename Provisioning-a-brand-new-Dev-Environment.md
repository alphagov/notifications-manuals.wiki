## Requesting a new AWS account

To vend a new AWS account go to the [Engineering Excellence hub](https://engineering-enablement.gds-reliability.engineering/aws.html#account-vending-creating-a-new-account) and follow the current guidance, contact the slack channel # gds-engineering-enablement for queries.

Remember to include yourself as a bootstrap-admin when raising a PR for the account addition (once the account has been vended, admins will be emailed instructions about how to login and set up the account).

Ask for review from the EE team on the slack channel [\#gds-engineering-enablement](https://gds.slack.com/archives/C05DC0SJ6UW)

Upon completion of the vending process you need to purchase a domain for the new dev account complete the steps outlined in the [README](https://github.com/alphagov/notifications-aws-account-wide-terraform).

## Bootstrapping the AWS account:

Bootstrapping is needed to provision the IAM roles and capabilities needed to run Notify. Before bootstrapping the AWS account you should complete the following:

* Ensure to delete a .terraform folder if it exists at
  ```
  /path/to/notifications-aws-account-wide-terraform/terraform/deployments/notify-env
  ```
* You should define the tfvar file (./tfvars) and backend file (./backends) for the new environment using an existing one as a template and replacing all instances of dev-name.

Now run the make bootstrap target below:

```
cd /path/to/notifications-aws-account-wide-terraform/
make bootstrap
```

This step should create the IAM roles in the account, a state file S3 bucket, and state locking dynamoDB table called notifications-aws-account-wide-terraform.


## Adding the environment specific credentials:

Checkout the latest copy of notifications-credentials locally and copy the entries from one of the other dev environments e.g. dev-a:

```
/path/to/notifications-credentials/credentials/dev-a
```

You will need to go through an edit parameters to be specific to your new dev environment. Specifically:

```
pass edit credentials/dev-name/concourse-ssm/dns_name
pass edit credentials/dev-name/sqlalchemy_database_uri
```


## Adding Identities to the SES sandbox (region eu-west-1 Ireland):

In order for the functional tests to pass your dev environment needs to be able to email  need to add notify-tests-preview+dev-NAME-admin-tests@digital.cabinet-office.gov.uk . so it is necessary to add notify-tests-preview@digital.cabinet-office.gov.uk as a trusted identity. As of September 2025 this email address is a google user rather than a google group, and it was necessary to use a recovery code (pass credentials/functional-tests/notify-tests-preview-email-2fa-backup-codes) to recover access to the account. Be aware that roughly 5 of the recovery codes have already been used.

## Initialising the pipeline

After successfully bootstrapping the AWS account, you should create the entries in notifications-concourse-deployment mirroring this PR: https://github.com/alphagov/notifications-concourse-deployment/pull/140

Now upload the environment specific credentials using the upload-credentials.sh script (https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment/#run-upload-credentials-to-set-environment-specific-variables-needed-by-the-app-at-runtime), and set the pipeline variables using the set-pipeline-vars make target (https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment/#resetting-a-dev-envs-parameter-store-values).

The new teams will now appear in concourse after running the "deploy" pipeline (not the main pipeline, the concourse deployment pipeline https://concourse.notify.tools/teams/main/pipelines/deploy).

Once this is done you will find a pipeline called "info" in the new team for your dev environment. Run this pipeline to initialise the deploy-notify pipeline. After running this you will see that the pipeline exists, but the jobs are grey (they only turn green after first run).