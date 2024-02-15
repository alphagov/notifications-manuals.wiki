Sometimes we need to deploy a prototype to production so it can be used during User Research sessions.

To do it, you will need to go to the notifications-admin repo and then:

```
git checkout <prototype-branch-name>
npm run build  # makes sure environment variables are set up
make production cf-deploy-prototype  # remember to have latest credentials repo version before you run this
```

Remember to also send out a security notification to `#cyber-security-notifications` Slack channel. To do it, go to the channel, click Workflows bookmark in top left corner, and then "Action notification". Fill in the details and get the designer or another developer on the team to accept.