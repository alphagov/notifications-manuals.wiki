**Bitwarden EU** is our password manager used to store shared credentials for external services accessed by members of the Notify team.

> ⚠️ **Important:** Bitwarden is **not** used for app secrets or credentials consumed programmatically by the Notify application. If you need to make a secret available to the codebase/application, use [notifications-credentials](https://github.com/alphagov/notifications-credentials).

---

## Getting Started

### Requesting Access
To get an invite to the GOV.UK Notify Bitwarden organisation, contact one of the team leads:
* **Leads:** Ishwar, Ian, Mervi/Richard, Saurabh, James

If you are a lead, you can invite the user in the portal under members, using their email address. Then add the user to the correct group (details of groups below):

<img width="1037" height="279" alt="Screenshot 2026-07-30 at 14 38 33" src="https://github.com/user-attachments/assets/d16f0306-72a0-42a9-995b-206de781041a" />

<img width="1706" height="572" alt="Screenshot 2026-07-30 at 14 41 02" src="https://github.com/user-attachments/assets/90f1c34e-ef9f-44cc-ba33-bcd74a0d96c4" />


### Accessing the Vault
Make sure you are logging into the **EU instance** of Bitwarden:
* **Web Vault:** [vault.bitwarden.eu](https://vault.bitwarden.eu)
* **Browser Extension / Mobile Apps:** Ensure the server setting is switched from *Standard (bitwarden.com)* to **EU (bitwarden.eu)** on the login screen.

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
