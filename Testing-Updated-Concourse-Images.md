This page describes how to build and test new non-app images within Concourse, as there is no ready-to-go pipeline for this process. App images have an existing mechanism for test images and are not addressed in this page

> **_NOTE:_** Our Concourse workers run on x86 architecture. You must ensure your locally built images build with this architecture too.

## notify-aws-image

1. Go to and make the changes to notify-aws-image.Dockerfile. Post a message on Slack that you will be tweaking this pipeline.
```bash 
cd/path/to notifications-aws/concourse/docker
```
<br>

2. Check your image can build locally and push the image if you can build successfully to a new branch.
```bash
docker build -f notify-aws-image.Dockerfile .
```
<br>

3. Go to:
```bash
notifications-aws/concourse/build-notify
```

4. Update `build-notify.yml` and then push your changes. 

[Here](https://github.com/alphagov/notifications-aws/blob/main/concourse/build-notify/build-notify.yml#L91)
```bash
resources:
- <<: *git-resource
  name: notifications-aws
  check_every: 5m
  source:
    private_key: ((notifications-aws-repo-private-key))
    uri: git@github.com:alphagov/notifications-aws.git
    branch: modernise-aws-image     # Add this line and add your branch name
```

[Here](https://github.com/alphagov/notifications-aws/blob/main/concourse/build-notify/build-notify.yml#L690)

You **must** set the tag_prefix, else your experimental image will be used in the others' pipelines.
```bash
#   - <<: *put-production-image.   # Replace this section with the below
#     resource: notify-aws-image
  
  - put: production-image
    resource: notify-aws-image
    inputs: all
    no_get: true
    params:
      image: production-image/image.tar
      additional_tags: image-tag/image-tag.txt
      tag_prefix: test-image-v1- # Whatever you want your test tag to be
```
<br>

5. Set the pipeline: 
```bash
make set-pipeline
```
<br>

6. Go to Concourse, [final-image-builds.build.notify deployment group](https://concourse.notify.tools/teams/final-image-builds/pipelines/build-notify?group=deployment) and run the `notifications-aws` job to ensure your branch is being picked up by pipeline. 

<br>
If it is, build your new image by running `build-notify-aws-image`.
<br><br>


7. Set the pipeline back to what it was before your changes
```bash
make reset-pipeline-to-main
```
<br>

8. Change the `notify_aws_image_repo_tag_regex` parameter for your env to. Then run your deploy pipeline, which will pick up this new image.
```
^<your-tag>-*
```