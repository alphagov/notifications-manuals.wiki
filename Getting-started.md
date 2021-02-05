Notify has [quite a few repos](https://github.com/topics/govuk-notify). Most of the repos are Python and similar to each other, so you only need to setup one or two to get the gist for the rest. Notify has been around since 2015. Here are some pointers if you want to get a bit more context:

- 👉 Try sending an email / SMS with [the preview site](https://www.notify.works/).
- 👉 Take a look at the [architecture of Notify](https://github.com/alphagov/notifications-manuals/wiki/Architecture-diagrams).
- 👉 Read a few of the past blogs, like [the first one](https://governmentasaplatform.blog.gov.uk/2016/01/06/introducing-notify/) and [more recent ones](https://gds.blog.gov.uk/category/gov-uk-notify/).

# Development environment

You will need the following (on a Mac):

- [Homebrew](https://brew.sh/) to manage packages
- `pyenv` to manage Python versions (`brew install pyenv`)
- [Docker](https://docs.docker.com/docker-for-mac/install/) for repos with fiddly dependencies

It's advisable to use a [virtual environment](https://docs.python.org/3/tutorial/venv.html) for each project, to avoid dependency clashes where different repos are using different versions. There are several options here, but we prefer `pyenv-virtualenv` as it works seamlessly with pyenv.

- [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv) (recommended). 
  - Make a new environment with e.g. `pyenv virtualenv 3.6.12 notifications-admin` and use it with `pyenv local notifications-admin`.

- [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/). 
  - Make a new environment with e.g. `mkvirtualenv notifications-admin` and use it with `workon notifications-admin`.

You'll need to check the README for the repo to see if it has any other specific prerequisites e.g. Python version, database, NPM.

# Working with Notify

Here are a few suggested steps to get you familiar with the apps. 

1. Clone the [notifications-api](https://github.com/alphagov/notifications-api) and [notifications-admin](https://github.com/alphagov/notifications-admin) repo and follow the READMEs to get the tests passing locally. These are representative examples of other Notify projects.

2. Complete the [joiners process](https://github.com/alphagov/notifications-manuals/wiki/Joiners-Process). Some repos still use remote APIs in development/test e.g. to send email. You will need:

   - 👉 [Access to credentials](https://github.com/alphagov/notifications-credentials), for testing against AWS APIs.
   - 👉 [Access to AWS](https://github.com/alphagov/notifications-manuals/wiki/aws-accounts), for developing against AWS APIs.

3. Follow the instructions in the Notifications API/Admin READMEs to get both apps running locally. Test this works by signing in to Notifications Admin app and sending a test email / SMS.

4. Clone the [notifications-functional-tests](https://github.com/alphagov/notifications-functional-tests) repo and follow the instructions to get the tests passing with your local environment. This will involving setting up a bunch of other apps and get more familiar with Notify as a whole.

2. Clone the [notifications-python-client](https://github.com/alphagov/notifications-python-client) repo and get the unit and integration tests passing. You'll need to [do some additional setup](https://github.com/alphagov/notifications-manuals/wiki/API-Client-libraries) for the integration tests, which run against the preview environment.