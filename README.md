<img src="Enable%20PSSO%20Autofill%20Icon.png" alt="Enable PSSO Autofill" width="128">

# Enable Company Portal SSO + Autofill Extensions
![platform][platform-jamf-shield] ![language][language-zshell-shield]

A **Jamf Pro** policy script written in zsh that enables the Microsoft Entra **Platform SSO** and **Autofill** Plugin Kit extensions for the Company Portal app, for the currently logged-in console user.

---

## Script Overview

| Script | Verifies App Present | Checks Extension Status | Enables via pluginkit | Runs in Console User Context | Logs to File |
|--------|----------------------|--------------------------|------------------------|-------------------------------|--------------|
| [Enable PSSO Autofill Extensions.zsh](./Enable%20PSSO%20Autofill%20Extensions.zsh) | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Confirms Company Portal.app is installed before doing anything else
- Checks whether the SSO extension and the Autofill extension are registered and enabled in Plugin Kit
- Enables any extension found but not yet turned on
- Logs progress and results to a dated log file in the console user's `~/Library/Logs/ORG` (or `/Library/Logs/ORG` if no one's logged in)

---

## How It Works

1. **Identify Console User**
   - Reads the logged-in user via:
     ```
     stat -f %Su /dev/console
     ```
   - Extensions must be enabled in that user's context, not root's, so `pluginkit` calls are wrapped in `launchctl asuser`

2. **Preflight Check**
   - Exits if `/Applications/Company Portal.app` isn't present — no point checking for its extensions if the app itself isn't there

3. **Check Extension Status**
   - Runs `pluginkit -m` as the console user and greps for each extension bundle ID:
     - `com.microsoft.CompanyPortalMac.ssoextension`
     - `com.microsoft.CompanyPortalMac.Mac-Autofill-Extension`
   - A leading `+` in the result means the extension is already enabled

4. **Enable if Needed**
   - Any extension found but not enabled is turned on with:
     ```
     pluginkit -e use -i <bundle id>
     ```
   - Extensions not found in `pluginkit -m` at all are skipped and logged, not treated as failures

---

## Usage

Intended to run via Jamf Pro policy, as root, after Company Portal is installed and PSSO enrollment has started:

- No parameters required
- Safe to re-run — already-enabled extensions are left alone

---

## Notes for Developers

- Full password autofill (not just passkeys) also requires the `com.apple.applicationaccess_allowpasswordautofill` and `com.apple.applicationaccess_safariallowautofill` keys to be permitted via the System Restrictions payload — this script only handles the Plugin Kit side
- If Microsoft renames or versions the extension bundle IDs, update the `app_extensions` array

<!-- LINKS AND IMAGES -->
[platform-jamf-shield]: https://img.shields.io/badge/platform-jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green