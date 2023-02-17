# Generating static assets - the frontend build

## Getting Started

### Installing Node
```shell
brew install node
```

[NPM](npmjs.org) is Node's package management tool. `nvm` is a tool for managing different versions of NodeJS. Follow [the guidance on nvm's github repository](https://github.com/nvm-sh/nvm#installing-and-updating) to install it.

Once installed, run the following to switch to the version of NodeJS for this project. If you don't
have that version, it should tell you how to install it.

```shell
nvm use
```

### Installing NPM packages

#### [npm install](https://docs.npmjs.com/cli/v8/commands/npm-install)

This is generally used when working on the JavaScript or other frontend components of a project.

Notify JavaScript projects all use a `package-lock.json` file. Running `npm install` will install dependencies listed in this file.

Changing `package.json` before running `npm install` will install the new or updated dependencies and write the change to the dependency tree to `package-lock.json`. Changes to both files should be committed.

#### [npm ci](https://docs.npmjs.com/cli/v8/commands/npm-ci)

Modern versions of NPM introduce `npm ci`. This can be used in CI & test environments when a clean installation of all packages using the exact versions specified in `package-lock.json` is required.

If there is any discrepancy in dependency versions between `package.json` and `package-lock.json` the install will fail.

## Updating the project Node version

Edit the respective `node` version specified in the `.nvmrc` file.

Run `nvm install` to install the new Node version.

The version specified in the `.nvmrc` file is also used to select the Node version used in CI builds:

 - Creating a PR with an updated version will build the PR using that version
 - Merging a version change will build and deploy the frontend assets using the new version

Ensure that an [LTS Node version](https://nodejs.org/en/about/releases/) is specified. This will also ensure the corresponding LTS NPM version is also installed.

# More JavaScript documentation
- [Analytics on the admin app](Analytics-on-the-Admin-app)
- [GOVUK Modules pattern](GOVUK-Modules-pattern)

# Other resources
- [Support for browsers, email clients and assistive technologies](https://github.com/alphagov/notifications-manuals/wiki/Support-for-browsers,-email-clients-and-assistive-technologies)