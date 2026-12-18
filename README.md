# <img src="icon.png" width="36" align="center" /> CancelCue

**100% Offline Free-Trial & Subscription Renewal Killer for Android**

![CancelCue Feature Graphic](feature_graphic_1024x500.png)

CancelCue helps you track free trials and recurring subscriptions and sends offline `AlarmManager` alerts before you get charged — with **zero internet permissions**, **zero analytics**, and **zero accounts**.

---

## Key Features

- **100% Offline & Private:** Does not declare `android.permission.INTERNET` or `ACCESS_NETWORK_STATE`. All data stays locally on your device in Room SQLite.
- **Urgent Trial Alerts & Dashboard:** Track monthly/annual spend, money saved from cancelled trials, and filter/sort upcoming renewals.
- **Two Dashboard Styles & Themes:** Switch between **Light (Action-First)**, **Dark (Fintech Slate)**, **System**, and **Material You Dynamic Color**, plus **Compact Action-First** or **Fintech Countdown Rings** card layouts.
- **Renewal Calendar:** Visual monthly grid with color-coded dots for trial endings, renewals, and cancelled items.
- **Multi-Currency Support:** Choose from `USD ($)`, `INR (₹)`, `EUR (€)`, `GBP (£)`, `JPY (¥)`, `CAD (C$)`, `AUD (A$)`, and `SGD (S$)`.
- **OEM-Hardened Offline Alarms:** Uses `AlarmManager` (including `AlarmClock` High-Reliability mode), `BootReceiver` reboot rescheduling, Battery Optimization status check, and `Autostart & Background` settings shortcut.
- **Local JSON Backup:** Export and import your subscriptions locally via Android's Storage Access Framework.

---

## Screenshots

| Dashboard (Light) | Dashboard (Dark) | Renewal Calendar | Add Trial & Alarm | Offline Settings |
| :---: | :---: | :---: | :---: | :---: |
| ![Dashboard Light](screenshot_1_dashboard_light.png) | ![Dashboard Dark](screenshot_2_dashboard_dark.png) | ![Calendar](screenshot_3_calendar.png) | ![Add Trial](screenshot_4_add_trial.png) | ![Settings](screenshot_5_offline_settings.png) |

---

## Privacy Policy

Read the full Privacy Policy in [PRIVACY_POLICY.md](PRIVACY_POLICY.md) or [privacy-policy.html](privacy-policy.html).

---

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose (Material 3)
- **Local Database:** Room SQLite + `SharedPreferences`
- **Reminders:** `AlarmManager` (`setAlarmClock` / `setExactAndAllowWhileIdle`) + `BroadcastReceiver`
- **Target / Min SDK:** Target SDK 36 (`compileSdk 36`), Min SDK 26
