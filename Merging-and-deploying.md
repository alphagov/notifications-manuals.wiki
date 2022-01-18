# Overview

**You should only merge a PR if you're going to deploy it straight away**. Whatever is on master should also be in production, unless there's a problem with the deployment. A typical sequence looks like the following:

1. Check if there are any outstanding deployments for the app.
2. Post about it in `#govuk-notify` e.g. ":mouse: admin".
3. Merge the branch and monitor the [apps pipeline](https://cd.gds-reliability.engineering/teams/notify/pipelines/apps) in Concourse.
   - **You need to be on the VPN to access Concourse**.
4. Wait for the new version to deploy to the Preview environment.
5. Do any additional manual testing you need to do in Preview.
   - **You need to be on the VPN to access this environment**.
6. Deploy to Staging and then Production (see below for this).
   - We don't normally do any further testing in Staging.

If your deployment fails for some reason, you should start a thread in Slack to keep everyone informed. You should also keep an eye on the `#govuk-notify-release` channel, as some failure notifications will appear there.

# Merging

## Reviewing a third-party PR

If a third-party user creates a PR against any of our repos, Concourse won't automatically run any tests against it. This is because it would be simple for that user to edit the PR to perform malicious actions in the test script. For these pull requests, the process should be two-stage.

* Manually look through the PR. At this stage we're just interested in does the PR seem honest and well intentioned, or does it look like it'll do something malicious. You don't need to create and publish a GitHub review at this point.

* Pull the branch and then push it.
  ```sh
  export PULL_REQUEST_ID=123 # grab this ID from the URL of their pull request
  git fetch origin pull/$PULL_REQUEST_ID/head:concourse-test-pr-$PULL_REQUEST_ID
  git checkout concourse-test-pr-$PULL_REQUEST_ID
  git push
  ```

* Follow the link from the output to open the new PR.

Because the new PR is created from within the repo rather than from a fork, concourse will run. Then, because the head commit has the same code sha as the third party's branch, Concourse will update their PR with a ✅ or a ❌ too! Note that the third party isn't able to see the actual test run details, so you'll need to tell them what went wrong.

If you rebase, merge, or add commits to your branch (or if they add commits to their branch) this won't work.

# Deployment

Some apps are continuously deployed. This means it will be automatically deployed to preview, then staging and then production, as long as the functional tests pass at each stage.

- Apps which are continuously deployed will tell you they are in their pull request template. 
- In Concourse, you can see if there's a solid (CD) or dashed (manual) line between the stages.

Apps which are not continuously deployed when you merge a pull request will be deployed to preview automatically but you will need to deploy it yourself to staging and then to production.

1. Wait for the functional tests to pass in the preceding stage.
2. Click on the stage to deploy to staging / production.
3. Click the "+" button (top right) to kick off the deployment.

## Deploying a branch before merging

This is a quick way to get extra confidence about a change before merging it. You can do this from your local machine. Start by checking out the branch you want to deploy.

**Make sure you have the latest `cf` CLI installed: `brew install cloudfoundry/tap/cf-cli@7`.**

Once you have finished testing the branch, use the above steps to manually restore the latest version of the code to the environment you were testing in.

### Python apps (API, Admin, etc.)

Some apps are deployed as multiple containers, such as [the API](https://github.com/alphagov/notifications-aws/blob/f88543d45ba145f2b548c4ff2a34c933e28dc98d/concourse/templates/api.yml.j2#L278-L293) so you will need to decide in advance which of the containers you need to deploy to in order to test your code. Run `cf apps` to see the containers across all apps.

Run the following:

```
cf login --sso

CF_APP=<container-to-deploy> make <deploy environment> cf-deploy
```

You may see a prompt for your GPG key passphrase. Your GPG key is needed in order to decrypt credentials needed for the deployment.

### Docker apps (Antivirus, Template Preview)

This is a two stage process.

First upload a fresh image of the app to a Docker registry:

```
# used to push up the image
export DOCKER_USER_NAME=$(notify-pass credentials/concourse/github/username)
export CF_DOCKER_PASSWORD=$(notify-pass credentials/concourse/github/access-token) 

# build local image and upload
make upload-to-docker-registry
```

You can see uploaded images in the GitHub UI e.g. [here](https://github.com/orgs/alphagov/packages/container/package/notify%2Fnotifications-antivirus).

Then deploy the app using the image from the registry:

```
cf login --sso

CF_APP=<container-to-deploy> make <deploy environment> cf-deploy
```

## Override Continuous Deployment

To stop a continuously deploying app from deploying automatically, you should pause the concourse job that deploys to staging. To do this

1. Go to the staging deploy job, for example https://cd.gds-reliability.engineering/teams/notify/pipelines/apps/jobs/deploy-document-download-api-staging/builds/56

2. Click on the name of the deployment job in the green bar

3. Click on the pause symbol to the left of the job name. Your job is now paused and is shown as blue in the pipeline view

4. You can now merge your pull request, wait for it to finish deploying to preview and then test your changes on preview.

5. As long as your changes are fine, you can unpause the staging deploy job by repeating steps 1-3 and clicking the play symbol. Your job in the pipeline view should go green again and will automatically deploy.

If you wish to test changes on staging, you should follow the above instructions but pause the production deploy job instead of the staging deploy job.

## Deploy an API or worker canary to production

This is a way to partially test a change against real work / traffic, by deploying an extra instance of an app / worker with the change under test. A worker instance can poll the same queues as other workers; an app instance will receive load-balanced traffic from the PaaS router.

- First, edit the `notify-api` entry in manifest.yml.j2 to become the following:

```
'notify-api-canary': {
    'NOTIFY_APP_NAME': 'api-canary',
    ...
    'instances': {
      'preview': None,
      'staging': 1,
      'production': 1
    },
}
```

- Then add the canary app name in `scripts/paas_app_wrapper.sh`

```
 api-canary)
   unset GUNICORN_CMD_ARGS
   exec scripts/run_app_paas.sh gunicorn -c /home/vcap/app/gunicorn_config.py application
   ;;
```

- Then deploy and check the canary works in staging:

```
cf target -s staging
cf create-app notify-api-canary # if not already created
CF_APP=notify-api-canary make staging cf-deploy
```

You should make some requests to the staging API. Look at the Grafana [Apps dashboard](https://grafana-paas.cloudapps.digital/d/_GlGBNbmk/notify-apps?orgId=2) and choose `notify-api-canary` to check that it responded to requests successfully before you canary this code in production.

- Then repeat the same process as above in `production` instead of `staging`.

After your experiment, remember to delete your canary app because otherwise it will not be running the up to date code from the deployment pipeline.

## Deploy the `-prototype` version of the Admin app

Sometimes we want to deploy a prototype version of the Admin app for user testing. This app is generally deployed from a branch but has all the same access to the API app, so we need to be mindful of the risks.

Before deploying to Production, you should ask someone to review your branch to check for any security concerns - the code doesn't need to be perfect, but neither should it be insecure. Then [request access to Production](https://github.com/alphagov/notifications-manuals/wiki/Production-access).

Make sure assets are loaded from the prototype app by changing `ASSET_PATH` in each environment to `/static`. For example on preview:
- before: `ASSET_PATH = 'https://static.notify.works/'`
- after: `ASSET_PATH = '/static/'`

To deploy:

```
make <preview/staging/production> cf-deploy-prototype
``` 

# Configuration

You can use the `fly` CLI to see and modify pipelines for the Notify team.

```
brew install fly

fly login -c https://cd.gds-reliability.engineering/ -n notify -t notify
```

## Working with secrets

Concourse has a GPG key for access to our [credentials repo](https://github.com/alphagov/notifications-credentials) from within bash scripts run by tasks. However, some resources need credentials or other secrets, and these can't be grabbed from the repo directly. Concourse has its own secure store (using AWS SSM), that can be referenced by calling the variable names within `((double-brackets))`. You can view and modify these secrets via the [info pipeline](https://cd.gds-reliability.engineering/teams/notify/pipelines/info/jobs/show-available-pipeline-variables/builds/41.1).

Start a new build of the job, and hijack the container with the following command.

```
fly hijack -t notify -u <URL of your build> sh
```

To view the names of each key, you can use the following command:

```sh
aws ssm get-parameters-by-path --path /cd/concourse/pipelines/notify/ --region eu-west-2 | jq -c ".Parameters[] | .Name"
```

To view the value of a single key, you can use the following command:

```sh
aws ssm get-parameter --name /cd/concourse/pipelines/notify/MY-KEY-NAME --region eu-west-2 --with-decryption
```

The info pipeline user has permission for the following actions as defined in the [aws reference docs](https://docs.aws.amazon.com/cli/latest/reference/ssm/index.html).

* get-parameter
* get-parameters
* get-parameters-by-path
* delete-parameter
* put-parameter