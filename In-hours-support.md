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
  - Lucene
    - Messages with errors and exceptions: `status: [500 TO 599] OR levelname: ERROR`
    - Messages from Logit with `*-critical` in the subject.
    - Messages from Logit with template-preview post-sanitise filesize too big: `message: "template-preview post-sanitise filesize too big" and levelname: "error"`
  - DQL format
    - Messages with errors and exceptions: `(status >= 500 and status <= 599) or levelname: "ERROR"`
    - Messages from Logit with `*-critical` in the subject: `subject: *-critical*`
    - Messages from Logit with template-preview post-sanitise filesize too big: `message: "template-preview post-sanitise filesize too big" and levelname: "error"`

- Monitor Grafana for unusual patterns
  - [Notify service health](https://grafana.notifications.service.gov.uk/d/service-health)
  - [SMS providers](https://grafana.notifications.service.gov.uk/d/sms-providers)
  - [Email](https://grafana.notifications.service.gov.uk/d/email)
  - [SLO and error budgets](https://grafana.notifications.service.gov.uk/d/slos)

- Help out with any incidents that occur.
  - Senior devs currently get all PagerDuty alerts, but may ask you to step in.

## At the end of the day

- Nothing, go home!