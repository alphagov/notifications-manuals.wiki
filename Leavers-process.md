When someone leaves you should reverse the [joiners process](joiners-process) steps. You should similarly make a Trello ticket to track the progress of the tasks. Even if they are not a developer, you should check all the tasks as we often give permissions to non developers such as allowing product managers and content designers to edit Github.

Some accounts are handled centrally to GDS, and if they're moving teams they may still need access to the systems (though may need to be removed from notify teams within those systems).

* Pagerduty
* Github
* Zendesk
* gds-users AWS

## Extra details for developers with Yubikeys

You can prevent further use of the Yubikey with the following commands:

```
# reset e.g. WebAuthn credentials
ykman fido reset

# reset one time passcode credentials
ykman oath reset 
```

## Extra details for developers with GPG keys

[Revoke your GPG key](https://superuser.com/questions/1526283/how-to-revoke-a-gpg-key-and-upload-in-gpg-server). 

From a practical perspective, this helps signal to others that the key should no longer be used.

From a security perspective, this prevents verification of any future commits signed with the key.

## Extra details for removing access to AWS account

### Remove user from: notifications-aws repo

* `terraform/modules/local-development/variables.tf`
* `terraform/notify-monitoring/users.tf`
* `terraform/notify-tools/users.tf`

Changes in this repo should automatically be applied by Concourse.

### Remove user from: notifications-concourse-deployment repo

* `terraform/deployments/concourse-staging/site.tf`
* `terraform/deployments/concourse-staging/team-notify.tf`
* `terraform/deployments/concourse/site.tf`
* `terraform/deployments/concourse/team-*.tf`

You will need to trigger the [deploy pipeline](https://concourse.notify.tools/teams/main/pipelines/deploy) to roll out the changes.

### Remove user from: notifications-aws-account-wide-terraform repo

* `terraform/deployments/notify-deploy-env/tfvars/notify-deploy-staging.tfvars`
* `terraform/deployments/notify-deploy-env/tfvars/notify-deploy.tfvars`
* `terraform/deployments/notify-env/tfvars/dev-*.tfvars`
* `terraform/deployments/notify-env/tfvars/preview.tfvars`
* `terraform/deployments/notify-env/tfvars/production.tfvars`
* `terraform/deployments/notify-env/tfvars/staging.tfvars`

Changes in this repo will need to be manually applied as described in [applying-changes](https://github.com/alphagov/notifications-aws-account-wide-terraform?tab=readme-ov-file#applying-changes)