This is a quick way to get extra confidence about a change before merging it.

This process is currently a little awkward on ECS, and it will be until we have properly independent environments for development.

Besides running the relevant tests, the concourse job performing pre-merge CI for a pull-request will also build and upload a "demo" image built for the docker "production" target. You need to find the sha256 of this image:

<img width="1468" alt="Screenshot 2024-03-19 at 13 50 45s" src="https://github.com/alphagov/notifications-manuals/assets/807447/c98fa89e-e937-42df-b60e-14261c1341f3">

It is pushed to a docker repo suffixed with `-demo`, under the `demo-production` tag (using unique tag names would give us an additional garbage collection problem to solve, and referencing images by sha256 is more precise anyway - they should stick around long enough to be used for testing).

Before you start this, it's probably a good idea to warn people in an appropriate slack channel and pause the concourse job for that app's deployment to preview, to avoid having your deployment reverted before you're ready.

<img width="644" alt="Screenshot 2024-03-19 at 16 27 14s" src="https://github.com/alphagov/notifications-manuals/assets/807447/c9912f11-99da-49e2-b695-0c737d52181b">

In the aws console, find the ECS service you would like to replace the app image for:

<img width="1362" alt="Screenshot 2024-03-19 at 13 55 12s" src="https://github.com/alphagov/notifications-manuals/assets/807447/48d691ac-b24e-44ef-a01b-141028ac772a">

Under its `Tasks` tab:

<img width="1373" alt="Screenshot 2024-03-19 at 13 56 05s" src="https://github.com/alphagov/notifications-manuals/assets/807447/45160ae3-3cde-4a4c-9eb1-51e77dfc7a02">

Select the Task Definition revision used by the current ("Primary") deployment:

<img width="1380" alt="Screenshot 2024-03-19 at 13 56 51s" src="https://github.com/alphagov/notifications-manuals/assets/807447/b36b786e-31ad-44df-944c-42b8b41a664b">

We're going to edit the `image` reference of the app's container definition, for which you can see the existing value under the `JSON` tab:

<img width="1353" alt="Screenshot 2024-03-19 at 13 58 00s" src="https://github.com/alphagov/notifications-manuals/assets/807447/4b263b4e-b056-417f-826e-accad011fdb2">

From the `Create new revision` drop-down select `Create new revision with JSON`:

<img width="1376" alt="Screenshot 2024-03-19 at 13 59 06s" src="https://github.com/alphagov/notifications-manuals/assets/807447/41ff8415-e829-4d24-9cfa-652e5813ef2f">

Append `-demo` to the repo name and change the tag-specifying section to `@sha256:<sha256-copied-from-earlier>`:

<img width="851" alt="Screenshot 2024-03-19 at 14 00 05s" src="https://github.com/alphagov/notifications-manuals/assets/807447/da19799f-0a2f-48d2-9d34-fdc1ef649519">

<img width="849" alt="Screenshot 2024-03-19 at 14 01 06s" src="https://github.com/alphagov/notifications-manuals/assets/807447/c06950e5-a3ca-4cde-b2be-fe3ff1f5fb33">

Now this needs to be deployed - from the `Deploy` dropdown choose to update a service:

<img width="1370" alt="Screenshot 2024-03-19 at 14 02 53s" src="https://github.com/alphagov/notifications-manuals/assets/807447/cc9f8408-5b55-4035-96f6-ca7c22b86e96">

Choose the respective service:

<img width="1142" alt="Screenshot 2024-03-19 at 14 04 10s" src="https://github.com/alphagov/notifications-manuals/assets/807447/f0fef585-55c8-4334-9776-0cd24f675ae9">

The rest of the settings for the service should carry over their correct values, but you *might* like to choose to enable the "circuit breaker" for this deployment, which will detect whether the new apps have failed to come up properly and stop the deployment (otherwise a failing deployment will sit trying to restart the new apps for a long time). *Note however* that using this feature may require you to run both the `notify-infra` pipeline job _and_ the app pipeline job to restore the deployment back to its normal state (discussed later).

![Screenshot 2024-03-25 at 12 02 08](https://github.com/alphagov/notifications-manuals/assets/807447/42408714-7b2a-4294-aaa0-25c720522d1e)

Hit `Update`:

<img width="1116" alt="Screenshot 2024-03-19 at 14 04 41s" src="https://github.com/alphagov/notifications-manuals/assets/807447/7eed3314-b390-408c-89a1-56f766cd1484">

Now the fun begins watching the new `Primary` deployment hopefully taking over the service and then the previous `Active` one being shut down. If the deployment fails, you can try deciphering the ECS event listing, finding the task id(s) that failed to start properly and look at their log output - either from the ECS task interface or directly in CloudWatch.

<img width="1377" alt="Screenshot 2024-03-19 at 14 05 26s" src="https://github.com/alphagov/notifications-manuals/assets/807447/7a7d7d09-8114-45da-a02a-4bfe9005a67c">

Once you're done, unpause the preview deployment concourse job and trigger a new run of it - it *should* re-deploy a previous task definition and bring everything back as it should be.

If you made changes to the ECS service other than the image, you may find the app pipeline refusing to deploy over this apparent configuration drift.

![Screenshot 2024-03-25 at 17 05 13](https://github.com/alphagov/notifications-manuals/assets/807447/be1a3441-63b6-4a6f-88e1-19ccc505b8e2)

In this case you should probably be able to re-run the respective `notify-infra` job preview and it will restore that configuration. At which point you should be able to run the app pipeline successfully.