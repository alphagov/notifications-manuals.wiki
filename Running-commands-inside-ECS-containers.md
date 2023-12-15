## Introduction to ecs containers
Notify App runs on containers deployed on AWS ECS.
These are serverless containers running in ecs clusters like this:

```
https://eu-west-1.console.aws.amazon.com/ecs/v2/clusters/notify/services?region=eu-west-1
```

## Running commands inside containers
Sometimes it is necessary/desired to go into a running container for debugging purpose.

you can connect to your container by accessing the script:

[ecs-exec.sh](https://github.com/alphagov/notifications-aws/blob/main/scripts/ecs-exec/ecs-exec.sh)


If you need to troubleshoot a container from within it

Run the script to connect directly to an ecs service container from your laptop.

Requires the service name of the service you want to connect to (like api, antivirus, admin, etc)

In your terminal, go into notifications-aws repo, and into scripts/ecs-exec folder. From there, run the command `gds aws <environment-name> -- ./ecs-exec.sh`

#example:
```
   gds aws notify-preview-admin -- ./ecs-exec.sh 
```
Enter the service name, press Enter  and use you Yubikey.

you should be directed to your container on /home/vcap/app#

You will get connected to the container



## Troubleshooting
If you cannot get connected a good first step is to analyse if the setup in your machine and the container is done

### 1. Verify if you have awscli

### 2. Check you have session manager plugin installed
```
$ session-manager-plugin
The Session Manager plugin was installed successfully. Use the AWS CLI to start a session.
```

