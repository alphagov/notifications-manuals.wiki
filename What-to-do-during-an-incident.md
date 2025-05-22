# Table of contents

* [Security incidents and data breaches](#security-incidents-and-data-breaches)
* [Normal incidents](#normal-incidents)
* [After the incident](#after-the-incident)
* [Escalate to someone senior for help](#escalate-to-someone-senior-for-help)
* [Severity of incidents](#severity-of-incidents)
* [Common incidents and how to tackle them](#common-incidents-and-how-to-tackle-them)
* [Guidance and links](#guidance-and-links)




## Security incidents and data breaches

You should follow the normal process below but you also need to follow the [GDS guidance](https://sites.google.com/a/digital.cabinet-office.gov.uk/gds/working-at-gds/security/cabinet-office-security-breach-policy) and specifically:

1. If the incident is related to cyber security then you should [report this to the Cyber Security team](https://sites.google.com/cabinetoffice.gov.uk/cybersecurity/report-an-incident) as soon as possible.

2. If the incident involves a data breach it should be reported to the GDS Privacy team at gds-privacy-office@digital.cabinet-office.gov.uk. 

3. If the incident involves a data breach it should be reported to the Cabinet Office Data Protection Officer at dpo@cabinetoffice.gov.uk. This doesn't need to be done until we've reached a conclusion of what data has been lost. Check with the GDS Privacy team as they might do this on our behalf.

4. If the incident involves spamming or phishing from our platform inform NCSC at [report@phishing.gov.uk](mailto:report@phishing.gov.uk) after you have gathered information on who and what was sent.  

You may need to do just one of these or you may need to do all of them depending on the incident.

We also suggest you include the GDS Information Assurance team (gds-information-assurance@digital.cabinet-office.gov.uk) in either situation.

## Normal incidents

It's better to assume something is an incident and start documenting it early.

1. Nominate an incident lead and comms lead and write their names in slack:
   - The incident lead should prioritise technical investigation and fixes.
   - The comms lead should be responsible for communicating the incident to both our users and internal stakeholders.
   - The comms lead should ensure events are well documented in an incident report.
   - The comms lead may decide to delegate note taking in the incident report to another team member if they have too much to do.
   - If an incident is severe or high profile, ask a product manager or designer to help with public comms.

2. Comms lead to begin note taking in a Google Doc and share in #govuk-notify-incident:

   - [Incident template](https://docs.google.com/document/d/1YDA13RU6wicXoKgDv5VucJe3o_Z0k_Qhug9EJC_XdSE/edit)
   - [Previous incidents](https://drive.google.com/drive/folders/1Fb_ElpinEomHevmCqeXL0f5ZGzbx5IrE)

3. Join the [standing incident Meet](https://meet.google.com/aiz-ocom-reo) and remind people you're in there:

   - Only the comms lead and the incident lead _need_ to be in the Meet.
   - Other people can listen in for info or if one of the incident people asks for help. Having a standing Meet allows people to join easily and find where the discussion is happening

4. Comms lead to update Statuspage if necessary.

   - [Guidance for how to use StatusPage](How-to-use-statuspage) 

5. Once the incident investigation is in a good state and we understand the impact the comms lead should notify GDS stakeholders about the incident. You should assume the readers have minimal knowledge of Notify so make sure in your email you are clear about what the user impact is in plain english. Comms to our users should take priority over comms to GDS stakeholders.

   - Send details of the incident to the dsp-incidents@digital.cabinet-office.gov.uk and the gds-technical-incidents@digital.cabinet-office.gov.uk groups, and CC notify-support@ email address for reference.
   - Optional: post in #incident if it would help other parts of GDS to know about it.

## After the incident
After the incident, the incident lead should:

- Have a meeting to review the report (within 1 week).  
- Ask a tech lead to update the [DSP Monthly Incident Review](https://docs.google.com/document/d/1lF0fjWjXLBKmtdeeoZZKbXov7Z05QMeLUIdGMQCEQEA) document.  Update the incidents to review table for the next meeting with the team name, date of incident, incident priority, link to any incident actions and one line description of the incident (with a link to the incident report).

## Escalate to someone senior for help

If you are struggling to resolve the incident and want to call in some support then you can use our [team contact details](https://docs.google.com/document/d/1wAsziAa8YYojyE0HZvPWpcwiJumLkRLZ_2At4A7Uq-U/edit). It is better to escalate and find out you didn't need it in the end then not to escalate at all.

If you need a Senior Civil Servant (someone in Digital Service Platforms senior management team) to help with a P1 incident there is a [Senior Civil Servant (SCS)](https://governmentdigitalservice.pagerduty.com/schedules#PE6NQ9Z) pagerduty rota. You can read more about [what they would be expecting if called](https://docs.google.com/document/d/1rjUGnNMz-MXyh4zbA86lK8-gWW9ynThoDJlSupCKnr0/edit).

- In [PagerDuty](https://governmentdigitalservice.pagerduty.com/), select "New Incident"
- Enter "GOV.UK Notify" in the "Impacted Service" field
- Assign to "DSP SCS escalation" (or GaaP SCS escalation if you can't find the DSP one)
- Fill in other fields as needed, and select "Create Incident"

## Severity of incidents

This is a non complete list of different severity incidents that might happen.

| Severity    | Description                                                 | Response time (time to open your laptop, post something in Slack that you are looking at this and start investigating)        |
| ----------- | ----------------------------------------------------------- | ------------------- |
| P1          | API is unavailable                                          | 30 minutes          | 
| P1          | www.notifications.service.gov.uk is unavailable             | 30 minutes          | 
| P1          | Text message or email sending is unavailable                | 30 minutes          | 
| P2          | Letter sending is unavailable                               | 30 minutes          | 
| P2          | Delivery receipts are unavailable                           | 30 minutes          | 
| P2          | Service callbacks are unavailable                           | 30 minutes          | 
| P2          | Inbound text messages are unavailable                       | 30 minutes          |
| P2          | Sending documents by email is unavailable                   | 30 minutes          | 
| P2          | Downloading documents sent by email is unavailable          | 30 minutes          | 
| P2          | Severe delays to text message or email sending              | 30 minutes          | 
| P3          | Severe delays to letter sending                             | Next working day    |
| P3          | Other minor degraded service                                | Next working day    | 
| P4          | Incident with no user impact (such as Concourse unavailable | Next working day    | 

## Common incidents and how to tackle them

### Code deploy that broke an environment

When a code deploy has led to a bug, or broke an environment:
* if there is a migration issue, [downgrade the migration](https://github.com/alphagov/notifications-manuals/wiki/DB-Commands#downgrade-an-alembic-migration), if it won't cause issues with data. Otherwise, push through a new migration that fixes the issue.
* then [pin the code](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#pinning-a-specific-version-of-an-app) to the earlier version in Concourse. It's best to pin the whole bag - to have confidence that we are rolling back to a known working state.
* [then revert the code](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#reverting-a-deployment).


### A database data/schema issue

If data or schema in the database has been affected due to a manual change, or an attack, you can [restore the database from backup](https://github.com/alphagov/notifications-manuals/wiki/Postgres-databases#backups).


## Guidance and links

- [How to manage technical incidents - GDS Way](https://gds-way.digital.cabinet-office.gov.uk/standards/incident-management.html)