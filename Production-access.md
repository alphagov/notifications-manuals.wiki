## Two eye process

...

## Database access

### Logging in

Authentication is via your GOV.UK Platform as a Service (PaaS) account. Log in by running this command:

```bash
cf login -a api.cloud.service.gov.uk --sso -o govuk-notify -s preview
```

That command will give you access to the `preview` environment. Change to `staging` or `production` to access other environments.

You should have single-sign-on set up on your PaaS account, so that you sign in via your digital.cabinet-office.gov.uk Google account.

### Getting a PostgreSQL shell

You will need the [pass-cf-conduit plugin](https://github.com/alphagov/paas-cf-conduit) to run the following.

```bash
cf conduit notify-db -c '{"read_only": true}' -- psql
```

This will give you a read-only shell, so you can’t accidentally delete or update data. You might want to make an alias in your `.bash_profile` for this.

<details>
<summary>Getting a shell with write access</summary>

⚠️ You must pair with another developer before running this command on any environment.

```bash
cf conduit notify-db -- psql
```

</details>

### Safety tips 

Running `update` queries on production is inherently dangerous. To reduce your chance of learning this the hard way by, you should:
- always use your local environment for testing and development
- consider whether writing a migration would be better than running a query on production
- always pair with another developer
- write the query in a text editor first where you can format it for readability
- write the where clause first, so if you accidentally hit _enter_ it isn’t a disaster
  - bad: `update services set name = 'foo'`
  - good `update services where id = 'aaaa-bbbb-cccc-dddd'`
- write the query as a `select` first
  - `select from services where id = 'aaaa-bbbb-cccc-dddd'`
  - `1 RESULT` – looks good 
  - `updates services where id = 'aaaa-bbbb-cccc-dddd set name = 'foo''`
  - consider saving the result of the `select` somewhere as a backup or audit trail

### Commands you probably shouldn’t be running anywhere except your local machine

- `insert`
- `delete`
- `truncate`
- `alter table` (this may be needed in an alter but acquires an exclusive access lock on a table so can be very very dangerous) 
- `vacuum` (unless you really understand the consequences – it can lock tables, [sometimes for hours](https://status.notifications.service.gov.uk/incidents/hsvmhjqyg29b) if they’re very big tables)
