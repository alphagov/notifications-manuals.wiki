# Overview

A Zendesk ticket is created when a user:

- Submits our [support form](https://www.notifications.service.gov.uk/support)
- Requests a change, such as a branding or go-live request

We have a single Zendesk view of these tickets: ["Notify Support"](https://govuk.zendesk.com/agent/filters/360001072385). **PMs and DMs** prioritise **1st** and **2nd** line tickets, **developers** prioritise **3rd** line tickets. Tickets are roughly grouped into "lines" as follows:

- **1st line** - these are general questions about Notify. Examples:

  - Features Notify supports (or not).
  - Questions about pricing and eligibility.

- **2nd line** - these are standard actions that require admin access. Examples:

  - Requests to go live.
  - Branding requests.
  - Billing and Purchase Order (PO) queries.

- **3rd line** - these are technical issues or questions. Examples:

  - Problems using Notify.
  - Questions about using the API.

We try to add tags to each ticket we work on. See here for [Zendesk tags we use](https://docs.google.com/spreadsheets/d/11kEAGj9mKsgtMpzNskZmzgM4gVpGLMfGjCTmHkhPO7U). This helps us analyse the tickets we get, to see how we can improve support. Standard tickets (like branding requests) should have tags set automatically.

We have runbooks for [technical](https://github.com/alphagov/notifications-manuals/wiki/Support-Runbook) and [non-technical](https://github.com/alphagov/notifications-manuals/wiki/Non-technical-support-runbook) support, as well as [Zendesk macros](https://govuk.zendesk.com/agent/admin/macros?active=true&group_id=360000036529&page=1&per_page=100&sort_by=position) to make it easy for us to consistently give users a high quality response. If you want to change a macro, make a Google Doc with your proposed changes.

# Zendesk macros

[Link to all Notify macros in Zendesk](https://govuk.zendesk.com/agent/admin/macros?active=true&group_id=360000036529&page=1&per_page=100&sort_by=position). 

All macros begin with `GOV.UK Notify::`, so they appear in a `GOV.UK Notify` group when you click on "Apply macro". Having the macros in a group makes them easier to browse, as it separates them from ones that aren't related to our team.

All our macros are only available to the `3rd Line--Notify Support` Zendesk group (this is the only Zendesk group for Notify). This means they don't clutter up the view of macros for other teams, and it's easy for us to list them all (link above).

Only certain people in the team have permission to edit the macros. Ask in Slack if you want to update one of them. We should draft changes to a macro in a disposable Google doc, so it's easy for people to comment on the proposal.

[Link to legacy Google Doc with out-of-date replies](https://docs.google.com/document/d/1F41AxZdwjebI4yCIhUQvs72ozHfG2aqCnhelSYu_Wi0/edit)

# Rules of thumb

Since multiple people are working on the same pile of tickets, it helps if we can all do a few things to make it clear who's working on what. These are a few suggestions you can try to bear in mind:

- **Provide a first response when you start on a ticket**. This avoids the user submitting another ticket if we're slow to provide a full response. It also keeps the number of "new" tickets down, so we have a better sense of how much of a backlog we have.

- **Use the "pending" status if you ask a question**. This moves the ticket out of the way, until the user replies with the info we need.

- **Assign yourself to tickets you alone will work on**. This makes it easy for other people on support to see which tickets they do/n't need to look at. You should **unassign** yourself if you're no longer working on a ticket.

- **Only leave a tab open if you're working on a ticket**. Tabs appear at the top of the page. Your profile will be shown on the left when someone views a ticket, and may stop someone else responding to a ticket if they think you're on it already.

- **Don't assume you've solved their problem**. Unless it's a standard action like changing service branding, or the user has said they're happy, leave a ticket as "pending" and invite them to let you know if they have any other questions. It's frustrating to get a "we've solved your problem" spiel if there's more to discuss.

- **Use the "on-hold" status for tickets with planned work**. This moves the ticket out of the way if it's something we're tracking elsewhere e.g. work that's being tracked on a card in Pivotal. We can update the ticket when we've done the work. (If you want to see all "on-hold" tickets, you'll need to skip to the last page of the view in Zendesk.)