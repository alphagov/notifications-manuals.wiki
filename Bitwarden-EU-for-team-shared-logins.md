**Bitwarden EU** is our password manager used to store shared credentials for external services accessed by members of the Notify team.

### Be aware the Bitwarden Web UI and Browser Extensions have a poor user experience for logging into the "EU" version:
If you encounter a "Password incorrect" or "account not found" error at any point, check to make sure you are logging into the .eu variant not the .com variant (often a drop down box that is not easy to find):

<img width="631" height="627" alt="Screenshot 2026-07-31 at 10 50 16" src="https://github.com/user-attachments/assets/c3f41649-ab61-4043-9e2b-f6b90c6e1911" />

Using this URL will take you directly to the EU login: [https://vault.bitwarden.eu/#/login](https://vault.bitwarden.eu/#/login) 

<br>
<br>

> ⚠️ **Important:** Bitwarden is **not** used for app secrets or credentials consumed programmatically by the Notify application. If you need to make a secret available to the codebase/application, use [notifications-credentials](https://github.com/alphagov/notifications-credentials).

---

## Getting Started

### 1) Requesting Access
To get an invite to the GOV.UK Notify Bitwarden organisation, contact one of the team leads:
* **Leads:** Ishwar, Ian, Mervi/Richard, Saurabh, James

> **If you are a lead:**
> 1. Invite the user in the portal under **Members > Invite member**, using their email address. Do not give the individual user custom access to collections at this step. The user must have SC.
> 2. Add the user to the correct **Group** ([See Team Roles Section](#team-roles--groups)). Group membership will automatically give the user access to the collections they need.
> 3. Once the user has signed up, you will need to **confirm** them before they can see the team vault (see below).
> 4. There **must** be a minimum of 3 Owners and an additional 3 admins on the team at all time. This is to ensure resilience of access.

### 2) Accessing the Vault
Make sure you are logging into the **EU instance** of Bitwarden:
* **Web Vault:** [vault.bitwarden.eu](https://vault.bitwarden.eu) <-- Bookmark this address.
* **Browser Extension / Mobile Apps:** [Download the official version from here.](https://bitwarden.com/en-gb/download/) Ensure the server setting is switched from *Standard (bitwarden.com)* to **EU (bitwarden.eu)** on the login screen.

When you log in for the first time you will not see the GOV.UK Notify vault at first. You must ask an admin to "confirm" your user ([See Team Roles Section](#team-roles--groups)): go to your profile (top right corner) > Account Settings > find your "fingerprint phrase". Message a lead who has admin or owner permissions and tell them the fingerprint phrase; ask them to click `confirm` next to your user in the Admin Console section of the portal (they will be asked to confirm your fingerprint phrase at this point).

Once confirmed, you will be able to see the vault GOV.UK Notify.

> **Future authentication**
> Authentication will be moved to EntraID in future to ensure that access from unmanaged devices is prohibited. Until this point it is your responsibility to ensure that Bitwarden is only accessed from GDS/DSIT devices.

### 3) Enable multiple MFA methods and generate store your two step recovery code

> ⚠️ **Important:** We are using the "Teams" tier for Bitwarden, which does not give us the ability to recover an account if a user gets logged out. If you lose your Master password or MFA method and you do not have a recovery key saved, then you will permanently lose access to your account and we will need to delete it. You will lose any items saved to your personal vault.

Go to your profile icon in the top right corner > Settings > In the left hand menu select Settings > Security

<img width="937" height="421" alt="Screenshot 2026-08-04 at 09 31 53" src="https://github.com/user-attachments/assets/f0af60d3-990f-4e46-85fd-127ebc410336" />
<br>
You must set the session timeout to 15 minutes and tick the option to "Require master password on browser reset".

<img width="485" height="498" alt="image" src="https://github.com/user-attachments/assets/35bb102c-1df2-4700-a650-df53e7537f4d" />


Under the Two-step login section set up the following MFA methods:
* Email
* Authenticator App
* Yubico OTP Security Key

After you have enabled an MFA method you will be able to View your recovery code:
* Store the recovery code in a safe place, if you lose access to your account it will be deleted.

Under the Master password section you may select `Log in with passkey` to make unlocking your vault convenient.

### 4) Install the Bitwarden browser extension

You will find with the browser extension you encounter the same unhelpful default to bitwarden.COM, you need to manually switch this to .EU .

> ⚠️ **Important:** You must change the default timeout of the browser extension to be 15 minutes inside the browser plugin. You can enable the biometric login for convenience.

To enable biometric login:

1. Install the bitwarden desktop app via cirrus and enable "unlock with Touch ID" (Bitwarden > Preferences > Security)
2. Set "Unlock with biometrics" in the browser app (Settings > Account Security) and allow the browser app to communicate with the native app (chrome: "Allow access to file URLs")




---

## Vault Architecture & Collections

### Individual vs. Organisation Vaults
* **Personal Vault:** For individual work-related accounts that only you need access to.
* **Organisation Vault:** For all team-wide credentials. **All shared Notify credentials must live here.**

### Collections (Shared Folders)
Our shared organisation is split into two main collections so as to facilitate the Principle of Least Privilege:

| Collection | Description | Access & Usage |
| :--- | :--- | :--- |
| **`Notify - Sensitive`** | Primary team collection | Accessible by all team members. Stores standard logins, shared accounts, and external service credentials. Most things should be stored here |
| **`Notify - Break Glass`** | Emergency recovery codes | Restricted access. Stores bypass credentials and recovery codes for external servicies e.g. statuspage. These are codes that allow bypass of MFA. **For emergency use only.** |

---

## Team Roles & Groups

Access permissions in Bitwarden are managed automatically via groups which reflect a user's role:

* **`Notify Leads`**: *Ishwar, Ian, Mervi/Richard, Saurabh, James* — Organisation administration, user management, and access control.
* **`Notify Engineers`**: All engineering team members — Access to standard shared collections (`Notify - Sensitive`).

These role-based groups ensure we use the Principle of Least Privilege. If we choose to onboard non-tech users in future, they will have a separate group.

> ⚠️ **Important:** There must be a minimum of 3 Owner role holders and 3 Admin role holders at all times to ensure team resilience.

---

## Helpful Resources & Links

* Internal [team FAQs for Bitwarden usage](https://docs.google.com/document/d/1dzLevYe7RbKLfRKIl0knDEJUNWsOYPz2ROhPbWoM5bs/edit?tab=t.0).
* [Official Bitwarden Introductory Guide](https://bitwarden.com/en-gb/blog/an-introductory-guide-on-how-to-use-bitwarden-password-manager/#how-to-use-bitwarden-password-manager)
* *Tip:* Install the Bitwarden browser extension for one-click login auto-fill (`Cmd + Shift + L` on Mac, `Ctrl + Shift + L` on Windows).
