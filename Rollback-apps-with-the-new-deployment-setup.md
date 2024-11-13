We in the process of updating the [Concourse deployment pipelines](https://concourse.notify.tools/). In the future, they will now use the deployment-bag resource to track app versions as they are created, tested and deployed across the environments. This allows for a straightforward process to rollback as previous deployment-bag versions can be pinned and re-deployed.

In `deploy-notify` pipelines, here is the `deploy` pipeline:

![image](https://github.com/user-attachments/assets/d99ee6a3-7bc3-4221-b74c-b84fc684e90a)

Here is the `pack-bag` pipeline:
`python-client-tests-image` is currently pinned and won't be updated in this environment.

![image](https://github.com/user-attachments/assets/671f5d74-f323-429f-b7c0-fd118156ecfc)

Individual apps or previous bag deployments as a whole can be pinned in Concourse. This requires at least the `pipeline operator` role.

![image](https://github.com/user-attachments/assets/60c468e9-d229-4a30-bb37-5ee633f5aae8)

Click the pin icon on a previous version:

![image](https://github.com/user-attachments/assets/228ca3c3-9e4a-4330-886d-838a5ef5248a)

This will not redeploy immediately, the pack-bag job must be manually repacked using the `trigger a new build` button on the `pack-bag` job. This will then go on to trigger the bag deployment.

![image](https://github.com/user-attachments/assets/4012f69f-d85a-4eac-b323-a1100ea8abb8)

If reverting to a previous bag version, the start-deploy job can be manually triggered once the previously deployed bag has been pinned.

You can check the image digest being run in the AWS Console to confirm the rollback has completed. This is visible from the ECS Task container overview. For example, a snippet image below.

![image](https://github.com/user-attachments/assets/c4ff9152-c186-47f4-992e-bc6a3eecaf89)

