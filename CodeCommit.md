# [Whole page is WIP]

This page runs through the why and the how of having a Github backup.

## Why is this work needed? 
A noted risk for Notify is if Github is unavailable then Notify cannot be deployed. This work aims to mitigate that risk. 
CodeCommit (CC) is intended as a break-glass replacement for Github and not for a 'normal' development process. See [limitations](https://github.com/alphagov/notifications-manuals/wiki/CodeCommit#codecommit-limitations) for further details.


## Keeping CodeCommit in-sync with Github
Concourse has a job which runs daily which syncs Github's `main` branch of each in-use Notify repo to the `main` branch of this repo within CodeCommit (CC).

### Guidelines for pushing to CodeCommit
CC will only be used for pushing to in the event that GH is down and we need to make an emergency deploy. 

## Setting up CodeCommit

### Setting up your SSH key
> **_NOTE:_** You can re use your existing SSH key with CC, *if* it is RSA and at least 3072 bits. If not then you must create a new one.

1. Create a new key with no passkey 
```bash
ssh-keygen -t rsa -b 3072 -C "your_dsit_work_email@example.com"
```

<br>

2. Copy the public key. This assumes default location and name.

```bash
cat ~/.ssh/id_rsa.pub | pbcopy
```
<br>

3.  Add your Github username and public key [here](https://github.com/alphagov/notifications-concourse-deployment/blob/main/terraform/deployments/concourse/codecommit.tf), merge the change and note down your SSH key ID. Ensure you maintain the alphabetical order.

You can see the SSH key ID in the Terraform job e.g. [like this.](https://concourse.notify.tools/teams/main/pipelines/deploy/jobs/deploy/builds/265#L6a75a7f4:2470) 

If you commit your private key you **must** delete that key pair and create a new one.
   
4. Add your new ssh key to your ssh config file. You may not currently have a ssh config file, but following the below instructions will create one for you. It assumes your github SSH key uses the default name `id_ed25519`. 
```bash
vi ~/.ssh/config

# You should currently have this
Host github.com
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_ed25519
  
# Add this
Host git-codecommit.*.amazonaws.com
  User <SSH Key ID in your IAM user>
  IdentityFile ~/.ssh/id_rsa
```

5. Check you can interact with CC
```bash
git clone ssh://git-codecommit.eu-west-2.amazonaws.com/v1/repos/notifications-antivirus

cd notifications-antivirus
git checkout -b <your-name> && touch file
git add file && git commit -am "chore: this is a test commit" && git push
git push origin --delete <your-name>
```


### Set up your git remotes
Needs testing
> **_NOTE:_** you only need to do this for the repos you want to push to.

1. Go to the desired repo which already exists locally e.g. `notifications-antivirus`
   
2. Set up the remote
```bash
git remote add codecommit ssh://git-codecommit.eu-west-2.amazonaws.com/v1/repos/notifications-antivirus
```

3. Check you can push to the remote
```bash 
git push codecommit
```









## Using CodeCommit
This section assumes you have your remotes for CC set up. If not, go to the setting up your remotes section.
The intended workflow is that we do not do PRs on CC as this risks breaking the Github repo being the source of truth for the equivalent CC repo.

Section assumes your branch is up-to-date with the default branch

### Logging into Concourse
Engineers currently sign into Concourse using Github SSO. We must instead sign in using...
TBC

### Committing to CodeCommit
You should follow the normal workflow of creating a new branch and pushing changes to that branch. 

You must not merge your branch into the default branch and must instead deploy your changes from this branch

WIP


### Deploying from CodeCommit
Change packbag branch to point at your branch, not main
TBC



### CodeCommit Limitations
CC use is intended to be used for deploying only emergency fixes in the case that Github is down. 

CC does not allow demo images to be built, meaning that any merges will be tested for the first time in when they hit the staging pipeline. There are no plans for CC to be a wholesale replacement for GH. TBC



### Switching from Github to CodeCommit

1. You must pause the Github sync repos job
2. etc

### Switch from Codecommit to Github
1. Manually create a PR from any CC repos which have had new commits to `main` in the time when GH was down and merge.
2. Unpause the Github sync repos job.


## Gotchas
### Pushing large amounts of tags
This will often return you the error `send-pack: unexpected disconnect while reading sideband packet fatal: the remote end hung up unexpectedly`. 

To overcome this use `git tag | head -500 | xargs git push <codecommit remote name>`. 

Start with `head -500` then increase this by 500 and re run the command. Eventually you will have pushed all tags. At the time of writing there are over 5000 tags.

### Pushing locally to CodeCommit
If you are pushing with HTTPS then use [git-remote-connect](https://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-git-remote-codecommit.html) as this works better than just HTTPS.


### FAQs
1. Q: Which repos are kept in-sync? <br>
   A: [Defined here](https://github.com/alphagov/notifications-concourse-deployment/blob/main/terraform/deployments/concourse/codecommit.tf)<br><br>
2. Q: What is my SSH key ID? <br>
   A: See the Terraform job output e.g. [like this.](https://concourse.notify.tools/teams/main/pipelines/deploy/jobs/deploy/builds/265#L6a75a7f4:2470) 
3. Q: Why can't I merge into `main` when using CodeCommit?
   A: This would require us to re sync CC's `main` branch back up to Github's `main` branch. This also undermines using the Github repo as the source of truth for CC's copy to be based on. This could break the nightly sync job.

## Troubleshooting
### UnrecognizedPublicKeyEncoding: Invalid public key uploaded.
SSH keys must be in RSA format. See ['Setting up your RSA key'.](https://github.com/alphagov/notifications-manuals/wiki/CodeCommit#setting-up-your-ssh-key)

