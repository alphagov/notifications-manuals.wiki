## Target audience

This is an overview of the steps needed to configure and deploy a Notify development environment using the deploy pipeline. The intended audience is developers with existing knowledge of the Notify deploy pipeline, detailed [here](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify).
An understand of AWS' Parameter Store and how to log into AWS via the GDS CLI.

## Before you begin

* Pull the latest version of these three repos:
    * [notifications-credentials](https://github.com/alphagov/notifications-credentials)
    * [notifications-aws](https://github.com/alphagov/)
    * [notifications-aws-account-wide-terraform](https://github.com/alphagov/notifications-aws-account-wide-terraform)


* Find a development environment that is not in use by checking the **#govuk-notify-squab** slack channel topic
* Update the **#govuk-notify-squab** Slack channel topic to claim the development environment you are going to use. 

* Ensure you have have the `PASSWORD_STORE_DIR` set in your `~/.zshrc`, [instructions.](https://github.com/alphagov/notifications-credentials/blob/main/README.md#cloning-the-repo) 

* Ensure your [fly targets are set up.](https://github.com/alphagov/notifications-manuals/wiki/Concourse#setting-up-fly-targets)


### Resetting your env to its defaults
#### Deploy the latest account-wide terraform to ensure concourse worker permissions are up-to-date

In `notifications-aws-account-wide-terraform` run the below, where \<env> is formatted like "dev-c". In most cases no changes are expected.

```bash
gds aws notify-<env>-admin -- make <env> apply
```

<br>

#### Run upload-credentials to set environment specific variables needed by the app at runtime

In `notifications-aws/scripts/upload-credentials` run the below, where \<env> is formatted like "dev-c".

```bash
AWS_PAGER="" gds aws notify-<env>-admin -- ./upload-credentials.sh <env>
```

You must unlock your Yubikey. Each successfully uploaded credential will output something like the below and these can be viewed in `notify-deploy`'s parameter store.
```
> Putting to /notify/dev-a/terraform/provided/logit_api_key
```
<br>



#### Unpinning
Resources are often pinned from the last person who owned the env.

You may want to get the latest versions of everything before you deploy to avoid stale versions of various resources.

To make sure your environment is fresh as you set it up, unpin the resources, and then run the pack bag while resources are unpinned. You can pin them afterwards.

To quickly unpin all resources in an environment:
```bash
fly --target notify-<env> login --team-name <env> --concourse-url https://concourse.notify.tools/ -b
```
```bash
fly -t notify-<env> login -b  
```

```bash
cd path/to/notifications-aws/concourse/deploy-notify
```
```bash
make <env> unpin-bag-resources
```
<br>


#### Pinning 
You should initially [pin the versions of each resource](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify/#pinning-a-specific-version-of-an-app) while you are developing a feature, as this ensures that changes to the latest versions of other apps do not interfere with the effects of changes you are working on.

Each resource input to the `pack-bag` job is sourced from `notify-deploy`'s Parameter Store (SSM) in `eu-west-2`.

To quickly pin all resources in an environment:
```bash
fly --target notify-<env> login --team-name <env> --concourse-url https://concourse.notify.tools/ -b
```
```bash
fly -t notify-<env> login -b  
```

```bash
cd path/to/notifications-aws/concourse/deploy-notify
```
```bash
make <env> pin-bag-resources
```
<br>

#### Resetting a dev env's parameter store values

In `notifications-aws/concourse/deploy-notify` directory, use the following `make` target, where \<env> is formatted like "dev-c":

```bash
AWS_PAGER="" gds aws notify-deploy-devsecrets -- make <env> set-pipeline-vars
```

There may be some errors relating to missing items in the password store. This is normal, as these are creds used by other builds.

Your env is now reset to its defaults

## Overview of running a dev env

In concourse each development environment has a concourse team and within that team a concourse pipeline called `deploy-notify`. This makes up the deployment pipeline for that whole environment. The pipeline consists of four tabs:
* `deploy`
* `operator`
* `pack-bag`
* `destroy`

To deploy an environment you initially run the `pack-bag` job.  Select the `deploy` job, then `trigger new build`. Once complete, this triggers the `start-deploy` job in the `deploy` tab of the `deploy-notify` pipeline.

To destroy an environment you can run the `destroy` job.  When you do, don't forget to update the #govuk-notify-squab slack channel topic to show the dev environment is free for the next person.

To perform pipeline control tasks you can use jobs in the `operator` tab, for example if you need to forcibly release the pipeline lock if it has not been relinquished by a failed job (care must be taken to ensure no jobs are running that have legitimately taken the lock).

<img width="571" alt="dev environment view" src="https://github.com/user-attachments/assets/649b93de-18ea-4470-8886-5d4f6f8c0aad" />

<br>


## Controlling inputs to the `deploy-notify` pipeline

The `deploy-notify` pipeline is a single pipeline for the whole of Notify. The versions of the different apps which make up a deployment are dictated by the resources that are input to the [`pack-bag` job](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#deployment-bags). 




## Setting your development branches/images

There are 2 resource types you can use as pack bag inputs:
1. Docker resources - the apps, stubs and images that make up Notify. <img width="50" src="https://github.com/user-attachments/assets/b39b6366-bffc-40e8-aae1-0ea476745ea9"/>


2. Git resources - Code stored in a `git` repo; in our case this is only `notifications-aws`.  <img width="50" src="https://github.com/user-attachments/assets/4bbc76d0-aa76-457b-8f00-338bf615c157"/>

<br>
To amend Parameter Store values use use the `devsecrets` role.

```bash
gds aws notify-deploy-devsecrets -l
```

<br>



### Updating Git resources
1. Make the changes to your branch, push the commit(s) and create a PR.
2. Go to `eu-west-2`'s parameter store and find the parameter `/concourse/concourse/pipelines/dev-<a-f>/deploy-notify/notifications_aws_repo_branch`. Change its value from `main` to the name of your branch.
3. Unpin the `notifications-aws` resource. This resource will be pulled from the branch you set in parameter store. 
4. Manually trigger the packbag resource. This will add the update resource to the packbag. 
5. This should then cause the rest of the pipeline to auto apply. 


In the console this looks like 
<br>
<img width="500" src="https://github.com/user-attachments/assets/00ba259f-9ccf-497a-a908-1b7fae06f308" img/>
<br>

<img width="500" src="https://github.com/user-attachments/assets/46ba8c29-e627-4e2a-9479-8bb6a391c5fc" img/>
<br>


### Update docker resource
Docker resources refer to the apps, stubs and images that make up Notify.

#### Background
When demo images are built they are pushed to`eu-west-1`'s ECR under the resource name with `-demo` appended e.g. if you want to test changes to the `notifications-api` docker resource, then the `demo` image will be pushed to the `notifications-api-demo` ECR repo. 

They are pushed with a tag in the following format
`pr-<pr-number>-production-YYYY-MM-DD-HH-MM-SS-<commit-SHA>` e.g. <br>
`pr-4524-production-2025-07-30-13.57.09-5195542d0250201cfdbc9f5b5a576964aaa8c05a`


#### Updating 

Parameters will be in this format and both must be updated
- `/concourse/concourse/pipelines/<env-name>/deploy-notify/<docker-resource-name>_repo_name` e.g.
    <br>
  `/concourse/concourse/pipelines/dev-d/deploy-notify/notifications_api_repo_name`

and
<br>

- `/concourse/concourse/pipelines/<env-name>/deploy-notify/<docker-resource-name>_repo_tag_regex` e.g. <br>
 `/concourse/concourse/pipelines/dev-d/deploy-notify/notifications_api_repo_tag_regex`

For all images which match the `_tag_regex`, the latest version is used. 
<br>

> [!NOTE]  
> The `_repo_name` parameter refers to the name the ECR repo, not the Git repo. 
<br>


1. Find the `_repo_name` parameter for your docker resource and change the value to append `-demo` e.g. `notifications-api` becomes `notifications-api-demo`.
2. Find the `tag_regex` parameter for your docker resource and change the value to `^pr-<PR number>-.*` where `PR number` is the number of your PR which triggered the build of the demo image e.g. `^pr-4532-.*`
3. Unpin the docker resource and you should see an image which matches the `repo_name` and `tag_regex` 
4. Manually run the pack bag job which should trigger a deploy of the new image. 

You can confirm your new image will be deployed by seeing an update to the `task_definition` in the `deploy` job, `deploy-infra-terraform` task.


  
In this console this look like 
<br>

<img width="500" src="https://github.com/user-attachments/assets/e5ad4cde-2aef-4ad4-baf8-74d79cd1a3de" img/>
<br>
<img width="468" alt="Screenshot 2025-02-07 at 16 50 00" src="https://github.com/user-attachments/assets/d9d31091-ca6d-46cb-bcc4-681895d0ef0e" img/>
<br>

<img width="468" src="https://github.com/user-attachments/assets/bfa1aac6-27cd-4d5a-ac38-86de96a8a19f" img/>
<br>

You can ignore this error, the `devsecrets` account has limited permissions intentionally:

<img width="468" src="https://github.com/user-attachments/assets/c6737019-a0e1-4307-a9fb-7cb013abe1c8" img/>
<br>


### Other ways of setting your packbag inputs

#### Script
Alternatively you can set your packbag inputs with a [script](https://github.com/alphagov/notifications-aws/blob/main/scripts/env-switch/env-switch.py) see the [README](https://github.com/alphagov/notifications-aws/tree/main/scripts/env-switch) for full details.


#### AWS CLI
You can also view and update these parameters using the AWS CLI.

To view the current value:

```bash
gds aws notify-deploy-devsecrets -- \
  aws ssm get-parameter \
  --name "/concourse/concourse/pipelines/dev-d/deploy-notify/notifications_api_repo_tag_regex"
```

To update the tag regex:

```bash
gds aws notify-deploy-devsecrets -- \
  aws ssm put-parameter \
  --name "/concourse/concourse/pipelines/dev-d/deploy-notify/notifications_api_repo_tag_regex" \
  --type "String" \
  --value "^pr-5518-.*" \
  --overwrite
```

To update the repo name:
```bash
gds aws notify-deploy-devsecrets -- \
  aws ssm put-parameter \
  --name "/concourse/concourse/pipelines/dev-d/deploy-notify/notifications_api_repo_name" \
  --type "String" \
  --value "notifications-api-demo" \
  --overwrite
```

Replace:
- `dev-d` with your target environment  
- `notifications_api` with your docker resource name  
- `^pr-5518-.*` with the regex for your PR  
- `notifications-api-demo` with the correct ECR repo name for your demo image  



## Running your development deployment

Return to concourse and select the team for your dev environment. In the pack-bag tab you can now click into that resource and verify that the latest hash of the commit (if a git-repo resource) or hash of the target image in ECR is correct. It may take a few minutes for concourse to detect changes to its SSM source variables and retrieve the correct resources:

![Screenshot 2025-01-31 at 16 44 11](https://github.com/user-attachments/assets/c4770ab9-b1ae-4d50-96e0-68754b319b84)


Once you have set up the required inputs to your `pack-bag` and pinned the versions of every resource that you are not working on, you can start the `pack-bag` job to begin a deployment of the dev environment.



![Deploy pipeline diagram](https://github.com/user-attachments/assets/6b4d0e15-fba4-448c-9b17-8e75cae8a8ef)

As the deployment progresses through the jobs of the deploy pipeline the same `deployment-bag` is fetched by each job, assuring that the same versions of each app are played together. You must allow the jobs to run in sequence before you can assume that the latest deployment is available (e.g. don't force the tests job to run before the deploy job has completed). 

If a job fails for transient reasons you can rerun it by clicking into the job and clicking "trigger a new build". Because of the way the deployment-bag is consumed, it will run idempotently as long as the same deployment-bag is still available (if you have modified variables in SSM since deployment you may find old deployment bags are no longer available).

![Screenshot 2025-02-04 at 09 22 08](https://github.com/user-attachments/assets/38fd0641-f542-4bfe-97ec-e3a9de700057)


## Playing with your dev-env
You have now set up your dev env 🎉 . You can now access your custom Notify app at:

```bash
https://www.<env>.notify-<env>.space
```

### Creating a new service
Each time a dev env is brought build anew (not woken) all services within that env must be created. This can only be done via the console. 


### Creating accounts and sending notifications from your dev environment
**Important note.**  The instructions in this sub section do not apply to dev-livemail.  In dev-livemail SES is in production mode and can send emails to any address.

The Simple Email Service (SES) in the dev<a-f> environments is rate-limited and running in sandbox mode meaning you can only send email to verified identities. This is an email addresses that you've proven that you own. 

Therefore to sign up for a Notify account or send email notifications to yourself via Notify in a dev environment, you must make sure your email address is configured as a verified identity in SES.   

SES sandbox identities are not managed via terraform, and should be manually added to each dev environment that you are using this is a one-time operation.  To do this, log in to the dev environment

`gds aws notify-<env>-admin -l`

From the AWS console, choose Amazon Simple Email Service (SES) using the services search menu. Then click <i>Identities</i> under the <i>Configuration</i> menu on the left hand menu.  Here you will see a list of identities set up in SES.  

![SES Identities configuration](https://github.com/user-attachments/assets/ba6d6b71-e5eb-42d1-bed8-5c1e9ebe59fc)

Use the "Create Identify" button to add a new email address (not domain) to the list that SES is allowed to send to.  SES will send a verification message with a magic link to the email address that you configured to verify you are able to access the address.  Once an identity is verified, the dev environment will be able to send emails to that address.

You can also do this with the CLI
```bash
gds aws notify-dev-<>-admin -s  # open a subshell
aws ses verify-email-identity --email-address <email address> --region eu-west-1
exit  # exit the subshell
```

<br>

## Making changes to the pipeline itself: `set-pipeline`

The pipeline itself is defined as a jinja2 template `deploy-notify.yml.j2` at `notifications-aws/concourse/deploy-notify`.

The template is built using a script called `render-pipeline.sh`.

You can make amendments to how the pipeline is constructed by setting Jinja2 variables then running the set-pipeline make target. You can see what Jinja2 variables are available by looking in the `render-pipeline.sh` script.

To do this firstly login to concourse using the fly CLI tool where \<env> is like "dev-c".

`fly -t notify-<env> login`

Then set a Jinja variable before running the make target from the same directory (`notifications-aws/concourse/deploy-notify`):

`JINJA_BOOL_include_continuity_tests=1 make <env> set-pipeline`

Viewing in concourse you will now see the continuity test job appears as part of the pipeline:

![Screenshot 2025-02-12 at 11 38 12](https://github.com/user-attachments/assets/c242962a-c818-40f6-9738-f6730499dfb9)


## Shutting down the Dev environment overnight

"Shutting down" currently means destroying. This can be done by going to the destroy tab of the pipeline and triggering a new "start-destroy" job. Anything you have not deployed to this env via Terraform (i.e. `notifications-aws`) will be lost. Other jobs need to be finished before running destroy (it shares the pipeline lock).

After the destroy is complete go back to the pack bag and unpin the components (so the environment is ready for the next person to configure).  

Don't forget to edit the slack channel topic on #govuk-notify-squab to show that the dev environment that has been destroyed is now available for reuse.


## dev-loadtest
The process for deploying the `dev-loadtest` env is almost the same as below, but a specific `snapshot_identifier` must be used. 
For further discussion on this environment see the [Load test environment wiki page.](https://github.com/alphagov/notifications-manuals/wiki/Load-test-environment)

## Dev environments' overnight behaviour

### Sleeping
At 1900 each night the dev envs are put to 'sleep' to cost save. You can manually put your env to sleep  by going to the operator tab > sleep-environment > trigger a new build. 

Your env will not be usable once sleeping.

### Waking
Sleeping envs are not automatically woken the next day. You must manually do this by going to the operator tab > wake-environment > trigger a new build. 



## Troubleshooting

### Waiting to release lock
If you find that the deployment seems to hang at the `start-deploy` job, specifically on the step acquiring the pipeline-lock, you may need to forcibly unlock the pipeline using the `force-unlock-pipeline` job under the operator tab (⚠️take care that no jobs are running that have legitimately taken the lock).

### Terraform apply fails or Terraform Termination
This could be because of a time out, or something being wrong in the dependency graph. You should initially re run the job with the same inputs. 

### TargetNotConnected
This is an intermittent bug and the job should be re run with the same inputs. 

### nothing to commit, working tree clean
This means there are no changes to the packbag

### No emails are coming though
Your email address may not be registered with SES. See `Creating accounts and sending notifications from your dev environment` section. 

###  waiting for ECS Service create: timeout while waiting for state to become 'tfSTABLE'
Documented in detail [here](https://github.com/alphagov/notifications-aws/blob/main/terraform/README.md), indicates you're trying to deploy an image which no longer exists in ECR. 

### Error loading key "/tmp/git-resource-private-key": error in libcrypto
This is likely due to the pipeline vars being deleted. You should try re setting the pipeline vars by following [these instructions](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment/#resetting-a-dev-envs-parameter-store-values) **after** pulling an up-to-date version of the `notifications-credentials repo` down. 

```bash
cd ./notifications-credentials
git checkout main
git fetch
git reset --hard FETCH_HEAD
```

### discovery any new versions of <docker image / notifications-aws> not completing 
If the pack bag job is not completing then it is likely your env inputs in SSM parameter store are incorrect.
The packbag inputs, for e.g. `notifications-api`, may be incorrect, either, or both, the tag regex, or the branch name. 
Follow the instructions [here](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment#setting-your-development-branchesimages) to set the correct inputs. 

### Error: creating CloudWatch Logs Log Group ... The specified log group already exists
Log into the AWS console for your developer environment.

Go to Cloudwatch > Logs > Logs management and then delete the log group named in the error. Then re run the apply job.

### waiting for ECS Service ... create: timeout while waiting for state to become 'tfSTABLE' (last state: 'tfPENDING', timeout: 20m0s)
You're likely trying to deploy an invalid packbag input. Re pack the bag and try to redeploy.

### fatal: reference is not a tree: 978c0e73ebfbe2f3085483ab1c0d3ef3bf5e5051
This usually in a `deployment-bag-*` job. You likely just need to re pack the packbag.

### GHCR auth error
You can check whether this param has a value in the param store on `deploy-notify`. 
You may need to run make set-pipeline-vars in concourse/deploy-notify

### DENIED: requested access to the resource is denied (client images)
```bash
selected worker: ip-10-1-10-33
ERRO[0000] checking origin ghcr.io/alphagov/notify/php-client-tests failed: initialize transport: GET https://ghcr.io/token?scope=repository%3Aalphagov%2Fnotify%2Fphp-client-tests%3Apull&service=ghcr.io: DENIED: requested access to the resource is denied
```

Your `credentials/<env>/concourse-ssm/govuk_notify_ci_ghcr_read_token` ssm parameter is likely empty. 
You can re populate it by [resetting a dev env's parameter store values](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-Notify-Development-Environment#resetting-a-dev-envs-parameter-store-values). 


You will be prompted to unlock your Yubikey while the script runs. If you miss this prompt this parameter will be set to a blank value and give you the above issue. 


### Repo names in SSM parameter store aren't the same
SSM stores parameters containing a dash e.g. `notifications-api` with an underscore instead e.g. `notifications_api`.

### Error: creating RDS DB Instance InvalidDBInstanceState: DB instance is not in the available state

```bash
Error: creating RDS DB Instance (read replica) (notifydb-replica-0): operation error RDS: CreateDBInstanceReadReplica, https response error StatusCode: 400, RequestID: 0971d8b6-bf2c-44d7-9a8d-4c9f88f871e4, InvalidDBInstanceState: DB instance is not in the available state
```

[Example job that fails.](https://concourse.notify.tools/teams/dev-loadtest/pipelines/deploy-notify/jobs/deploy/builds/102) 

Just re running the deploy job should fix this error. 