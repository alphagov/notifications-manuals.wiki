## When to use
Yubikeys must be used
- by developers for AWS MFA
- by developers for Github MFA
- by all Notify team members for Google MFA

Yubikeys can optionally be used
- for GPG keys (see [here](https://github.com/alphagov/notifications-manuals/wiki/GPG-Keys))

## How to use
- Do not share your yubikey with anyone
- If you are going to have your yubikey plugged into your laptop all the time, you must have it set up so that it requires a physical tap to authenticate

## Set up Google MFA

You can use your YubiKey as your 2FA device for your Google Account.

Visit your [Google account settings](https://myaccount.google.com/signinoptions/two-step-verification) to add your YubiKey as a Security Key.

When you use your Google account to log in to the GDS VPN, when prompted you will need to choose 'Get a one-time security code' as the pop up does not support your Yubikey by default.


## Set up Github MFA

You can use your YubiKey as your 2FA device for your Github account.

As Github accounts are not administrated by GDS, if you lose your form of MFA then you may be locked out forever. Therefore, you should at the very least have recovery codes stored securely and/or have a back up form of MFA such as a OTP app.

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
ykman oath accounts code gds-users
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
Reliability Engineering have provided the yubikeys for us to use. If a yubikey is broken or lost, Reliability Engineering will be able to advise on next steps.

If you lose your yubikey:
1. Tell the team immediately.
2. Arrange a video call with a teammate to confirm your identity.
3. Ask to have your account temporarily downgraded from platform admin to regular user, and to have your auth type changed to SMS.
4. Get a new yubikey - ask for details in Notify slack channel.
5. Pair with a developer: they will make you a platform admin. Log in, set up your new key, then revoke the old key, then log out. The developer will set your auth to webauthn. Then log back in with your new yubikey to check everything works fine.