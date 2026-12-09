## notifications-node-client NPM token rotation


UPDATE: As of January 2027 the below may not work because NPM are restricting auth tokens that bypass MFA. There is a ticket to address this: https://trello.com/c/1vLvZGUl/658-update-node-client-publishing-pipeline-to-deal-with-staged-publishing

As of October 2025 npm now uses granular access tokens which expire every 90 days. As such we have decided it only makes sense to renew the token when required.

The token is stored in [notifications-credentials](https://github.com/alphagov/notifications-credentials) at

```
notify-pass credentials/npm/auth-token
```

To log into the [npm portal](https://www.npmjs.com/login) use the username in bitwarden 
"NPM (Node Package Manager)" (not the email address):

https://www.npmjs.com/login

Follow the instructions at the link below to renew the token and generate a new secret token which you will store in notifications-credentials:

https://docs.npmjs.com/creating-and-viewing-access-tokens

Use these options when asked:

Token name: notifycicd\<month>\<year> <br>
Description: cicd token <br>
Choose to Bypass two-factor authentication <br>
Allowed IP range: Add the IP ranges specified in the "output" and "ci_egress_ip" blocks of [this file](https://github.com/alphagov/notifications-aws/blob/main/terraform/modules/valid-ips/main.tf#L1) <br>
Packages and scopes: All packages <br>
Organizations: No access <br>
Choose the maximum expiry time frame (90 days) <br>



Once you have the new secret token, create a new branch on notifications-credentials, update the token like this:

```
git checkout -b rotating-npm-token
```

```
notify-pass edit credentials/npm/auth-token
```

Raise a PR to the [notifications-credentials repo](https://github.com/alphagov/notifications-credentials) to get the new token into the main branch.

After the PR has been merged, retry releasing the client using the [api-clients node-client pipeline.](https://concourse.notify.tools/teams/notify/pipelines/api-clients?group=node-client)