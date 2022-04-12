## How to search for error logs in Kibana

```
levelname:ERROR OR access.response_code:[500 TO 599]
```

## Security incidents

You should follow the normal procedure below but you should also inform the Cyber Security team as per the [guidance on the GDS wiki](https://sites.google.com/a/digital.cabinet-office.gov.uk/gds/we-are-gds/delivery-and-support/technology-operations/cyber-security/how-to-report-a-cyber-security-incident).

You may also need to involve GDS Information Assurance and GDS Privacy teams.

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
   - [Previous incidents](https://drive.google.com/drive/folders/0BwAZXqVzWPShSUlxLWprZ1g3SDA)

3. Start a huddle in #govuk-notify-incident and invite relevant team members:
   - Only the comms lead and the incident lead _need_ to be in the huddle.
   - Other people can listen in for info or if one of the incident people asks for help.

4. Comms lead to update [Statuspage](https://manage.statuspage.io/) if necessary.
   - Where appropriate, we like to include a link to our support form e.g. "If you have any questions or feedback for us, please use our support form at https://www.notifications.service.gov.uk/support."

5. Once the incident investigation is in a good state and we understand the impact the comms lead should notify GDS stakeholders about the incident. You should assume the readers have minimal knowledge of Notify so make sure in your email you are clear about what the user impact is in plain english. Comms to our users should take priority over comms to GDS stakeholders.

   - Send a link to the incident report to the "Government as a Platform incidents" group. 
   - Send a link to the incident report to notify-support@ for reference.
   - Optional: post in #incident if it would help other parts of GDS to know about it.

After the incident, the incident lead should schedule a meeting to review the report.

## Guidance and links

- [How to manage technical incidents - GDS Way](https://gds-way.cloudapps.digital/standards/incident-management.html)