# Developing Frontend Apps

## Getting Started

### Installing Node
```shell
brew install node
```

[NPM](npmjs.org) is Node's package management tool. `n` is a tool for managing different versions of Node.

The following installs `n` and installs the version of Node specified in `package.json` `engines` property. This will also install the NPM version packaged with that version of Node.

```shell
npm install -g n
n auto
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

Edit the respective `node` version specified in the `engines` property in the `package.json` file.

Run `n auto` to install the new Node version.

The version specified in `engines` is also used to select the Node version used in CI builds:

 - Creating a PR with an updated version will build the PR using that version
 - Merging a version change will build and deploy the frontend assets using the new version

Ensure that an [LTS Node version](https://nodejs.org/en/about/releases/) is specified. This will also ensure the corresponding LTS NPM version is also installed.

# More JavaScript documentation
- [Analytics on the admin app](Analytics-on-the-Admin-app)
- [GOVUK Modules pattern](GOVUK-Modules-pattern)