* [API key for our apps to talk to our API](#API-key-for-our-apps-to-talk-to-our-API)

## API key for our apps to talk to our API

For our applications to talk our API they must use one of the API keys found in `API_INTERNAL_SECRETS` in `credentials/<env>/paas/environment_variables`. If you want to rotate these keys then you should:

1. Add the new secret to `API_INTERNAL_SECRETS` in `credentials/<env>/paas/environment_variables`
2. Deploy the API so it now allows apps to auth with the new secret
3. Change `ADMIN_CLIENT_SECRET` in `credentials/<env>/paas/environment_variables` and `credentials/<env>/document-download/paas-environment` to be the new secret
4. Deploy document-download-frontend and the admin app
5. Remove the old secret from `API_INTERNAL_SECRETS` in `credentials/<env>/paas/environment_variables`
6. Deploy the API to preview and then run functional tests for all the other apps (antivirus, document download etc) to check they can still talk to the API. If so, you can then continue to deploy the API to production