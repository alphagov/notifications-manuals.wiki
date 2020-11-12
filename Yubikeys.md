## When to use
Yubikeys must be used
- by developers when authenticating to AWS infrastructure

## How to use
- Do not share your yubikey with anyone
- If you are going to have your yubikey plugged into your laptop all the time, you must have it set up so that it requires a physical tap to authenticate

## Getting yubikeys and replacing them
Reliability Engineering have provided the yubikeys for us to use. If a yubikey is broken or lost, Reliability Engineering will be able to advise on next steps

## Set up for AWS access
Get the MFA secret for your AWS base user. You can find this in your password manager. It's around 60 characters long and stored as part of the data for the QR code.

```
brew install ykman
ykman oath add gds-users YOUR_MFA_SECRET --touch
gds config yubikey true
```
Then test it by running
```
gds aws notify-tools -l
```