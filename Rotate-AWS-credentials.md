# How to rotate AWS keys

Follow the instructions for each environment (preview|staging|production)

## For the paas IAM user
Log on to AWS console, for IAM user paas create new security credentials
Update the [credentials repo](https://github.com/alphagov/notifications-credentials) with the new AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY.
- /credentials/preview/paas/environment_variables
- /credentials/staging/paas/environment_variables
- /credentials/production/paas/environment_variables
- /credentials/preview/paas/ftp-environment-variables
- /credentials/staging/paas/ftp-environment-variables
- /credentials/production/paas/ftp-environment-variables

### The apps using this key need to be re-deployed:
- notify-api + notify-delivery apps
- notify-admin
- notify-ftp
- notify-template-preview
- notify-api-db-migration
- notify-admin-prototype-2
- notify-admin-prototype

### Remove the old key
Remove the old key from IAM. You should notice that the old key has not been used recently by looking at the `last used date` on the IAM console. It is recommended to leave both keys available until you are sure the old key is not being used.

## For document-download-paas user
Log on to AWS UI, for IAM user document-download-paas create new credentials

Create PR for:
- credentials/preview/document-download/paas-environment
- credentials/staging/document-download/paas-environment
- credentials/production/document-download/paas-environment

### The apps using this key need to be re-deployed:
- document-download-api
- document-download-frontend


### Remove the old key
Remove the old key from IAM. You should notice that the old key has not been used recently by looking at the `last used date` on the IAM console. It is recommended to leave both keys available until you are sure the old key is not being used.

## For notify-paas-autoscaler user
Log on to AWS UI, for IAM user notify-paas-autoscaler create new credentials
Create PR for:
- credentials/preview/notify-paas-autoscaler/paas-environment
- credentials/staging/notify-paas-autoscaler/paas-environment
- credentials/production/notify-paas-autoscaler/paas-environment

### The apps using this key need to be re-deployed:
- notify-paas-autoscaler

### Remove the old key
Remove the old key from IAM. You should notice that the old key has not been used recently by looking at the `last used date` on the IAM console. It is recommended to leave both keys available until you are sure the old key is not being used.

## For jenkins user
Log on to AWS UI, for IAM user jenkins create new credentials

Using ansible edit the jenkins vault and update the jenkins credentials. 
```bash
notifications-aws/ansible>make clean init
notifications-aws/ansible>make jenkins-view-vault
notifications-aws/ansible>make jenkins-edit-vault
notifications-aws/ansible>make tools jenkins-credentials 
```
