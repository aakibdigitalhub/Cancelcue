# Privacy Policy for CancelCue

**Effective Date:** December 18, 2026  
**App Name:** CancelCue (Free-Trial & Subscription Renewal Killer)  
**Package ID:** `com.cancelcue.app`

---

## 1. Overview & 100% Offline Guarantee

CancelCue is built as a **100% offline** Android micro-app. Your subscription records, free-trial dates, amounts, cancellation notes, and preferences **never leave your device**.

- **Zero Network Access:** CancelCue does **not** declare `android.permission.INTERNET` or `android.permission.ACCESS_NETWORK_STATE`. It is technically incapable of making network requests.
- **Zero Third-Party SDKs:** CancelCue contains no advertising SDKs, no analytics trackers, no crash-reporting uploads, and no cloud sync services.
- **No Account Required:** You do not sign up, log in, or provide an email address, phone number, or payment method.

---

## 2. Data Stored Locally on Your Device

All data you enter is stored strictly in your device's private application sandbox:

- **Room SQLite Database (`cancelcue.db`):** Subscription/service name, category, free-trial flag, amount, billing cycle, renewal/trial-end date, reminder lead-time, active/cancelled status, and optional cancellation notes.
- **SharedPreferences (`cancelcue_prefs`):** Appearance settings (Theme Mode, Material You Dynamic Color, Dashboard Card Style) and reminder preferences (default lead-time, preferred reminder time, High-Reliability Alarm Mode).

You can delete individual records at any time inside the app, clear all data via Android App Settings, or uninstall the app to permanently remove all local data.

---

## 3. Android Permissions & Why Each Is Used

CancelCue requests only the minimal permissions required to deliver reliable offline renewal reminders:

| Permission | Android Version | Purpose & Use |
| :--- | :--- | :--- |
| **`android.permission.POST_NOTIFICATIONS`** | Android 13+ (API 33+) | Displays local device notifications alerting you before a free trial ends or a subscription renews. Requested at runtime; you can revoke it anytime in system settings. |
| **`android.permission.SCHEDULE_EXACT_ALARM`** | Android 12+ (API 31+) | Schedules exact-time offline reminders via Android `AlarmManager` (including Alarm Clock mode when enabled) so alerts fire reliably even when the device is in Doze mode. Falls back to inexact `AlarmManager` alerts if not granted. |
| **`android.permission.RECEIVE_BOOT_COMPLETED`** | Android 8+ (API 26+) | Automatically reschedules your active offline `AlarmManager` reminders after your device reboots or after an app update (`BOOT_COMPLETED` / `MY_PACKAGE_REPLACED`). |

CancelCue does **not** request `INTERNET`, `ACCESS_NETWORK_STATE`, `READ_CONTACTS`, `ACCESS_FINE_LOCATION`, `CAMERA`, or broad storage permissions.

---

## 4. User-Initiated Local Backup (Export & Import)

- **Export Backup (JSON):** Uses Android's Storage Access Framework (`CreateDocument`) so you can save a local `.json` copy of your subscriptions to a folder you choose.
- **Import Backup (JSON):** Uses Android's Storage Access Framework (`OpenDocument`) to restore subscriptions from a `.json` file you select.
- CancelCue only accesses the specific file you pick through the system file picker and never scans your device storage.

---

## 5. Children's Privacy

CancelCue does not collect, transmit, or share personal information from any user, including children under 13.

---

## 6. Changes to This Policy

If future updates introduce new permissions or features, this Privacy Policy will be updated alongside the app release.
