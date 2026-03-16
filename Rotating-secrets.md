* [API key for our apps to talk to our API](#API-key-for-our-apps-to-talk-to-our-API)
* [API key for our apps to talk to document download API](#API-key-for-our-apps-to-talk-to-document-download-API)
* [API key for our apps to talk to template preview](#API-key-for-our-apps-to-talk-to-template-preview)


## API key for our apps to talk to our API

For our applications to talk our API they must use one of the API keys found in `internal_client_api_keys` in `credentials/<env>/ssm/`. If you want to rotate these keys then you should:

1. Add the new secret to `credentials/<env>/ssm/internal_client_api_keys`
2. Deploy the API so it now allows apps to auth with the new secret
3. Change e.g. `credentials/staging/ssm/admin_client_secret` to be the new secret
4. Deploy the affected apps e.g. document-download-frontend and the admin app
5. Remove the old secret from `credentials/<env>/ssm/internal_client_api_keys`
6. Deploy the API to preview and then run functional tests for all the other apps (antivirus, document download etc) to check they can still talk to the API. If so, you can then continue to deploy the API to production

## API key for our apps to talk to document download API

For our applications to talk to the document download API they must use one of the API keys found in `auth_tokens` in `credentials/<env>/ssm/`. If you want to rotate these keys then you should:

1. Add the new secret to `credentials/<env>/ssm/auth_tokens` using a `:` separated list, for example `secret1:secret2`
2. Deploy the document download API so it now allows apps to auth with the new secret
3. Change `credentials/<env>/ssm/document_download_api_key` and `DOCUMENT_DOWNLOAD_API_KEY` in `credentials/functional-tests/<env>-functional` to be the new secret
4. Deploy the API
5. Remove the old secret from `credentials/<env>/ssm/auth_tokens`
6. Deploy the document download API to preview and then run functional tests for all the other apps (admin, api, document download, antivirus) to check they can still talk to the document download API. If so, you can then continue to deploy the document download API to production

## API key for our apps to talk to template preview

For our applications to talk to the template preview they must use one of the API keys found in `template_preview_internal_secrets` in `credentials/<env>/ssm`. If you want to rotate these keys then you should:

1. Add the new secret to `credentials/<env>/ssm/template_preview_internal_secrets`
2. Deploy template preview so it now allows apps to auth with the new secret
3. Change `template_preview_api_key` in `credentials/<env>/ssm`
4. Deploy the API and the admin apps
5. Remove the old secret from `credentials/<env>/ssm/template_preview_internal_secrets`
6. Deploy template preview to preview and then run functional tests for the admin app and api to check they can still talk to template preview. If so, you can then continue to deploy template preview to production

## Rotating API Key for sending app logs to Logit

This is achievable without downtime.

From the Logit stack's settings, go to the "Endpoints" page and hit "Add API Key" under "HTTPS API endpoint details":

<img width="450" alt="Screenshot 2026-02-20 at 12 46 50" src="https://github.com/user-attachments/assets/32b0d2e5-21e1-446c-a0f5-8f5a16d3845a" />

Open a PR to notifications-credentials, updating `credentials/<environment-name>/logit/api_key` with the new api key for each affected environment (some Logit stacks have several environments sending logs to them) and get it merged.

Run `scripts/upload-credentials/upload-credentials.sh` (from the `notifications-aws` repo) against the affected environments (remember, these credentials are uploaded to the environment's aws account, not the notify-deploy account).

(Re-)run the `deploy` job of that environment's pipeline - the secret is read from the parameter store by terraform when it runs and provided to the lambda as a standard environment variable (no, this is not ideal).

After checking we're still getting **app** logs through to Logit, delete the old API key from the Logit control panel:

<img width="450" alt="Screenshot 2026-02-20 at 12 45 18" src="https://github.com/user-attachments/assets/fa6e3663-f24c-4007-8c53-94947c930a5d" />

<img width="450" alt="Screenshot 2026-03-02 at 11 52 39" src="https://github.com/user-attachments/assets/bd421dd4-6c5c-469e-9c44-0bae743abdf5" />

## AWS Access Key to allow Logit to fetch Cloudfront logs from our S3 buckets

In theory this should be zero-downtime, but in practise switching the keys in logit doesn't always go smoothly. However, there shouldn't be any danger of permanent log loss even in the worst case scenario.

For an environment, somehow assume a working terraform shell (my favourite way is to `fly hijack` the `deploy-infra-terraform` task and manually initialise the shell by copy-pasting the first few commands of the task up to the `terraform init`). Then detach the currently provisioned access key from the terraform state using:

`terraform state rm 'module.logit_user_cloudfront.aws_iam_access_key.iam_user_key["logit_cloudfront_<env-name>"]'`

After this, re-run the `deploy` concourse job, during which terraform will provision a new access key to replace the detached one. The new key's credentials will be stored in the parameter store variables `/notify/<env-name>/apps/logit/generated/logit_cloudfront_<env-name>/access_key` and `/notify/<env-name>/apps/logit/generated/logit_cloudfront_<env-name>/access_key`. Set these values as the "Access Key ID" and "Secret Access Key" for all the S3 buckets configured as inputs for the environment's stack.

<img width="450" alt="Screenshot 2026-03-06 at 17 16 18" src="https://github.com/user-attachments/assets/8d3a6b13-8861-48e9-bc03-f4e19a41ebe7" />

<img width="450" alt="Screenshot 2026-03-06 at 17 19 42" src="https://github.com/user-attachments/assets/e7199f39-3745-4fac-84a5-4966fbf177fd" />

Once you're confident the stack is still receiving Cloudfront logs, can see the new access key being used in the AWS IAM console and the old access key not being used for some time (check this - do not take it for granted because sometimes logit needs to have its stack restarted or other manual intervention before it will successfully and exclusively be using the new key), delete the old access key manually.

<img width="450" alt="Screenshot 2026-03-09 at 14 08 15" src="https://github.com/user-attachments/assets/dea9922d-8946-47d9-b550-6dc049267f06" />


# WIP
## Rotating MFA codes for SMS providers
Time-based one time passcodes (TOPTs) are generated using a seed key stored in the `notifications-credentials` repos. This is used to derive the OTP required to log into the SMS providers' UI. Seed keys must not be associated with a mobile authenticator app. 

This section is written as if MFA does not exist on the account you're trying to log into. If it does then go to the Logging into the UI **link here** section for instructions on how to do this.

### Firetext
[Log into Firetext](https://app.firetext.co.uk/), then click on the cog, then `2FA` under `My Settings`.

The next steps vary depending on whether MFA already exists:

1a. MFA exists: 
Disable the existing MFA by entering your password and a 2FA Code and click `Save Changes`. This will **immediately** remove your MFA and cannot be undone.

<img src="images/Rotating-secrets-removing-firetext-mfa.png" width="300"/>


<br><br>
1b. MFA does not exist: 
You can then enable 2FA, which will generate a QR code, containing the seed key. Take a screen grab of this seed key. 
<br><br>

<img src="images/Rotating-secrets-firetext-enable-mfa.png" width="300"/>

2. Go to [https://zxing.org/w/decode.jspx](https://zxing.org/w/decode.jspx) and upload the picture of the QR code. 

3. This will decode the image and give you the seed key and the backup
 
4. In `notifications-credentials` edit the `notifications/firetext.gpg` credential and replace the seed key and backup code (labelled `OTP`, `Recovery key`) for the appropriate env with the new key. 

5. Commit and merge this change in. 




## Rotating SMS Provider API Keys

This section assumes knowledge of the [notifications-credentials repo](https://github.com/alphagov/notifications-credentials), how to force ECS to do new deploys and that the rotation is for the `production` environment.

It does not talk about testing the key in different envs first, it is assumed sensible practice is being followed. The steps for rotating the key are applicable to all envs.


### Firetext 
This API key can be rotated with zero downtime.

#### Logging into the UI
`notifications-credentials/credentials/firetext.gpg` contains the login details for all envs.


You will need to generate an OTP when [logging into Firetext](https://app.firetext.co.uk/). To do this, decrypt the secret, which will give you something like this:

```bash
notify-pass show credentials/firetext                                                                      
# Other envs omiited for brevity

Development environments
------------------------
Email: notify-provider-accounts+firetext-dev@digital.cabinet-office.gov.uk
Password: Omitted
API key: Omitted
OTP: NRVWS2TVNB4WQZ3GOR4XK2TJNNXWY23KNBTXI6LIOVVGS23JOV4Q==== # Made up for this example
Recovery key: Omitted
```

Then generate a 6 digit OTP from the seed secret listed above as OTP

```bash
pip install pyotp
python -c 'import pyotp; print(pyotp.TOTP("<yourOTPkey here>").now())' | pbcopy
```

e.g.

```bash
python -c 'import pyotp; print(pyotp.TOTP("NRVWS2TVNB4WQZ3GOR4XK2TJNNXWY23KNBTXI6LIOVVGS23JOV4Q====").now())' | pbcopy

# paste 526762
```
<br>

#### Generating a new API key
1. Go to settings > cog in top right corner > API > Add Key

<img src="images/rotating-secrets-new-api-key-fire-text-flow.png" width="200"/>


#### Rotating the API key
You must then edit the existing secret in the `notifications-credentials` repo, using the instructions [here](https://github.com/alphagov/notifications-credentials?tab=readme-ov-file#decrypt-and-change-credentials) and merge the change in. The credential can be found under the `notifications-credentials/credentials/<env-name>/ssm/firetext_api_key` path.

The ECS tasks then need rotating to force them to use the new API key which can be done in one of 2 ways: 

1. (Recommended) a new deployment will rotate all existing workers and force them to use the new key. 
2. Forcing a new deployment for the following services. 
   AWS console > ECS > `notify` cluster > 
	1. for `dev` envs `api-worker`, `api-web`   
	2. for `staging` and `prod`:  
    - api-web
    - api-worker-internal 
    - api worker jobs
    - api worker letters
    - api-worker-periodic
    - api-worker-receipts
    - api-worker-report-requests-notifications 
    - api-worker-reporting, 
    - api-worker-research,   
    - api-worker-retry-tasks
    - api-worker-sender 
    - api-worker-sender-letters
    - api-worker-service-callbacks
    - api-worker-service-callbacks-retry
<br><br>

<img src="images/rotating-secrets-force-new-deployment-ecs.png" width="300"/>

<br><br><br>
3. (Optional) You can check that the new task definition is being used by exec'ing onto the new container./

   ```bash
   gds aws notify-<env name>-admin -- aws ecs execute-command --cluster notify --task <task-name>  --container <service name> --interactive --command '/bin/sh'
   ```   
   
   Then checking the env vars for the new API key
   
   ```bash 
   env | grep FIRETEXT_API_KEY
   ```


#### Removing the old API key

Once you are happy your new API key is being used successfully, you should initially deactivate (not delete) your old API key by clicking the cog icon next to the old API key, setting the status to off and clicking Save Changes. 

<br>
<img src="images/rotating-secrets-deactivate-api-key.png" width="230"/>
<br><br>


After a period of at least a month of using your new API key with the old one deactivated you can safely delete the old key. 
Click on the bin icon of the disabled API key and click Remove Key. Deleted keys cannot be recovered.






### MMG
1. Decrypt the MMG creds
   
```bash
cd path/to/notifications-credentials
pass credentials/mmg
```
<br>

2. Log into the relevant MMG account using the creds and go to the `Services` tab.
<br>

3. Under `Create New API Connection:` set: 
	- The `API Group Name:` to the environment (`Dev` | `Staging` | `Prod`).
	- The `API Account Type` to `Live`. 
	- The `Delivery Receipt URL:` to one of the following, depending on the env:
		- `Dev`     - `https://api.notify.works/notifications/sms/mmg`
		- `Staging` - `https://api.staging-notify.works/notifications/sms/mmg`
		- `Prod`    - `https://api.notifications.service.gov.uk/notifications/sms/mmg`
	- Click `Create API Connection`. 

<br>	  
An active API key has now been created.
<br><br>

<img src="images/rotating-credentials-mmg-create-new-key.png" width="150"/>
  
<br>

4. You will then be given your `Username` and `Password` for this API connection. 

You must add them to the `credentials/mmg` credential now, as you will not be shown these details again. You must generate your API key using this info and add it to the same credential. You can do this by adding your integration name and password to the below code and running it.

<br>
<img src="images/rotating-credentials-generate-mmg-api-key.png" width="300"/>
<br><br>


   
```bash
echo -n 'integration-name:password' | openssl base64

e.g. 

echo -n 'MMG_cabo1721_2:e7awwbX2i5KjUhI' | openssl base64

TU1HX2NhYm8xNzIxXzI6ZTdhd3diWDJpNUtqVWhJ <-- This is the API key
```

5.  You must then edit the existing secret in the `notifications-credentials` repo, using the instructions [here](https://github.com/alphagov/notifications-credentials?tab=readme-ov-file#decrypt-and-change-credentials) and merge the change in. The credential can be found under the `notifications-credentials/credentials/<env-name>/ssm/mmg_api_key` path.

6. Raise a PR for the changes and merge them in. 

#### Rotating the API key
The ECS tasks then need rotating to force them to use the new API key which can be done in one of 2 ways: 

1. (Recommended) a new deployment will rotate all existing workers and force them to use the new key. 
2. Forcing a new deployment for the following services. 
   AWS console > ECS > `notify` cluster > 
	1. for `dev` envs `api-worker`, `api-web`   
	2. for `staging` and `prod`:  
    - api-web
    - api-worker-internal 
    - api worker jobs
    - api worker letters
    - api-worker-periodic
    - api-worker-receipts
    - api-worker-report-requests-notifications 
    - api-worker-reporting, 
    - api-worker-research,   
    - api-worker-retry-tasks
    - api-worker-sender 
    - api-worker-sender-letters
    - api-worker-service-callbacks
    - api-worker-service-callbacks-retry
<br><br>

<img src="images/rotating-secrets-force-new-deployment-ecs.png" width="300"/>

<br><br><br>
3. (Optional) You can check that the new task definition is being used by exec'ing onto the new container.

```bash
gds aws notify-<env name>-admin -- aws ecs execute-command --cluster notify --task <task-name>  --container <service name> --interactive --command '/bin/sh'
```   

Then checking the env vars for the new API key

```bash 
env | grep MMG_API_KEY
```
<br>

#### Removing the old API key

Once you are happy your new API key is being used successfully, you should initially disable (not delete) your old API key by clicking `Service` > `Modify` on the key you want to disable > change `API status` to `Disabled`, click `Update API`.

<br>
<img src="images/rotating-credentials-mmg-disable-api-key.png" width="300"/>
<br><br>

After a period of at least a month of using your new API key with the old one disabled you can safely revoke the old key. 
Go to `Service` > `Modify` on the key you want to disable > click `Revoke API`.


