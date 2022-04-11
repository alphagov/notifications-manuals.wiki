When someone leaves you should reverse the [joiners process](joiners-process) steps. You should similarly make a Pivotal ticket to track the progress of the tasks. Even if they are not a developer, you should check all the tasks as we often give permissions to non developers such as allowing product managers and content designers to edit Github.


### Extra details for removing access to AWS account
Remove user from:

### notifications-aws repo

* terraform/modules/local-development/iam.tf
* terraform/modules/local-development/variables.tf
* terraform/modules/main/modules/iam/variables.tf

### notifications-broadcasts-infra repo

* terraform/deployments/preview/account/site.tf
* terraform/deployments/staging/account/site.tf
* terraform/deployments/production/account/site.tf

Run AMI builds from concourse, https://cd.gds-reliability.engineering/teams/notify/pipelines/ami

Run terraform on all environments