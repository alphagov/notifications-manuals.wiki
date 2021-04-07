## When to use
Yubikeys must be used
- by developers for AWS MFA
- by developers for Github MFA
- by all Notify team members for Google MFA

Yubikeys can optionally be used
- by developers for VPN MFA
- for GPG keys (see [here](https://github.com/alphagov/notifications-manuals/wiki/GPG-Keys))

## How to use
- Do not share your yubikey with anyone
- If you are going to have your yubikey plugged into your laptop all the time, you must have it set up so that it requires a physical tap to authenticate

## Set up Google MFA

You can use your YubiKey as your 2FA device for your Google Account.

Visit your [Google account settings](https://myaccount.google.com/signinoptions/two-step-verification) to add your YubiKey as a Security Key.

As Github accounts are not administrated by GDS, if you lose your form of MFA then you may be locked out forever. Therefore, you should at the very least have recovery codes stored securely and/or have a back up form of MFA such as a OTP app.

## Set up Github MFA

You can use your YubiKey as your 2FA device for your Github account.

If you lose or break your Yubikey and you do not have a backup form of MFA for your Github account then you will lose access to your Github account permanently. There is no GDS admin who will be able to give you access back. For this reason, unlike Google, you should have a means of second MFA for Github such as recovery codes stored in a password manager.

Visit your [Github security settings](https://github.com/settings/security) to add your YubiKey as a Security Key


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

## Set up GDS VPN MFA

First, if you haven't already, you'll need to set up your VPN and request an MFA token. https://sites.google.com/a/digital.cabinet-office.gov.uk/gds/working-at-the-white-chapel-building/it-the-white-chapel-building/how-to/gds-vpn.

If you've already set it up, then you need to get the ~20 character secret code from the VPN confirmation email. Search your inbox for an email with subject "GDS VPN Enrolment" sent by 2fa.donotreply@digital.cabinet-office.gov.uk. If this no longer exists, you'll need to request a new MFA token from IT.

Once you have the token, simply run this command 

```sh
ykman oath add GDS2FA YOUR_MFA_SECRET
gds config yubikey true  # you may have already run this command while setting up your aws key
```

Then test it by running
```
gds vpn connect
```

## Getting yubikeys and replacing them
Reliability Engineering have provided the yubikeys for us to use. If a yubikey is broken or lost, Reliability Engineering will be able to advise on next steps