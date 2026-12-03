# Table of contents

* [What to do](#what-to-do)
* [Extra things to do in security incidents and data breaches](#extra-things-to-do-in-security-incidents-and-data-breaches)
* [After the incident](#after-the-incident)
* [Escalate to someone senior for help](#escalate-to-someone-senior-for-help)
* [Severity of incidents](#severity-of-incidents)
* [Common incidents and how to tackle them](#common-incidents-and-how-to-tackle-them)
* [Guidance and links](#guidance-and-links)

## What to do

It’s better to assume something is an incident and start documenting it early.

1. Start a thread in [#govuk-notify-incident](https://gds.slack.com/archives/C010BPLQ4CE) if one doesn’t exist already

2. Nominate an incident lead and comms lead:
   - The incident lead prioritises technical investigation and fixes
   - The comms lead communicates the incident to both our users and internal stakeholders

3. Comms lead should [make a copy of the incident template](https://beisgov.sharepoint.com/sites/Govuknotify/_layouts/15/DocIdRedir.aspx?ID=5EKEDJ2VJKU3-14481426-5716) and start taking notes
   
   - Put the copy of the document in the [Incident reports folder](https://beisgov.sharepoint.com/:f:/r/sites/Govuknotify/Shared%20Documents/General/Incidents/Incident%20reports?d=w3e3034bd72e6475996a061718786c32f&csf=1&web=1&e=MJ9mOa) and name it appropriately
   - Share a link to the document in [#govuk-notify-incident](https://gds.slack.com/archives/C010BPLQ4CE)
   - The comms lead can delegate note taking to another team member if they have too much to do

4. Join the [standing incident Meet](https://teams.microsoft.com/meet/34670376951208?p=b0BA1tUAJHnslwom4f) and remind people you’re in there:

   - Only the comms lead and the incident lead _need_ to be in the Meet.
   - Other people can listen in for info or if one of the incident people asks for help. Having a standing Meet allows people to join easily and find where the discussion is happening

5. Comms lead to update Statuspage if necessary

   - [Guidance for how to use StatusPage](How-to-use-statuspage) 
   - If an incident is severe or high profile, ask a product manager or designer to help with comms.

6. Once the investigation is in a good state and we understand the impact the comms lead should notify GDS stakeholders about the incident, if it is:
    - a P1
    - a security breach
    - a data breach

    Assume the readers have minimal knowledge of Notify so make sure in your email you are clear about what the user impact is in plain english. Comms to our users should take priority over comms to GDS stakeholders.

   - Send details of the incident to the dsp-incidents@digital.cabinet-office.gov.uk and the gds-technical-incidents@digital.cabinet-office.gov.uk groups, and CC notify-support@ email address for reference.
   - Optional: post in #incident if it would help other parts of GDS to know about it.

## Extra things to do in security incidents and data breaches

You should follow the normal process below but you also need to follow the [GDS guidance](https://sites.google.com/a/digital.cabinet-office.gov.uk/gds/working-at-gds/security/cabinet-office-security-breach-policy) and specifically:

1. If the incident is related to cyber security then you should [report this to the Cyber Security team](https://beisgov.sharepoint.com/sites/GDS/SitePages/Report-a-security-incident-in-GDS.aspx?web=1) as soon as possible.  Please also copy in Tee.Patel@dsit.gov.uk.

2. If the incident involves a data breach it should be reported to the GDS Privacy team at gds.data.protection@dsit.gov.uk. 

3. If the incident involves spamming or phishing from our platform inform NCSC at [report@phishing.gov.uk](mailto:report@phishing.gov.uk) after you have gathered information on who and what was sent.

You may need to do just one of these or you may need to do all of them depending on the incident.

We also suggest you include the GDS Information Assurance team (gds-information-security@digital.cabinet-office.gov.uk and Tee.Patel@dsit.gov.uk) in either situation.

## After the incident
Incident leads: [Read the guidance here](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Incidents/Running%20an%20incident%20review%20.docx?d=w41a48774f77847aeac78bc480ba9f4af&csf=1&web=1&e=v3Lgeh) on how to run an incident review first. Key points:

1. Book the review in – ensure timely, relevant folk can attend and is in the Notify team calendar 
2. Prep for the session – complete log and timelines and RCA as much as possible, note discussion points for the review, and remind people to also prep in advance 
3. During the review – actively facilitate the session 
4. Post-review – complete actions in the [guidance](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Incidents/Running%20an%20incident%20review%20.docx?d=w41a48774f77847aeac78bc480ba9f4af&csf=1&web=1&e=v3Lgeh)  
5. Ask a tech lead to update the [DSP Monthly Incident Review](https://beisgov.sharepoint.com/:w:/r/sites/SMT-DSP/Shared%20Documents/General/Incident%20Review/SENSITIVE%20-%20DSP%20Monthly%20Incident%20Review.docx?d=wce613d36353c4a3188e4d4bb11b89587&csf=1&web=1&e=fn8pvC) document.  Update the incidents to review table for the next meeting with the team name, date of incident, incident priority, link to any incident actions and one line description of the incident (with a link to the incident report).

## Escalate to someone senior for help

If you are struggling to resolve the incident and want to call in some support then you can use our [team contact details](https://docs.google.com/document/d/1wAsziAa8YYojyE0HZvPWpcwiJumLkRLZ_2At4A7Uq-U/edit). It is better to escalate and find out you didn't need it in the end then not to escalate at all.

If you need a Senior Civil Servant (someone in Digital Service Platforms senior management team) to help with a P1 incident there is a [Senior Civil Servant (SCS)](https://governmentdigitalservice.pagerduty.com/schedules#PE6NQ9Z) pagerduty rota.

- In [PagerDuty](https://governmentdigitalservice.pagerduty.com/), select "New Incident"
- Enter "GOV.UK Notify" in the "Impacted Service" field
- Assign to "DSP SCS escalation" (or GaaP SCS escalation if you can't find the DSP one)
- Fill in other fields as needed, and select "Create Incident"

## Severity of incidents
- [Severity of incidents guidance](https://beisgov.sharepoint.com/:w:/r/sites/Govuknotify/Shared%20Documents/General/Incidents/Priority%20of%20incidents%20%E2%80%93%20GOV.UK%20Notify.docx?d=w551ead3fe6c949baa9990cb74333391e&csf=1&web=1&e=853B6l)
- It is OK to change the severity of an incident as we find out more during our investigation.  If the severity changes, make a notes of the decision in the incident timeline log to show what the severity has been changed to and why.  When changing the severity, you may also wish to add a note to the thread in the incidents channel, so that those watching the incident are aware in the change in severity rating.

## Common incidents and how to tackle them

### Outage to a message channel

In the event that a message channel (SMS or Email) is severely degraded, consider sending comms to service users via an alternative message channel to point them at statuspage and any advice we have.

For example, during the global Microsoft outage in November 2026 Notify used text messages to inform service teams that used the `email` sign in method was degraded and to check the statuspage and x-gov slack for advice.

### Code deploy that broke an environment

When a code deploy has led to a bug, or broke an environment:
* if there is a migration issue, [downgrade the migration](https://github.com/alphagov/notifications-manuals/wiki/Database-commands-(restoring%2C-copying%2C-downgrading%2C-etc)#downgrade-an-alembic-migration), if it won't cause issues with data. Otherwise, push through a new migration that fixes the issue.
* then [pin the code](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#pinning-a-specific-version-of-an-app) to the earlier version in Concourse. It's best to pin the whole bag - to have confidence that we are rolling back to a known working state.
* [then revert the code](https://github.com/alphagov/notifications-manuals/wiki/Deploying-Notify#reverting-a-deployment).


### A database data/schema issue

If data or schema in the database has been affected due to a manual change, or an attack, you can [restore the database from backup](https://github.com/alphagov/notifications-manuals/wiki/Databases-(PostgreSQL)#restoring-a-database).


## Guidance and links

- [How to manage technical incidents - GDS Way](https://gds-way.digital.cabinet-office.gov.uk/standards/incident-management.html)