## When to use your Yubikey

All team members should either use their Yubikey or their GDS Managed mac as their MFA for logging into their Notify account. 

Developers must Yubikeys for
- AWS MFA
- Github MFA

## Set up

If you are going to have your yubikey plugged into your laptop all the time, you must have it set up so that it requires a physical tap to authenticate

- [Google MFA set up](#Set-up-Google-MFA)
- [AWS MFA set up](#Set-up-AWS-MFA)
- [Github MFA set up](#Set-up-Github-MFA)
- [GPG set up(optional)](https://github.com/alphagov/notifications-manuals/wiki/GPG-Keys)
- [Other one time passcode set up (optional)](#Set-up-OTP)

## Getting, replacing and returning a Yubikey
- [Getting a yubikey](#Getting-a-yubikey)
- [Replacing a lost or broken yubikey](#Replacing-a-lost-or-broken-yubikey)
- [Returning a yubikey](#Returning-a-yubikey)


## Set up Google MFA

You can use your YubiKey as your 2FA device for your Google Account.

Visit your [Google account settings](https://myaccount.google.com/signinoptions/two-step-verification) to add your YubiKey as a Security Key.

Alternatively, you can use your touch ID on your laptop:

- go to https://myaccount.google.com/signinoptions/passkeys
- click “+ create a passkey”
- click “create a passkey”
- optional - you might need to allow chrome to access passkeys at this point
- click “cancel” on the iCloud Keychain prompt
- click “Your Chrome Profile” on the create a passkey prompt
- click “continue”
- touch your fingerprint when prompted

When you use your Google account to log in to the GDS VPN, when prompted you will need to choose 'Get a one-time security code' as the pop up does not support your Yubikey or touch ID by default.

<img width="386" alt="image" src="https://user-images.githubusercontent.com/7228605/170997100-bec21f15-e284-45c0-b887-318349d28514.png">

Choosing this option will tell you to get a code from another device but this is misleading. You can instead just visit https://g.co/sc from your browser to get the code. 

<img width="1000" alt="Pasted Graphic" src="https://user-images.githubusercontent.com/7228605/183876059-1181e9d1-d9a9-44f5-9302-c02abe4e40c2.png">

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
- Add a new virtual MFA ("Authenticator app") device (do not choose any of the hardware options)
  - The device name that you choose must be, or start with, your GDS email address
- Click "Show secret code"
- (Optional) You can also scan the QR into an authenticator app if you wish to have a back up until you are confident that your yubikey is working. When you are confident, you should remove the QR code from your authenticator app

```
 ykman oath accounts add gds-users YOUR_MFA_SECRET --touch
```

And test it:
```
ykman oath accounts code gds-users
```

If you use the GDS CLI:
```
gds config yubikey true
```

### MFA device names with a suffix

If your MFA device name has a suffix after your email address, it needs to be added to your config file.

For example, if your MFA device name is 'sue.smith@digital.cabinet-office.gov.uk-yubikey', you need to add `mfaSuffix: "-yubikey"` to `~/.gds/config.yml`.

### Test your MFA

You can test your MFA by running
```
gds aws notify-tools -l
```

## Set up OTP
`ykman oath accounts add <account name> <secret>` and `ykman oath accounts code <account name>`

## Getting a yubikey
We buy https://www.amazon.co.uk/Yubico-Authentication-Security-Supported-Accounts/dp/B08DHL1YDL. The yubikey is purchased by getting in contact with GDS Business Operations who will provide payment details for ordering a yubikey. Ask Caley if you have any questions about the process.


## Replacing a lost or broken yubikey

### Notify access

1. Tell the team as soon as possible.
1. Arrange a video call with the developer on support to confirm your identity.
1. The developer on support will need to downgrade your Notify account from platform admin to regular user and change your authentication method back to email, using a query like this:

    ```sql
    update users
    set auth_type = 'email_auth', platform_admin = false, updated_at = now()
    where email_address = 'user.name@digital.cabinet-office.gov.uk';
    ```
1. Get a new yubikey.
1. Once you have your new yubikey, log in to Notify, set up your new key, revoke your old key and log out.
1. Log in to Notify using webauthn to check it all works correctly.
1. Ask the developer on support to log on to the database and make you a platform admin again.

### Other accounts

- For AWS access you will need to ask Reliability Engineering to reset your MFA
- For Google access you may need to ask IT to help you reset your MFA if you do not have a sufficient fall back method

## Returning a Yubikey

We would like Yubikeys to be returned to the team if you leave so they can be factory reset and given out to other team members
