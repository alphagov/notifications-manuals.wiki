# Target audience

This is a relatively non-technical overview of how to use the new deploy pipeline, aimed primarily at developers who want to make deployments to production. It explains the overall structure of the new pipeline, but does not go into detail about how the individual pieces work.

# What’s new

**A single pipeline for the whole of Notify**, instead of separate pipelines for each application. This has several benefits:

* It’s simpler and more maintainable
* It only needs a single lock per environment (unless functional tests from outside the deploy-notify pipeline also need to use the environment)
* It better captures the reality of how Notify is deployed "under the hood"
* It removes the need for the special tricks that the old pipelines use to ensure that e.g.
  * the app pipelines won’t deploy a version of the infrastructure that hasn’t been deployed into the current environment yet
  * the app pipelines won’t deploy changes to other apps
* It removes the risk that one pipeline is running the functional tests while another pipeline is applying Terraform, which undermined the value of the functional tests

**Each environment now has its own separate Concourse team**, with its own copy of the `deploy-notify` pipeline in it. The primary benefit of this is security: having a separate team for each environment allows us to limit the permissions that the Concourse workers have, and means we can move away from the model where the global Concourse workers have permission to do everything to every resource in every environment.

**Continuous deployment by default** - changes that are merged to main will automatically be released all the way to production unless the pipeline is instructed differently.

**Deployment and testing as separate jobs** - if the functional tests fail due to general flakiness, they can be retried in isolation instead of needing an entire new deployment.

# Deployment bags

The new deploy pipeline is built around the concept of "deployment bags", which represent point-in-time snapshots of the current versions of all of Notify’s services.

The dev environments and preview each have their own `pack-bag` job. When this job is triggered, the current versions of all of its inputs are captured in a new version of the deployment bag. The bag is then deployed as a single unit.

The primary benefit of this is that it allows us to think of versions of Notify as a whole, and ensures that only combinations of services that have been tested together are able to be released to production.

The staging and production environments lack `pack-bag` jobs, and instead deploy the most recent version of the deployment bag that passed the previous environment (this will be detailed further below).

<img width="997" alt="Screenshot 2025-01-30 at 13 54 34" src="https://github.com/user-attachments/assets/4c35829c-5e15-4b61-a61d-fa26ee1e5111" />

# The "meta-pipeline"

This is where the terminology gets slightly confusing. The below diagram shows a simplified overview of "the new deploy pipeline", which we sometimes choose to call the "meta-pipeline" to distinguish it from Concourse’s concept of "pipelines". The diagram shows the steps that a release goes through on its way to production.

The outer boxes in the diagram represent Concourse "teams", the boxes within those represent Concourse "pipelines", and the boxes within _those_ are a simplified view of the Concourse "jobs" within each pipeline (in reality the "deploy" job in this diagram actually consists of several individual Concourse jobs, as described later).

![d2(4)](https://github.com/user-attachments/assets/aea02db5-17ed-478f-b61f-ca86b78a2460)

Image building is handled by the pre-existing Concourse pipelines within the existing `notify` Concourse team, as it always has been.

When an image building job pushes a new image to ECR, this automatically triggers a run of `pack-bag` in the `preview` team. This captures/freezes the current versions of all of Notify’s services, so they can be deployed as a single unit.

When the new bag has been packed, this automatically triggers a run of `deploy-notify` in the `preview` team, which deploys that bag to the preview environment. If the deployment is successful and the tests pass, it tags that release of the deployment bag with the tag `passed-preview-<timestamp>`.

The staging and production environments lack `pack-bag` jobs, and instead are triggered when the deployment bag from the previous stage is tagged with the success tag. In this way, we can "chain" as many or as few environments together as we like.

# The `deploy-notify` pipeline

`deploy-notify` is a Concourse pipeline that deploys the whole of Notify to a given environment.

Each environment has its own Concourse team (displayed in the sidebar), and each team has its own copy of the new deploy pipeline, named `deploy-notify`.

<img width="1792" alt="Screenshot 2025-01-30 at 15 32 55" src="https://github.com/user-attachments/assets/1f074033-985e-4ac2-a9ef-392489661418" />

The general structure of the new pipeline is as follows (though there are some environment-specific differences):

* `start-deploy` acquires the lock for the current environment (among other things)
* `deploy` performs the actual deployment, running Terraform and the db-setup script
* `test` runs all of the appropriate test suites for the current environment
* `signal-deploy-completion` releases the lock (among other things)

# Testing

The `test` job runs all of the appropriate tests for the current environment. At the time of writing, this is:

* Preview: Functional tests.
* Staging: API client integration tests, smoke tests & provider tests.
  * This differs from the old world, in which the API client tests were handled by preview.
* Production: Smoke tests & provider tests.

If the tests fail due to general flakiness, the `test` job may be retried via the normal Concourse mechanism, without requiring a new deployment.

If the tests fail due to a genuine issue with the new release, then the release will not be allowed to proceed to the next environment. In this case, you will need to roll back your changes, and release the deployment lock (both of these are discussed below).

The production pipeline additionally has a separate tab for the periodic smoke tests that run every 10 minutes.

<img width="1258" alt="Screenshot 2025-01-30 at 13 58 24" src="https://github.com/user-attachments/assets/c9678147-acee-4189-93a6-b89122c8d3d6" />

# Locking

When a deployment to a given environment begins, the `start-deploy` job first acquires a lock, to prevent concurrent deployments to the same environment. Assuming the deployment is successful, the `signal-deploy-completion` job will then release the lock.

If a deployment is unsuccessful, either because the deployment itself failed, or because the tests failed, the lock will not be released. In the vast majority of cases (particularly in `preview`/`staging`/`production`), the correct thing to do is to re-trigger the failed job to give it a chance to pass the normal intended way (i.e. through the "release" reaching the final pipeline-unlocking job).

In some cases - those where you know for some reason the current deployment will never pass as-is and will require another release to "fix it" - you will need to manually invoke the `force-unlock-pipeline` job in the `operator` tab to unlock it, before the next deployment may take place. This should be a last resort in `preview`/`staging`/`production`, where we should hopefully rarely encounter broken deployments anyway.

> [!WARNING]
> Terraform itself also locks the state file during a deployment, so it is important not to interrupt or cancel the `deploy` job (though it is perfectly safe to interrupt the `test` job, if desired). In the event of the `deploy` job being stopped without releasing its lock, the `release-terraform-lock` job can be run from the `operator` tab to unlock it.

> [!NOTE]
> Pipelines can also be configured to protect the `functional-tests` job with an externally-visible lock. This is used by the `preview` stage to allow the pull-request CI for the `notifications-functional-tests` repo to run against the preview environment without potentially interfering with a deployment that may also be taking place. This lock should rarely get stuck in a locked state as all uses of the lock try to automatically release the lock on failure, but as a last resort, the `force-unlock-functional-tests-lock` job can be run from the `operator` tab to unlock it. Though do check first that it's not just locked because `notifications-functional-tests` CI is running.

You may need to [unpause a job.](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#unpausing--pausing-pipeline-jobs)

# Runbook/common tasks

## How to deploy a change
Often developers are unsure of any 'rules' surrounding the *how* and *when* they can or should deploy their changes.
There aren't any hard rules about this, but there are a few guidelines you can use depending on a few scenarios. 

In most cases you are fine to just merge your change and let it be deployed, regardless of what other deploys are happening and most likely your merge will deploy without issue. Once your deploy has passed through the `staging` pipeline, most of the time, it will pass through the `production` pipeline too.

### Before merging 
Check the status of the `staging` pipeline and see if there is a problematic deploy in-progress. If there is a deploy which is taking a while (e.g. DB migration), or needs to be reverted you may find it easier to hold off merging until this deploy has made through the `staging` pipeline.


### Merging when a database schema change is being deployed
Some caution should be taken when a deploy is in-progress that changes the DB schema. These changes are more involved to revert, if necessary, so keeping the pipeline as clear as possible is preferable. 

### A risky deploy is in progress
Risky deploys (e.g. changes to template preview) are often announced in the [govuk-notify-release](https://gds.slack.com/archives/CPBPZQE5A) and where possible you should wait until that deploy is complete before you merge. 

### Lots of queued deploys
It is courteous to wait until there are fewer changes waiting to be deployed as it is harder to unpick pipeline errors when lots of changes are being deployed at once. 


### Do I need to babysit my deploys?
No. If you're deploying a DB schema change or something risky then you should keep an eye on it. 

For all deploys you should keep an eye on the govuk-notify-release in case *your* change has failed.


## Reverting/rolling back a problematic app version from production

There are several approaches that can be taken if a problematic app release has made it to production, and each one is a trade-off between expediency and the level of disruption it causes to the release process for the rest of the team.

> [!WARNING]
> The same caveats around reverting deployments that have always applied continue to apply: be very careful when rolling back changes that involve database migrations. The deploy pipeline currently provides no mechanism to roll back a migration.

### Ideal scenario: revert problematic PR in app's git repo

This doesn't actually involve the pipeline, but is "ideal" in the sense that it doesn't cause any pipeline blockage.

The disadvantage is that it can take a significant amount of time for the reverted app version to reach production. It takes as long as the app's image build takes + 3× app deployments (preview/staging/production) + the amount of time any of those stages' tests take. If the nature of the problem is too severe to wait this long, another option would be to pin a specific previous app version in pack-bag.

### Pinning a specific version of an app

You can pin a specific version of an app, or mark a version of an app as "bad/broken" using the normal Concourse mechanisms, by selecting the appropriate input of the `pack-bag` job in the preview environment.

For example, to pin an older release of notifications-api, navigate to the `deploy-notify` pipeline in the `preview` team, select the `pack-bag` tab, select the app you want to pin/deselect, and use the normal Concourse ticks and pins. You can then manually trigger the `pack-bag` job to kick off a new deployment.

<img width="999" alt="Screenshot 2025-01-30 at 13 56 24" src="https://github.com/user-attachments/assets/ffa7f512-87d7-419f-8149-200f78e85723" />

This approach has the disadvantage that it "blocks" the pipeline for the pinned app as long as it is pinned. It should generally be used as a **temporary** measure to speed up roll-back while a PR reversion is being prepared (see above).

Deployment takes as long as 3× app deployments (preview/staging/production) + the amount of time any of those stages' tests take. If the nature of the problem is too severe to wait *this* long, another option would be to roll back the whole deployment in staging or production.

### Rolling back a deployment

You can also pin or deselect a specific version of the entire deployment bag, using the normal Concourse mechanisms, by selecting the `deployment-bag` resource in staging or production.

For example, to roll back a broken deployment in the production environment, navigate to the `deploy-notify` pipeline in the `production` team, select the `deployment-bag` resource, and de-select the broken release by clicking the check mark next to it. You can then manually trigger the `start-deploy` job to perform the rollback.

<img width="768" alt="Screenshot 2025-01-30 at 13 22 13" src="https://github.com/user-attachments/assets/57139a7c-fd79-4bc8-85d0-413b1492eb22" />

You can also freeze any environment at a specific version of the deployment bag by selecting the pin next to it, and manually triggering the `start-deploy` job.

<img width="767" alt="Screenshot 2025-01-30 at 13 22 06" src="https://github.com/user-attachments/assets/7f2cfa06-bfbf-45e0-934e-ba2b93d1a6cd" />


> If a deployment is already in progress on a particular pipeline it's a good idea to let it finish before pinning the deployment-bag, as pinning will prevent any other deployment-bag version progressing to its next job and ultimately releasing the pipeline lock to allow the now-pinned one to start.

This approach has the disadvantage that it blocks the **whole pipeline** for all apps & components for as long as the pinning is in place. It should be used as **temporary** measure to speed up a roll-back while one of the above, less-severe reversion/roll-back methods is being prepared or making it through the pipeline. Resist the temptation to attempt "failing forward" and preparing a fix while this pinning is in place - rushed fixes have a poor success record and unhurried fixes can stop the whole team from working while they're being prepared.

The advantage of this approach is that it only takes as long as one deployment run (mostly because this exact deployment bag version has already been through the pipeline, it doesn't need testing again).

Once a stage has had its deployment bag pinned using this method, it is often a good idea to propagate the same pinning/unticking back through previous stages of the meta-pipeline so that subsequent deployments to those stages more closely simulate what will happen when that deployment reaches the problematic stage.



### Deploying multiple PRs at once
Sometimes it deployments require merges from more than one repo to be deployed together. 

To do this:
1. Alert people in #govuk-notify-tech that other should not merge into the pipeline while you're deploying. 
2. Pause the `start-deploy` job on the staging pipeline.
3. Merge all of your changes across the relevant repos. 
4. Watch the `pack-bag` job and wait for all your changes to be inputs to the pack-bag. 
5. Unpause the `start-deploy` job and let that packbag deploy. 
6. Once your change has made it to prod you can unpause the pipeline and update #govuk-notify-tech that the pipeline is now unblocked.




## Unpausing / pausing pipeline jobs
Some jobs are paused (shown in blue) and require unpausing before they can be run. If you trigger a new build of a paused job it will hang indefintely, or until it is unpaused.

To unpause a job:

<img src="images/deploying-notify-how-to-unpause.png" width="300"/>

<br><br><br>
To pause a job:<br>

<img src="images/deploying-notify-how-to-pause.png" width="300"/>


## How to delete 'protected' infrastructure
This section does not talk about restrictions enforced by SCPs. 

Some resources have a 'child lock' on them, so they can't be accidentally deleted, such as queues and buckets which is set in our infrastructure.

Hitting this will produce an error
`Error running command 'if [ "${TF_ALLOW_DESTROY}" = "true" ]; then exit 0; else echo 'Destruction has been prevented. Requires "TF_ALLOW_DESTROY=true" environment variable to proceed!'; exit 1; fi': exit status 1. Output: Destruction has been prevented. Requires "TF_ALLOW_DESTROY=true" environment variable to proceed!` ([example job](https://concourse.notify.tools/teams/dev-c/pipelines/deploy-notify/jobs/deploy/builds/865)).

<br>
To override this you must:

1. Announce in [`govuk-notify-tech`](https://gds.slack.com/archives/C03S5QFTWSD) that others must not merge in at present, while you are enabling protected resources to be destroyed. 

Ensure there are no other pack bag inputs bundled with yours. You can pause the deploy job if you wish. 

2. Update the variable `tf_allow_destroy_in_deploy_jobs` to true [here](https://github.com/alphagov/notifications-aws/blob/main/concourse/deploy-notify/scripts/set-pipeline-vars.sh#L280) in `notifications-aws/concourse/deploy/notify/scripts`

3. Set the variable using
```bash
cd path/to/notifications-aws/concourse/deploy/notify/scripts

gds aws notify-deploy-devsecrets -- make <env> set-pipeline-vars
```


> **_NOTE:_**  You will need to do this for both `staging` and `production`. It's recommended to only do `production`'s once you're happy that `staging` has deleted the resources successfully.


4. Once your change has made it to `production` follow steps 2 and 3 again, but setting `tf_allow_destroy_in_deploy_jobs` to false.

5. Unpause the deploy job if you did so. Announce in [`govuk-notify-tech`](https://gds.slack.com/archives/C03S5QFTWSD) that deploys can happen again.
