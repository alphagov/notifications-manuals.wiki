# Overview

This document provides instructions on how to perform an emergency rollback. For non-severe issues, PRs should be submitted as normal.

These processes should primarily be done in production but can be practiced in other environments.

# Rollback by Concourse

To rollback, you can pin the [deployment-bag](https://concourse.notify.tools/teams/production/pipelines/deploy-notify/resources/deployment-bag) to a previous release. Simply select the release you want to pin to. In most cases, it will be the 2nd on the list. If you want to check different tags to see what images they are using, you can check the [deployment-bag repo](https://github.com/alphagov/notifications-deployment-bag-live/tags).

After pinning the release of the deployment-bag you want, simply [start a new deploy](https://concourse.notify.tools/teams/production/pipelines/deploy-notify/jobs/start-deploy).


# Manual Docker Image Rollback

The manual way to rollback an app without a full new app release is to log in to the AWS console as admin and roll back the Task Definition of the ECS Service corresponding to the app in question via clickops.

This may be needed in situations where a Concourse change has been made and Concourse has removed its deployment-bag history.

Ensure you pause the [production pipeline](https://concourse.notify.tools/teams/dev-b/pipelines/deploy-notify/jobs/start-deploy) before doing any manual interventions.

To do this, you can list Task Definitions from the top-level ECS page:

<img width="1313" alt="Screenshot 2024-07-25 at 09 52 32" src="https://github.com/user-attachments/assets/fa27bf77-75c3-4993-9078-8cf1fe9ca0d3">

When choosing the Task Definition revision, you will probably need to change the listing's "Filter status" dropdown to show "Inactive" revisions, otherwise the most recent revisions won't be visible.

<img width="1313" alt="Screenshot 2024-07-25 at 09 55 38" src="https://github.com/user-attachments/assets/6b0c5ccc-f14e-4150-afff-def7c3d52d03">

Once you've chosen a revision to roll back to, you'll need to "Create a new revision" based on it:

<img width="1653" alt="Screenshot 2024-07-25 at 10 06 08" src="https://github.com/user-attachments/assets/1676e57d-415e-4bea-be7f-4bd3e001fe90">

<img width="1080" alt="Screenshot 2024-07-25 at 10 08 43" src="https://github.com/user-attachments/assets/f0c041f0-4a87-4178-893b-c58c67bececb">

Once you've created the new revision the procedure to deploy it will be the same as in [Deploying a demo app image to preview before merging](https://github.com/alphagov/notifications-manuals/wiki/Deploying-a-demo-app-image-to-preview-before-merging)

<img width="1672" alt="Screenshot 2024-07-25 at 12 03 03" src="https://github.com/user-attachments/assets/5bf11e4c-43bc-483f-b3d0-6bf7ce3101e4">
