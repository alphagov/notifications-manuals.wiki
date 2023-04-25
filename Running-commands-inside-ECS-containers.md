## Introduction to ecs containers
Notify App runs on containers deployed on AWS ECS.
These are serverless containers running in ecs clusters like this:

```
https://eu-west-1.console.aws.amazon.com/ecs/v2/clusters/notify/services?region=eu-west-1
```

## Running commands inside containers
Sometimes it is necessary/desired to go into a running container for debugging purpose.

you can connect to your container by accessing the script on this folder:
```
https://github.com/alphagov/notifications-aws/blob/main/scripts/ecs-exec/ecsexec.sh
```

Instructions:
```
ECS exec into Ecs Containers

If you need to troubleshoot a container from within it

Run this script to connect directly to an ecs service container.

Requires the service name of the service you want to connect to (like api, antivirus, admin, etc)

run the command '''gds aws $env -- ./ecsexec.sh''' being on the same path as the script

#example:
   gds aws notify-preview-admin -- ./ecsexec.sh 

Enter the service name, press Enter  and use you Yubikey.

you should be directed to your container on /home/vcap/app#
```

Hopefully you will get connected to the container


<img width="639" alt="Screenshot 2023-04-04 at 11 21 23" src="https://user-images.githubusercontent.com/6034131/229762979-1730bac6-6cf2-4d57-9af7-b7aad34416c8.png">


## Troubleshooting
If you cannot get connected a good first step is to analyse if the setup in your machine and the container is done

### 1. Verify if you have awscli

### 2. Check you have session manager plugin installed
```
$ session-manager-plugin
The Session Manager plugin was installed successfully. Use the AWS CLI to start a session.
```

