# Backup: one switch per cloud account — Patchmanager patch for Sailfish OS

In **Settings → Backup**, "Automatically back up to" is a list where only one account can be selected. This patch replaces it with **one switch per cloud account**, so automatic backups can be turned on for several accounts, or turned off for each of them separately.

It also works on accounts that already exist: no need to remove an account and add it again, with or without the backup option, just to change whether it is backed up.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**. It applies unchanged to **5.2.0.23**, which my phone runs now. Switching was tested with two OneDrive accounts; a Dropbox account is listed but was not switched on.

Discussion: https://forum.sailfishos.org/t/37907

![One switch per cloud account (French UI, account names hidden)](screenshots/backup-switches.png)

## Why

Each cloud account has its own backup schedule, but the page only shows the first enabled one. If two accounts end up with an enabled schedule, choosing "None" turns off only the one displayed: the other keeps backing up every night until the page is reopened and "None" is chosen again.

## What changes

- One switch per cloud account. Turning one on no longer turns the others off.
- Frequency, day, time and connection are shared: a change is saved to all enabled accounts, and an account that is turned on takes the settings displayed (if another account is already on).
- Opening the page no longer rewrites the schedule of the account displayed.
- With a weekly backup, changing the time no longer resets the day to Sunday.
- "Add cloud account" is now below the switches.

The texts come from the existing translations, so the page stays in the language of the phone.

## How it works

The patch touches one QML file, `/usr/lib64/qt5/qml/Sailfish/Vault/BackupSettingsItem.qml`. It uses the same `AccountSyncManager` calls as the original page.

## Install

1. Install [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.
2. As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-backup-multi-account/` (it must contain `patch.json` and `unified_diff.patch`).

   In a terminal on the phone, open a root shell with `devel-su`, then:

   ```
   mkdir -p /usr/share/patchmanager/patches/bigbob.fun-backup-multi-account && cd /usr/share/patchmanager/patches/bigbob.fun-backup-multi-account
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-backup-multi-account/HEAD/patch/patch.json
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-backup-multi-account/HEAD/patch/unified_diff.patch
   ```
3. In Settings → Patchmanager, apply **Backup: one switch per cloud account (bigbob.fun)**.
4. Close and reopen the Settings app.

To remove it, unapply the patch in Patchmanager. The schedules already saved are kept: turn off the accounts you do not want before removing it, as the original page shows only one of them.

## Limits

- Only tested on the Jolla Phone (2026), Sailfish OS 5.2.0.22; applies unchanged to 5.2.0.23. The patch declares only these versions as compatible, and the path is for 64-bit devices.
- The weekly and monthly frequencies were not tested.
- Different times or frequencies per account are not possible.

## Licence

My changes are released under the BSD 3-Clause licence. The context lines inside `unified_diff.patch` come from Jolla's file and remain under its original licence (jolla-vault: proprietary, © Open Mobile Platform LLC / Jolla Ltd.).

---

(Written with help from Claude Code; tested and checked by me.)
