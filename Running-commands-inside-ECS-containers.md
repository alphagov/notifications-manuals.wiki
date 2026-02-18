## Introduction to ecs containers
Notify App runs on containers deployed on AWS ECS.
These are serverless containers running in ecs clusters like this:

```
https://eu-west-1.console.aws.amazon.com/ecs/v2/clusters/notify/services?region=eu-west-1
```

## Connecting to a container in ECS

You can connect to any container by cloning the notifications-aws repo, following the instructions in the [README](https://github.com/alphagov/notifications-aws/blob/main/scripts/ecs-exec/README.md#installation) and then running the [ecs-exec.sh](https://github.com/alphagov/notifications-aws/blob/main/scripts/ecs-exec) script (at path `notifications-aws/scripts/ecs-exec`).

```
gds-cli aws notify-staging-admin -- ./ecs-exec.sh
```

You will be prompted to pick which container to connect to.


## Troubleshooting

### 1. Verify if you have awscli

### 2. Check you have session manager plugin installed
```
$ session-manager-plugin
The Session Manager plugin was installed successfully. Use the AWS CLI to start a session.
```

