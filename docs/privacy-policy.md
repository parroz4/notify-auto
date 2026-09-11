# Privacy Policy — NotifyAuto

**Last updated:** 11 September 2026

NotifyAuto ("the app") is a free, open-source Android application developed by parroz4. This policy explains what the app does with your data. The short version: **nothing leaves your device.**

## Data collected by the developer

**None.** NotifyAuto has no user accounts, no analytics, no crash reporting, no advertising and no servers. The developer receives no data about you or your device.

The app does not request the `INTERNET` permission, so it is technically incapable of sending anything anywhere. You can verify this in the app's manifest, which is public:
https://github.com/parroz4/notify-auto/blob/main/app/src/main/AndroidManifest.xml

## Data accessed on your device

To do its job, NotifyAuto needs two things, both used strictly on the device:

### 1. Notification access (`BIND_NOTIFICATION_LISTENER_SERVICE`)

Android Auto only displays notifications from messaging apps. To show notifications from other apps on your car screen, NotifyAuto must read the notifications posted on your phone. It therefore requests notification access, which you grant explicitly in Android's settings and can revoke at any time.

**What the app reads:** the source app, title and text of each notification.

**What it does with it:** for the apps you have enabled, it posts a copy of that notification in the format Android Auto can display. The copy lives in Android's notification system exactly like any other notification, and is removed when you dismiss it, when you clear the list, or when the original notification is dismissed.

**Notifications from apps you have not enabled are ignored and never copied.**

The content of notifications is never stored, logged, transmitted or analysed. It only exists in memory for the moment needed to create the copy.

### 2. List of installed apps

To let you choose which apps to forward, the app lists the applications that have an icon in your launcher (using Android's `<queries>` declaration for launcher activities). This list is displayed on screen only.

## Data stored on your device

The app stores a single piece of information, in Android's private preferences for the app:

- the package names of the apps you enabled for forwarding
- your preference for "forward only while connected to Android Auto"

This data is private to the app, never leaves the device, and is deleted when you uninstall the app.

If you have Android's automatic backup enabled, this preference file may be included in your own Google backup, under your own account, governed by Google's privacy policy. You can disable this in your device's backup settings.

## Permissions summary

| Permission | Why |
|---|---|
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Read notifications in order to forward the ones you select to Android Auto |
| `POST_NOTIFICATIONS` | Post the forwarded copies so Android Auto can display them |
| `<queries>` launcher activities | Show the list of apps you can choose from |

NotifyAuto does **not** request internet access, location, contacts, microphone, camera, storage, or any other permission.

## Children

The app is not directed at children and collects no data from anyone.

## Changes

Any change to this policy will be published on this page, with an updated date.

## Contact

Questions or concerns: open an issue at
https://github.com/parroz4/notify-auto/issues

Source code (MIT licensed): https://github.com/parroz4/notify-auto
