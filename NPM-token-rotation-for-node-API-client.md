## notifications-node-client NPM token rotation

As of October 2025 npm now uses granular access tokens which expire every 90 days. As such we have decided it only makes sense to renew the token when required.

The token is stored in [notifications-credentials](https://github.com/alphagov/notifications-credentials) at

```
notify-pass credentials/npm/auth-token
```

To log into the [npm portal](https://www.npmjs.com/login) use the username in this entry (not the email address):

```
notify-pass credentials/npm/user
```

Authenticate using the password at:

```
notify-pass credentials/npm/password
```

Use the MFA code like this:

```
notify-pass show credentials/npm/2fa-key | python -c "import sys, pyotp; print(pyotp.TOTP(sys.stdin.read().strip()).now())" | pbcopy
```

Follow the instructions at the link below to renew the token and generate a new secret token which you will store in notifications-credentials. Use these options when asked:

Token name: notifycicd\<month>\<year> <br>
Description: cicd token <br>
Choose to Bypass two-factor authentication <br>
Allowed IP range: Add all the IP ranges specified in [this file](https://github.com/alphagov/notifications-aws/blob/main/terraform/modules/valid-ips/main.tf#L1) <br>
Packages and scopes: All packages <br>
Organizations: No access <br>
Choose the maximum expiry time frame (90 days) <br>

https://docs.npmjs.com/creating-and-viewing-access-tokens


Once you have the new secret token, create a new branch on notifications-credentials, update the token like this:

```
git checkout -b rotating-npm-token
```

```
notify-pass edit credentials/npm/auth-token
```

Raise a PR to the [notifications-credentials repo](https://github.com/alphagov/notifications-credentials) to get the new token into the main branch.

After the PR has been merged, retry releasing the client using the [api-clients node-client pipeline.](https://concourse.notify.tools/teams/notify/pipelines/api-clients?group=node-client)