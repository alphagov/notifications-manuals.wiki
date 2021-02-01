# Introduction

GOV.UK Notify is formed of:

- Main service: [notifications-api](https://github.com/alphagov/notifications-api) and [notifications-admin](https://github.com/alphagov/notifications-admin).

- Client libraries e.g. [notifications-ruby-client](https://github.com/alphagov/notifications-ruby-client). See [here](https://github.com/alphagov?q=notifications+client&type=&language=) for the full list.

- Supporting repos and services e.g. [notifications-utils](https://github.com/alphagov/notifications-utils).

- End-to-end tests: [notifications-functional-tests](https://github.com/alphagov/notifications-functional-tests).

- Infrastructure: [notifications-aws](https://github.com/alphagov/notifications-aws) (not covered here).

This guide is about how to get developing with these components. Some of what follows requires you to have been through the [joiners process](https://github.com/alphagov/notifications-manuals/wiki/Joiners-Process) and have gotten access to credentials and API keys needed to run apps and some of the tests.

- 👉 [Access to credentials](https://github.com/alphagov/notifications-credentials), for testing against AWS APIs.

- 👉 [Access to AWS](https://github.com/alphagov/notifications-manuals/wiki/aws-accounts), for developing against AWS APIs.

# Conventions

Most projects contain:

- A `Makefile` that supports native machine development, or with Docker ([example](https://github.com/alphagov/notifications-api/blob/master/Makefile)).
- A `scripts/` directory, with scripts to `bootstrap` and `run_tests` ([example](https://github.com/alphagov/notifications-api/tree/master/scripts)).

**We usually run projects natively as this is simpler and faster**. The `Makefile` will have several tasks for running with [Docker](https://docs.docker.com/docker-for-mac/install/) e.g. `make test-with-docker`, which will automatically build the necessary image. Some projects are easier to run with Docker:

- [notifications-template-preview](https://github.com/alphagov/notifications-template-preview)
- [notifications-antivirus](https://github.com/alphagov/notifications-antivirus)
- Non-Python client repos

## Native environment

You will need the following (on a Mac):

- [Homebrew](https://brew.sh/) to manage packages
- `pyenv` to manage Python versions (`brew install pyenv`)

It's also advisable to use a [virtual environment](https://docs.python.org/3/tutorial/venv.html) for each project, to avoid dependency clashes where different repos are using different versions. There are several options here, but we prefer `pyenv-virtualenv` as it works seamlessly with pyenv.

- [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv) (recommended). 
  - Make a new environment with e.g. `pyenv virtualenv 3.6.12 notifications-admin` and use it with `pyenv local notifications-admin`.

- [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/). 
  - Make a new environment with e.g. `mkvirtualenv notifications-admin` and use it with `workon notifications-admin`.

Once you have a working environment, you should then be able to run `./scripts/bootstrap.sh` and then `./scripts/run_tests.sh`. Check the README for any other specific prerequisites e.g. Python version, database, NPM.

## Running services

TODO
AWS setup, environment.sh, credentials
./scripts/run_app.sh
celery

Move https://github.com/alphagov/notifications-manuals/wiki/API-Client-libraries here.