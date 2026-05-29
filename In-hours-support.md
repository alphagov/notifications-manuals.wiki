Our working days are Monday to Friday, 9:30am to 5:30pm, excluding bank holidays.

- It's OK if you start or leave a bit earlier or later. 
- You're not expected to be there 100% of the time – you should stop for lunch!
- Find someone to step in if you're going to be away for a while.

## At the start of the day

- Update the channel description in #govuk-notify.

## While you're on support

- Monitor X Gov Slack and respond to technical questions.
  - You can optionally respond to non-technical questions, or @ someone else in the team.
  - Find [guidance on how to run the X Gov Slack channel](https://github.com/alphagov/notifications-manuals/wiki/How-to-run-the-X-Gov-Slack-channel).

- Monitor GDS Slack for any alerts.
  - #govuk-notify-release channel
  - #govuk-notify-incident channel

- Monitor Zendesk for any new or updated technical tickets.
  - We have [guidance for how we process Zendesk tickets](https://github.com/alphagov/notifications-manuals/wiki/How-to-use-Zendesk).

- Monitor emails to notify-support@
  - Messages from users (encourage them to use our support form!).
  - Messages from AWS SNS with `critical` in the subject.
  - Messages from cronitor.io

- Monitor errors and exceptions we get, either through email notifications or on Kibana. 
  - Messages with errors and exceptions: `status: [500 TO 599] OR levelname: ERROR`
  - Messages from Logit with `*-critical` in the subject.
  - Messages from Logit with `template-preview post-sanitise filesize too big` in the message and `levelname=error`

- Monitor Grafana for unusual patterns
  - [Notify service health](https://grafana.notifications.service.gov.uk/d/8b963b65-2c41-4f9e-b8a1-115bd40e1639/notify-service-health)
  - [SMS providers](https://grafana.notifications.service.gov.uk/d/67759c68-0615-49d4-b3df-1266bc0f2c9c/sms-providers)
  - [Email](https://grafana.notifications.service.gov.uk/d/c4dafcce-ffbb-415b-aefe-5e92f2b77c89/email)
  - [SLO and error budgets](https://grafana.notifications.service.gov.uk/d/6bfacea3-1e08-4de7-888c-371dc3e4e875/slos-and-error-budgets)

- Help out with any incidents that occur.
  - Senior devs currently get all PagerDuty alerts, but may ask you to step in.

## At the end of the day

- Nothing, go home!