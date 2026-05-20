# Dependency management
We want to review dependabot vulnerability alert severity on a weekly basis. This should be done on an alternating basis between Dove and Pigeon. We know this may take some time initially, but as we reach a point where we have caught up with releases the pressure should decrease.   This process will evolve and change over time.

From Q1 a software engineer will spend one day a fortnight working on the following dependency tasks:

* Ask Ian to run the Dependabot to Trello tool to manage cards on the [vulnerability tracking board](https://trello.com/b/X673m8uq/notify-vulnerability-tracking-board-beta).
* Review the [next repo to update dependencies](https://trello.com/c/9oGnpS57) card to identify which repo is next on the list to be updated.  Don’t forget to keep this updated, so the next person knows where to start.

Spend around 60% of the day doing the following for each repo in turn.  Do as many repos as time allows, keeping notes in the [next repo to update dependencies](https://trello.com/c/9oGnpS57) card.  While working on dependency updates for the repo:

* Follow the instructions on the [team wiki ](https://github.com/alphagov/notifications-manuals/wiki/Dependencies#how-to-upgrade-dependencies)to unfreeze / update / freeze non pinned dependencies on the chosen repo.   Test and deploy. 
* For template-preview only freeze / update / refreeze non PDF dependencies.
* Check logit to check for any issues introduced by a dependency update using the following commands;
  * `access.response_code: [500 TO 599] OR levelname: ERRO`R
  * `*-critical`
* Check any remaining dependabot alerts not fixed by the freeze/unfreeze process (likely those for pinned dependencies, or where a fix for a dependency is still withing the 7 day cooldown period). Investigate and triage each remaining dependabot alert, keeping notes in the relevant trello card on the [vulnerability tracking board](https://trello.com/b/X673m8uq/notify-vulnerability-tracking-board-beta) (created by the dependabot to trello script).  Move the card to:
  * Fix - dependency issues that could affect Notify and should be fixed quickly
  * Non urgent fix - dependency issues that need to be fixed but do not pose a significant security threat to Notify.
  * Acknowledge - dependency updates that we have decided do not need to be fixed (with a detailed explanation of why)
  * Investigate - dependencies which we do not believe need to be fixed quickly, but need further analysis from a colleague.
* Investigate and resolve items from the Fix column in the [vulnerability tracking board](https://trello.com/b/X673m8uq/notify-vulnerability-tracking-board-beta), keeping notes on the card.  Test and deploy where possible. Flag any urgent cards to the team that you might need help with, or where deploying an updated pinned dependency might break something.   Decide what to do about vulnerabilities from unpinned dependencies where the fix is applied to an upgrade still within the 7 day cooldown window.

Then for the remaining 40% of the day
* Check the Investigate and Non urgent fix columns in the [vulnerability tracking board](https://trello.com/b/X673m8uq/notify-vulnerability-tracking-board-beta) for the repos you have just processed.  Prioritise which cards to work on, and then try to resolve these issues by upgrading the pinned dependencies.  Keep notes on the card (for the next person).
* Ask Ian to run the dependabot to trello tool again, to automatically archive all of the card for which fixes have been applied.
* Run the make show-outdated-requirements tool on the repo, and update any pinned dependencies where it is sensible to do so.

Q2  onwards: Ishwar and Ian review any long open vulnerabilities once a month and decide if those can be closed or require any fix.

## Future dependency management phases

Phase 2 - additional dependabot configuration (for things other than python)
* notifications-admin (node?)
* notifications-aws (terraform)
* notifications-aws-account-wide-terraform (terraform)
* notifications-go-client (go and or git)
* notifications-java-client (maven)
* notifications-net-client (.net and or nuget)
* notifications-node-client (npm)
* notifications-performance-tests (?)
* notifications-php-client (?)
* notifications-ruby-client  (bundler?)
* notifications-sms-provider-stub (go)
* statuspage-customisations (?)

Phase 3 - additional process for vulnerability scan setup and results
* WebCheck (although this is being retired in March 26)
* CO vulnerability scans (and whatever these are replaced with)

Phase 4 - revisit the process described above to make it more BAU and aligned with [vulnerability management policy](https://docs.google.com/document/d/1cczLerX1MjY9UXoMxycxyN-yQlLsvm4MWL-eFieSx4M/edit?usp=sharing)

Phase 5 - additional process for infrastructure vulnerability detection and tracking
* Concourse versions
* Otel / prometheus / grafana
* RDS updates
* Lambda updates
* OS images

Phase 6 - additional process for webapp and api vulnerability detection and tracking

# Python

We upgrade to [the latest `bugfix` version of Python](https://devguide.python.org/versions/) once a year.

# Python packages

## Where dependencies are specified

Each app has:

- `requirements.in` – application dependencies
- `requirements_for_test.in` – additional dependencies for local development and running tests
- `requirements_for_test_common.in` – common dependencies for local development and running tests (automatically copied from `notifications-utils`)

These files are used to generate:
- `requirements.txt` - pinned versions of all application dependencies (installed when building apps to run on ECS)
- `requirements_for_test.txt` - pinned versions of all application, development and test dependencies (installed locally and on CI)

## How to add a new dependency

1. Add the dependency to the appropriate `*.in` file
2. Run `make freeze-requirements` to regenerate the `*.txt` files

For Dockerised apps, you’ll need to run `./scripts/run_with_docker.sh make freeze-requirements`.

## How to specify dependencies 

### In `requirements.in`

Use the [compatible release operator](https://packaging.python.org/en/latest/specifications/version-specifiers/#compatible-release) with a major and minor version:
```
example~=1.2
```
This means greater than or equal to 1.2.0, but less than the next major version (2.0.0)

### In `requirements_for_test.in`

Do not specify a version:
```
example
```

### If you need a more exact version

For the latest patch version, use
```
example~=1.2.3  # A comment explaining why this is necessary 
```

For an exact version, use
```
example==1.2.3  # A comment explaining why this is necessary 
```

## How to upgrade dependencies

### To upgrade all dependencies to the latest constrained version

1. Run `make refreeze-requirements`
2. Raise a pull request

By default `make refreeze-requirements` will not fetch dependencies less than 7 days old. If it’s downgraded any existing dependencies you should manually revert those lines.

### Upgrading a dependency’s constraints

1. Run `make show-outdated-dependencies`
2. If a dependency is flagged with ‘upgrade needed’ then edit `requirements.in` 
3. Run `make refreeze-requirements`
4. Raise a pull request

If updating a major version causes the tests to fail then reading the dependency’s changelog can help understand why.

Consider consolidating multiple upgrades into a single pull request if they don’t require code changes.

Consider if there are any dependencies whose constraints can be loosened (for example from `~=1.2.3` to `~=1.2`).

### If updating a dependency breaks something

Have a strong bias towards fixing the broken thing, rather than constraining the dependency.

If you need to constrain a dependency to anything other than the latest major version, you must:
- add a comment explaining what is blocking it from being updated
- put the work to fix it into a backlog

# NPM packages

We use specific version numbers, not semantic version ranges so, when installing new versions of packages, use [the --save-exact flag](https://docs.npmjs.com/cli/v8/commands/npm-install#save-exact).

## Security updates

We have [a weekly job that audits Production packages for security vulnerabilities](https://github.com/alphagov/notifications-aws/pull/1096):

- Check [the output in Concourse](https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/run-admin-npm-audit) to see which packages have vulnerabilities. 
- Make a PR to update affected packages to their patched versions.

If the packages are listed in `package.json` under `dependencies`, update the versions there and then run `npm install` to update the lockfile. For sub-dependencies, there's unfortunately no easy way to tell NPM to "update just this package and anything that conflicts with it":

- Try updating just the affected packages in `package-lock.json` and then run `npm ci` to see if there are any conflicts.
- If you see conflicts with other packages, it's usually safe to just run a dumb `npm install`, which will update everything.

## General updates

Currently we do this as-and-when. We should prioritise dependencies with security vulnerabilities.

# Docker images

## Security updates

We have a weekly job that scans Production Docker images for vulnerable packages, [in this repo](https://github.com/alphagov/notifications-aws/tree/main/terraform/modules/ecr-scan)

These images are stored in the [notify-deploy](https://eu-west-1.console.aws.amazon.com/ecr/private-registry/repositories?region=eu-west-1) account.

The resources were created to allow scan of images on the notify-deploy account.

An event bridge is scheduled to run once per week triggering the lambda function.

The lambda function scans the ECR repository to list the repositories and it also finds the very latest image version pushed by date.

After that if starts the scan on the images and if any CRITICAL vulnerability is found, it aggregates the results into a findings.txt file that will be sent to a SNS group at the end in the form of an email with the subject: **ECR SCAN-Critical Vulnerability Report**