This explains how to run one local script instead of doing each step manually.

## Before you start
Make sure these commands are available:
- `gds`
- `fly`

You can check with:
```bash
gds --version
fly --version
```
If fly is missing, install it from the Concourse UI:

Open https://concourse.notify.tools/

- Log in
- `Download fly CLI` at the bottom of the page
- Run `chmod +x fly`

**You may still be asked for GPG / aws-vault password during script execution and to login into concourse via fly.**


### 1) Save the script locally
- Create the file: `touch ~/deploy-dev-env.sh`

- Open the file: `nano ~/deploy-dev-env.sh`

- Save the script

- Make it executable:
`chmod +x ~/deploy-dev-env.sh`

### 2) Run prep step
`~/deploy-dev-env.sh dev-d prep`

Replace dev-d with your environment, for example:

- dev-a
- dev-livemail

This step does:

- terraform apply
- upload credentials
- set pipeline vars
- unpin all bag resources


**Do not run dev-loadtest** as the deployment for this is not covered on this script, the deployment for loadtest works slightly different

### 3) Wait for environment health
In Concourse, wait for the environment to be healthy (all green) before moving on.

### 4) Run pin step with your repo targets
`~/deploy-dev-env.sh dev-d pin notifications-api=5518`

This step does:

- pin all resources first
- update SSM values for the repos you want to test
- App repos (for example notifications-api)

This automatically updates:

- notifications_api_repo_name to notifications-api-demo
- notifications_api_repo_tag_regex to ^pr-5518-.*

**You can pass multiple repos:**

`~/deploy-dev-env.sh dev-d pin notifications-api=5518 notifications-admin=5518`

**notifications-aws special case**

For notifications-aws, use branch name instead of PR number:

`~/deploy-dev-env.sh dev-d pin notifications-aws@my-feature-branch`

This updates only:

notifications_aws_repo_branch to your branch name

After pin run, you should unpin the resources in concourse to get the changes you need into the environment before triggering the pack bag.

### 5) In Concourse after prep or pin
- Trigger a new pack-bag build
- Check deploy-notify is not stuck waiting on pipeline lock
- If stuck, go to operator and run force-unlock-pipeline


```
#!/usr/bin/env bash
set -euo pipefail
export AWS_PAGER=""

usage() {
  cat <<'EOF'
Usage:
  scripts/deploy-dev-env.sh <environment> prep
  scripts/deploy-dev-env.sh <environment> pin <target> [<target> ...]

Examples:
  scripts/deploy-dev-env.sh dev-d prep
  scripts/deploy-dev-env.sh dev-d pin notifications-admin@5518 notifications-api@5518
  scripts/deploy-dev-env.sh dev-d pin notifications-admin=5518 notifications-api=5518
  scripts/deploy-dev-env.sh dev-d pin notifications-aws@my-feature-branch
  scripts/deploy-dev-env.sh dev-d pin notifications_admin=notifications-admin-demo=^pr-5518-.*

Notes:
  - <environment> must start with "dev-" (for example: dev-d, dev-livemail, dev-a)
  - "prep" runs terraform, uploads credentials, sets pipeline vars, then unpins all bag resources
  - "pin" first pins all bag resources, then updates SSM params for each target so you can unpin only those resources
  - target formats:
      * Auto format: <repo>@<pr-number>
          - repo_name written as "<repo>-demo"
          - tag_regex written as "^pr-<pr-number>-.*"
          - resource key derived by replacing "-" with "_" in repo name
      * Auto format (alt): <repo>=<pr-number>
          - same behavior as <repo>@<pr-number>
      * notifications-aws special format: notifications-aws@<branch-name>
          - writes only notifications_aws_repo_branch to your branch name
      * Manual format: <resource_key>=<repo_name>=<tag_regex>
          - Use this for resources that need custom naming/regex behavior
EOF
}

if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
  usage
  exit 0
fi

ENV_NAME="${1:-}"
ACTION="${2:-prep}"

if [[ -z "${ENV_NAME}" ]]; then
  usage
  exit 1
fi

if [[ "${ENV_NAME}" != dev-* ]]; then
  echo "Error: environment must start with 'dev-' (got '${ENV_NAME}')." >&2
  exit 1
fi

if [[ "${ACTION}" != "prep" && "${ACTION}" != "pin" ]]; then
  echo "Error: action must be 'prep' or 'pin' (got '${ACTION}')." >&2
  exit 1
fi

if [[ "${ACTION}" == "pin" && $# -lt 3 ]]; then
  echo "Error: pin action requires at least one target." >&2
  usage
  exit 1
fi

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT_DIR="$(cd "${SCRIPT_DIR}/.." && pwd)"
WORKSPACE_DIR_CANDIDATE="${ROOT_DIR}/.."

if [[ -d "${WORKSPACE_DIR_CANDIDATE}/notifications-aws" && -d "${WORKSPACE_DIR_CANDIDATE}/notifications-aws-account-wide-terraform" ]]; then
  WORKSPACE_DIR="$(cd "${WORKSPACE_DIR_CANDIDATE}" && pwd)"
elif [[ -d "${HOME}/notify-repos/notifications-aws" && -d "${HOME}/notify-repos/notifications-aws-account-wide-terraform" ]]; then
  WORKSPACE_DIR="${HOME}/notify-repos"
else
  echo "Error: could not determine workspace directory containing notifications repos." >&2
  echo "Expected either:" >&2
  echo "  - sibling repos relative to this script location, or" >&2
  echo "  - ${HOME}/notify-repos" >&2
  exit 1
fi

TERRAFORM_REPO="${WORKSPACE_DIR}/notifications-aws-account-wide-terraform"
NOTIFICATIONS_AWS_REPO="${WORKSPACE_DIR}/notifications-aws"
UPLOAD_CREDENTIALS_DIR="${NOTIFICATIONS_AWS_REPO}/scripts/upload-credentials"
DEPLOY_NOTIFY_DIR="${NOTIFICATIONS_AWS_REPO}/concourse/deploy-notify"

for required_dir in "${TERRAFORM_REPO}" "${UPLOAD_CREDENTIALS_DIR}" "${DEPLOY_NOTIFY_DIR}"; do
  if [[ ! -d "${required_dir}" ]]; then
    echo "Error: required directory does not exist: ${required_dir}" >&2
    exit 1
  fi
done

if ! command -v gds >/dev/null 2>&1; then
  echo "Error: gds command not found in PATH." >&2
  exit 1
fi

if ! command -v fly >/dev/null 2>&1; then
  echo "Error: fly command not found in PATH." >&2
  exit 1
fi

ADMIN_PROFILE="notify-${ENV_NAME}-admin"
SECRETS_PROFILE="notify-deploy-devsecrets"
FLY_TARGET="notify-${ENV_NAME}"
CONCOURSE_URL="https://concourse.notify.tools/"

run_step() {
  local label="$1"
  shift

  echo
  echo "==> ${label}"
  "$@"
}

put_ssm_parameter() {
  local param_name="$1"
  local value="$2"

  run_step \
    "Set SSM param ${param_name}" \
    gds aws "${SECRETS_PROFILE}" -- \
      aws ssm put-parameter \
      --name "${param_name}" \
      --type "String" \
      --value "${value}" \
      --overwrite
}

configure_target() {
  local target="$1"
  local resource_key=""
  local repo_name=""
  local tag_regex=""

  if [[ "${target}" == *"="*"="* ]]; then
    resource_key="${target%%=*}"
    local remainder="${target#*=}"
    repo_name="${remainder%%=*}"
    tag_regex="${remainder#*=}"
  elif [[ "${target}" == *"="* ]]; then
    local repo="${target%%=*}"
    local pr_number="${target#*=}"
    if [[ -z "${repo}" || -z "${pr_number}" ]]; then
      echo "Error: invalid target '${target}'." >&2
      exit 1
    fi
    if [[ "${repo}" == "notifications-aws" ]]; then
      echo "Error: for notifications-aws use notifications-aws@<branch-name>." >&2
      exit 1
    fi
    if [[ ! "${pr_number}" =~ ^[0-9]+$ ]]; then
      echo "Error: invalid PR number '${pr_number}' in target '${target}'." >&2
      exit 1
    fi
    resource_key="${repo//-/_}"
    repo_name="${repo}-demo"
    tag_regex="^pr-${pr_number}-.*"
  elif [[ "${target}" == *"@"* ]]; then
    local repo="${target%@*}"
    local value="${target#*@}"
    if [[ -z "${repo}" || -z "${value}" ]]; then
      echo "Error: invalid target '${target}'." >&2
      exit 1
    fi

    if [[ "${repo}" == "notifications-aws" ]]; then
      local branch_param="/concourse/concourse/pipelines/${ENV_NAME}/deploy-notify/notifications_aws_repo_branch"
      put_ssm_parameter "${branch_param}" "${value}"
      return 0
    fi

    local pr_number="${value}"
    if [[ ! "${pr_number}" =~ ^[0-9]+$ ]]; then
      echo "Error: invalid PR number '${pr_number}' in target '${target}'." >&2
      echo "For notifications-aws use notifications-aws@<branch-name>." >&2
      exit 1
    fi
    resource_key="${repo//-/_}"
    repo_name="${repo}-demo"
    tag_regex="^pr-${pr_number}-.*"
  else
    echo "Error: invalid target '${target}'." >&2
    echo "Use one of: <repo>@<pr-number>, notifications-aws@<branch-name>, or <resource_key>=<repo_name>=<tag_regex>." >&2
    exit 1
  fi

  if [[ -z "${resource_key}" || -z "${repo_name}" || -z "${tag_regex}" ]]; then
    echo "Error: target '${target}' did not resolve to non-empty values." >&2
    exit 1
  fi

  local base="/concourse/concourse/pipelines/${ENV_NAME}/deploy-notify/${resource_key}"
  local repo_name_param="${base}_repo_name"
  local tag_regex_param="${base}_repo_tag_regex"

  put_ssm_parameter "${repo_name_param}" "${repo_name}"
  put_ssm_parameter "${tag_regex_param}" "${tag_regex}"
}

login_fly() {
  run_step \
    "Concourse login for target ${FLY_TARGET}" \
    fly -t "${FLY_TARGET}" login --team-name "${ENV_NAME}" --concourse-url "${CONCOURSE_URL}"
}

sync_fly() {
  run_step \
    "Sync fly CLI with target ${FLY_TARGET}" \
    fly -t "${FLY_TARGET}" sync
  # Ensure any cached command path is refreshed after fly sync.
  hash -r || true
}

if [[ "${ACTION}" == "prep" ]]; then
  run_step \
    "Terraform apply (${ENV_NAME})" \
    bash -c "cd \"${TERRAFORM_REPO}\" && gds aws \"${ADMIN_PROFILE}\" -- make \"${ENV_NAME}\" apply"

  run_step \
    "Upload credentials (${ENV_NAME})" \
    bash -c "cd \"${UPLOAD_CREDENTIALS_DIR}\" && AWS_PAGER='' gds aws \"${ADMIN_PROFILE}\" -- ./upload-credentials.sh \"${ENV_NAME}\""

  run_step \
    "Set pipeline vars (${ENV_NAME})" \
    bash -c "cd \"${DEPLOY_NOTIFY_DIR}\" && AWS_PAGER='' gds aws \"${SECRETS_PROFILE}\" -- make \"${ENV_NAME}\" set-pipeline-vars"

  login_fly
  sync_fly

  run_step \
    "Unpin bag resources (${ENV_NAME})" \
    bash -c "cd \"${DEPLOY_NOTIFY_DIR}\" && make \"${ENV_NAME}\" unpin-bag-resources"

  echo
  echo "Prep complete for ${ENV_NAME}."
  echo "Once all boxes are green, run:"
  echo "  scripts/deploy-dev-env.sh ${ENV_NAME} pin <repo@pr> [<repo@pr> ...]"
  echo "Example:"
  echo "  scripts/deploy-dev-env.sh ${ENV_NAME} pin notifications-admin@5518 notifications-api@5518"
  echo "  scripts/deploy-dev-env.sh ${ENV_NAME} pin notifications-aws@my-feature-branch"
  echo
  echo "Next in Concourse:"
  echo "  1) Trigger a new 'pack-bag' build."
  echo "  2) Check 'deploy-notify' and make sure it is not stuck waiting for the pipeline lock."
  echo "  3) If it is stuck on pipeline lock, go to 'operator' and run 'force-unlock-pipeline'."
  exit 0
fi

login_fly
sync_fly

run_step \
  "Pin bag resources (${ENV_NAME})" \
  bash -c "cd \"${DEPLOY_NOTIFY_DIR}\" && make \"${ENV_NAME}\" pin-bag-resources"

shift 2
for target in "$@"; do
  configure_target "${target}"
done

echo
echo "Pin + target configuration complete for ${ENV_NAME}."
echo "Now unpin only the resources you are actively testing in Concourse UI."
echo
echo "Next in Concourse:"
echo "  1) Trigger a new 'pack-bag' build."
echo "  2) Check 'deploy-notify' and make sure it is not stuck waiting for the pipeline lock."
echo "  3) If it is stuck on pipeline lock, go to 'operator' and run 'force-unlock-pipeline'."
```