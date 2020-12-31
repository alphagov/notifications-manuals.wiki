# Concourse

Concourse can be found at https://cd.gds-reliability.engineering/teams/notify/pipelines/info. You need to be on the VPN to access it.

## Secrets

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

## Continuous deployment

more info here