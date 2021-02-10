Concourse can be found at https://cd.gds-reliability.engineering/teams/notify/pipelines/info. 

You need to be on the VPN to access it.

# Tooling

You can use the `fly` CLI to see and modify pipelines for the Notify team.

```
brew install fly

fly login -c https://cd.gds-reliability.engineering/ -n notify -t notify
```

# Secrets

Concourse has a gpg key for access to our credentials repo from within bash scripts run by tasks. However, some resources need credentials or other secrets, and these can't be grabbed from the notifications-credentials repo directly. Concourse has its own secure store (using aws ssm), that can be referenced by calling the variable names within `((double-brackets))`. You can manipulate it via the info pipeline:

https://cd.gds-reliability.engineering/teams/notify/pipelines/info

To view the names of each key, you can use the following command from within the hijacked container.

```sh
aws ssm get-parameters-by-path --path /cd/concourse/pipelines/notify/ --region eu-west-2 | jq -c ".Parameters[] | .Name"
```

To view the value of a single key, you can use the following command.

```sh
aws ssm get-parameter --name /cd/concourse/pipelines/notify/MY-KEY-NAME --region eu-west-2 --with-decryption
```

The info pipeline user has permission for the following actions as defined in the [aws reference docs](https://docs.aws.amazon.com/cli/latest/reference/ssm/index.html).

* get-parameter
* get-parameters
* get-parameters-by-path
* delete-parameter
* put-parameter

# Continuous Deployment

Some but not all of our apps are continuously deployed. This means that as long as the functional tests pass they when you merge a pull request it will be automatically deployed to preview, then staging and then production. If functional tests fail at any point then they won't progress past that point.

Apps which are continuously deployed will tell you they are in their pull request template. Apps which are not continuously deployed when you merge a pull request will be deployed to preview automatically but you will need to deploy it yourself to staging and then to production.

## Override Continuous Deployment

To stop a continuously deploying app from deploying automatically, you should pause the concourse job that deploys to staging. To do this

1. Go to the staging deploy job, for example https://cd.gds-reliability.engineering/teams/notify/pipelines/apps/jobs/deploy-document-download-api-staging/builds/56

2. Click on the name of the deployment job in the green bar

3. Click on the pause symbol to the left of the job name. Your job is now paused and is shown as blue in the pipeline view

4. You can now merge your pull request, wait for it to finish deploying to preview and then test your changes on preview.

5. As long as your changes are fine, you can unpause the staging deploy job by repeating steps 1-3 and clicking the play symbol. Your job in the pipeline view should go green again and will automatically deploy.

If you wish to test changes on staging, you should follow the above instructions but pause the production deploy job instead of the staging deploy job.