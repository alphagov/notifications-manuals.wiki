## When to use
Yubikeys must be used
- by developers for AWS MFA

## How to use
- Do not share your yubikey with anyone
- If you are going to have your yubikey plugged into your laptop all the time, you must have it set up so that it requires a physical tap to authenticate

## Set up AWS MFA

```
brew install ykman
```

To get the MFA secret code for your user you need to

- Sign in to https://gds-users.signin.aws.amazon.com/console using your existing MFA
- Navigate to IAM
- Navigate to your user
- Navigate to Security Credentials
- Manage MFA
- Remove MFA device (if you have an existing one)
- Add a new virtual MFA device
- Click "Show secret code"
- (Optional) You can also scan the QR into an authenticator app if you wish to have a back up until you are confident that your yubikey is working. When you are confident, you should remove the QR code from your authenticator app

```
 ykman oath add gds-users YOUR_MFA_SECRET --touch
```

And test it:
```
ykman oath code gds-users
```

If you use the GDS CLI:
```
gds config yubikey true
```

Then test it by running
```
gds aws notify-tools -l
```

## Getting yubikeys and replacing them
Reliability Engineering have provided the yubikeys for us to use. If a yubikey is broken or lost, Reliability Engineering will be able to advise on next steps