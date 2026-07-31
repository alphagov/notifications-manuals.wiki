**Bitwarden EU** is our password manager used to store shared credentials for external services accessed by members of the Notify team.

### Be aware the Bitwarden Web UI and Browser Extensions have a poor user experience for logging into the "EU" version:
If you encounter a "Password incorrect" or "account not found" error at any point, check to make sure you are logging into the .eu variant not the .com variant (often a drop down box that is not easy to find):

<img width="631" height="627" alt="Screenshot 2026-07-31 at 10 50 16" src="https://github.com/user-attachments/assets/c3f41649-ab61-4043-9e2b-f6b90c6e1911" />

<br>
<br>

> ⚠️ **Important:** Bitwarden is **not** used for app secrets or credentials consumed programmatically by the Notify application. If you need to make a secret available to the codebase/application, use [notifications-credentials](https://github.com/alphagov/notifications-credentials).

---

## Getting Started

### Requesting Access
To get an invite to the GOV.UK Notify Bitwarden organisation, contact one of the team leads:
* **Leads:** Ishwar, Ian, Mervi/Richard, Saurabh, James

If you are a lead:
1. invite the user in the portal under Members > Invite member, using their email address. Do not give the individual user custom access to collections at this step.
2. Add the user to the correct Group (details of groups below). Group membership will automatically give the user access to the collections they need.
3. Once the user has signed up you will need to confirm them before they can see the team vault (see below).


### Accessing the Vault
Make sure you are logging into the **EU instance** of Bitwarden:
* **Web Vault:** [vault.bitwarden.eu](https://vault.bitwarden.eu)
* **Browser Extension / Mobile Apps:** Ensure the server setting is switched from *Standard (bitwarden.com)* to **EU (bitwarden.eu)** on the login screen.

When you log in for the first time you will not see the GOV.UK Notify vault at first. You must ask an admin to "confirm" your user: go to your profile (top right corner) and find your "fingerprint phrase", supply this phrase to an Admin and ask them to confirm your user in the Admin Console section of the portal.

Once confirmed, you will be able to see the vault GOV.UK Notify. 

---

## Vault Architecture & Collections

### Individual vs. Organisation Vaults
* **Personal Vault:** For individual work-related accounts that only you need access to.
* **Organisation Vault:** For all team-wide credentials. **All shared Notify credentials must live here.**

### Collections (Shared Folders)
Our shared organisation is split into two main collections:

| Collection | Description | Access & Usage |
| :--- | :--- | :--- |
| **`Notify - Sensitive`** | Primary team collection | Accessible by all team members. Stores standard logins, shared accounts, and external service credentials. |
| **`Notify - Break Glass`** | Emergency recovery codes | Restricted access. Stores bypass credentials and recovery codes. **For emergency use only.** |

---

## Team Roles & Groups

Access permissions in Bitwarden are managed automatically via groups:

* **`Notify Leads`**: *Ishwar, Ian, Mervi/Richard, Saurabh, James* — Organisation administration, user management, and access control.
* **`Notify Engineers`**: All engineering team members — Access to standard shared collections (`Notify - Sensitive`).

---

## Helpful Resources & Links

* [Official Bitwarden Introductory Guide](https://bitwarden.com/en-gb/blog/an-introductory-guide-on-how-to-use-bitwarden-password-manager/#how-to-use-bitwarden-password-manager)
* *Tip:* Install the Bitwarden browser extension for one-click login auto-fill (`Cmd + Shift + L` on Mac, `Ctrl + Shift + L` on Windows).
