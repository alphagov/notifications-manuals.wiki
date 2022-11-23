👉 [Decision document about how we manage dependencies](https://docs.google.com/document/d/1DO6nFV9E7Qr94_NnUfYsMKFrKTvcjn0ESjjDHodfQUk/edit#heading=h.ywl49jdyadbq)

# Python packages

Each Python app should have:

- `requirements.txt` - pinned versions of all production dependencies
- `requirements.in` - main / top-level dependencies, used to generate `requirements.txt`
- `requirements_for_test.txt` - additional dependencies for dev / test

`requirements.txt` is generated from the `requirements.in` in order to pin versions of all nested dependencies. If `requirements.in` has been changed, run `make freeze-requirements` to regenerate it.

Note: for Dockerised apps, you'll need to do `./scripts/run_with_docker.sh make freeze-requirements` instead.

## General updates

Currently we do this as-and-when. We should prioritise dependencies with security vulnerabilities.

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

We have [a weekly job that audits Production Docker images for vulnerable packages](https://github.com/alphagov/notifications-aws/pull/1102):

- Check the output in Concourse to see which packages have vulnerabilities. 
- Make a PR to pin the packages to their patched versions in the Dockerfile.

Sometimes the package won't be listed in the Dockerfile, which means it's a sub-dependency:

- Try running the master build job in Concourse to install the latest packages. If the scan is reporting OS-level vulnerabilities, you will probably need to build the base image and then the application image before re-running the vulnerability scan.
  - antivirus:
    - base: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/build-antivirus-base/
    - application: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/build-antivirus-master/
    - vulnerability scan: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/image-scan-antivirus-master/
  - template-preview:
    - base: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/build-template-preview-base/
    - application: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/build-template-preview-master
    - vulnerability scan: https://concourse.notify.tools/teams/notify/pipelines/apps/jobs/image-scan-template-preview-master/
- If this doesn't work, you will need to investigate how the package was installed.
  - e.g. you may need to bump a pinned package to get the latest sub-dependencies.