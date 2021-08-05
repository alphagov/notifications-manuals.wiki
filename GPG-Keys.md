# Overview and usage

We currently use GPG keys for:

- Encrypting and decrypting credentials in the [notifications-credentials](https://github.com/alphagov/notifications-credentials) repo.
- Signing git commits for the [notifications-broadcast-infra](https://github.com/alphagov/notifications-broadcasts-infra) repo, and possibly others in future.

A typical GPG setup looks like this (`gpg -K`):

```
sec   rsa4096 2021-02-10 [SC]
      0C199BFCBA89508A36751A199600E79E7F2F66ED
uid           [ultimate] Ben Test <ben@test.com>
ssb   rsa4096 2021-02-10 [E]
ssb   rsa4096 2021-02-10 [S]
```

It's worth understanding what this output means:

- `sec` refers to the "master" key, which can be used for signing (`S`) and certifying subkeys (`C`).
- `0C199BFCBA89508A36751A199600E79E7F2F66ED` is the public key fingerprint, for sharing with others.
- `ssb ... [E]` means an encryption subkey is present, for encrypting/decrypting credentials.
- `ssb ... [S]` means a signing subkey is present, for signing git commits.

GPG will automatically use the right key, depending on the task (signing, encrypting, etc.).

An important part of your GPG setup is the revocation certificate, which you **must** keep safe somewhere else, such as Google Drive. In the event your keys are lost or compromised, you will need this to avoid your key being valid forever.

# Get the GPG tools

This manual is written using the `gpg` command line. **Make sure you have v2.0 or greater**. 

Graphical tools are available, but may not offer all the functionality needed for the following steps (and have also been known to mess up the native `gpg` config).

```
gpg --version

# if needed
brew uninstall gpg --ignore-dependencies

brew install gnupg
```

# Creating a new key

Ideally the keys should be created on your Yubikey in the first instance, as this is more secure. This way, if your Mac is compromised the keys are still safe as they're kept on the Yubikey and never exposed in the file system.

There are also instructions here for creating them on your Mac (local file system), if it's not possible to use your Yubikey.

## Yubikey (recommended)

First you should change the default PIN for the OpenPGP applet on the Yubikey:

```
gpg --edit-card

gpg/card> admin # expose admin commands / admin mode
gpg/card> passwd # change the PIN (default is 123456) and the admin PIN (default is 12345678)
```

If the applet is set to generate keys of 2048 bits (check the `key attributes` field when you run `gpg --edit-card`), change it to 4096:

```
gpg --edit-card

# follow the instructions for each key
# set kind to RSA
# set keysize to 4096
gpg/card> key-attr
```

Now generate a new key pair on on the Yubikey:

```
gpg --edit-card

gpg/card> admin # expose admin commands

# follow the instructions
# set keysize to 4096
# set expiry to 0 (never)
gpg/card> generate
```

When prompted, get the revocation key and store this somewhere safe (not on your Mac).

## Mac (local file system)

Run the following:

```
# follow the instructions
# don't make a backup
# set keysize to 4096
# set expiry to 0 (never)
gpg --full-gen-key
```

This will only generate a master key (`SC`) and an encryption subkey (`E`). If you like, you can generate a separate signing subkey (`S`) using the `gpg --edit-key` command. However, there's little point in doing this, because:

- You can't move it to your Yubikey, as we need to use the "Signature" slot for the master key (see below). This is one reason why it's better to use a Yubikey in the first instance, since the master key can then be stored separately.

- All the GPG keys are stored together anyway (on your Mac or Yubikey), and it's easy to change them if we need to. (In more security-conscious setups, you would typically store your master key offline in a safe, or something like that.)

# Upload public key

After you create your keys, make sure you upload the public key to a remote key server, so that others can verify your commits and encrypt stuff for you to see. To do this, run the following:

```
# get your key fingerprint
gpg -K

# upload your public key
gpg --send-keys <fingerprint>
```

If you encounter a `General error` here, you can try using a different keyserver.

The keyserver should be set in `~/.gnupg/dirmngr.conf`. If you don't have this file, copy [this example dirmngr.conf](https://github.com/bfrg/gpg-guide/blob/master/dirmngr.conf) and remove the `hkp-cacert` field.

Example keyservers you could use are:
- hkps://keys.openpgp.org
- http://keyserver.ubuntu.com

Then run `gpgconf --reload dirmngr`.

# Start using the key

You may see an error an error like the following:

```
gpg: public key decryption failed: Invalid ID
gpg: decryption failed: No secret key
```

This can usually be fixed with `export GPG_TTY=$(tty)`.

## Encryption

Check encryption / decryption works with:

```
echo 'message' | gpg --encrypt --armor --recipient <your email> | gpg --decrypt
```

## Commit signing

Follow the instructions [here](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work). 

You'll then want to add your gpg public key to github [here](https://github.com/settings/keys). You can get your public key by running:

```
gpg -a --export "<my name>"
```

You may want to sign commits globally, for all repos:

```
git config --global commit.gpgsign true
```

It can get a bit annoying to enter the passphrase every 5 minutes, which is the `default-cache-ttl` for the GPG key. You can edit this in `~/.gnupg/gpg-agent.conf`. Note that you'll need to run `gpgconf --reload gpg-agent` to apply the change.

**The behaviour is different if you use a Yubikey**. If you store your GPG key on a Yubikey, then it controls the caching. You only need to enter your PIN when the card is inserted, or if the card receives another command (e.g. from an authenticator app).

# Migrating to Yubikey

Following the instructions [here](https://developers.yubico.com/PGP/Importing_keys.html). Be sure to migrate **both** your master key **and** your encryption key.