# Changelog

All notable changes to NotifyAuto, newest first. Each version has a matching
[GitHub release](https://github.com/parroz4/notify-auto/releases) with a
downloadable APK.

*🇮🇹 Ogni versione ha una riga di riepilogo in italiano in corsivo.*

---

## v2.1 — unreleased

Housekeeping release that prepares the app for distribution on Google Play.
No change to how forwarding works.

### Changed

- **`QUERY_ALL_PACKAGES` is gone.** The app list is now built from a
  `<queries>` declaration for launcher activities, which needs no special
  permission. Forwarding never relied on that permission anyway: the
  notification listener receives notifications from every app regardless.
  - Side effect: apps with **no icon in the launcher** (a few system
    components) no longer show up in the list. Their notifications can no
    longer be enabled from the UI.
- **Stricter Android Auto host validation.** Release builds now accept only
  the official Android Auto hosts, as Google Play requires. Debug builds keep
  accepting any host, so the Desktop Head Unit still connects for testing.
- **`targetSdk` and `compileSdk` raised to 36**, the level Play requires for
  new app submissions.

### Added

- A [privacy policy](https://parroz4.github.io/notify-auto/privacy-policy),
  published as a public URL because Play requires one. Short version:
  notifications are processed on the device and nothing leaves the phone.
- Screenshots of the phone and car screens in the README.

*Versione di servizio che prepara l'app per Google Play: via
`QUERY_ALL_PACKAGES` (sostituito da una dichiarazione `<queries>`, con l'effetto
che le app senza icona nel launcher non compaiono più in elenco), allowlist
ufficiale degli host Android Auto nelle build di release, targetSdk 36 e privacy
policy pubblica. L'inoltro delle notifiche funziona esattamente come prima.*

---

## v2.0 — 2026-08-01

First properly signed release. **Requires a one-time clean install.**

### Changed

- The app is signed with a dedicated 4096-bit release key (signature schemes
  v2 + v3) instead of the well-known public debug key. From this version on,
  every update installs over the previous one as usual.

### Upgrade note

Android refuses to replace an app when the signing key changes, so coming from
v1.6 or earlier you have to uninstall NotifyAuto, install the new APK, then
re-grant notification access and re-select your apps. One-time only.

*Prima release firmata con una chiave dedicata al posto di quella di debug.
Richiede una disinstallazione e reinstallazione una tantum, dopo la quale gli
aggiornamenti tornano a installarsi sopra normalmente.*

---

## v1.6 — 2026-08-01

First release aimed at an international audience.

### Changed

- **English is the default language**, with Italian applied automatically on
  Italian devices.
- README rewritten in English with an Italian section, plus Obtainium
  instructions for automatic updates from GitHub releases.

### Added

- **MIT license**: the project is properly open source and can be reused,
  forked and packaged by others.

No functional changes to forwarding: same behaviour as v1.5.

*Inglese come lingua predefinita (l'italiano resta automatico sui telefoni
italiani), licenza MIT e README bilingue. Nessuna modifica all'inoltro.*

---

## v1.5 — 2026-08-01

### Added

- **The list of forwarded notifications on the car screen.** The NotifyAuto
  icon in the Android Auto launcher now opens the list of what has been
  forwarded (source app, sender and text), newest first.
  - Tap a row to dismiss that single notification
  - *Clear all* in the top right empties the list
  - The list refreshes by itself as notifications arrive or disappear

### Changed

- Forwarded notifications carry the `CarAppExtender` extension, so the popup
  on the car screen shows the proper actions (*Mark as read* / *Reply*).

*L'icona NotifyAuto sull'auto apre l'elenco delle notifiche inoltrate, con
cancellazione singola o totale; il popup mostra le azioni corrette.*

---

## v1.4

Never published as a release.

*Mai pubblicata come release.*

---

## v1.3 — 2026-08-01

### Added

- **An icon for NotifyAuto on the car screen.** It appears in the Android Auto
  launcher (the app grid) and opens a screen with a *Clear all* button, so
  forwarded notifications can be dismissed from the car without touching the
  phone.

The icon requires **Unknown sources** enabled in Android Auto's developer
settings (already needed for forwarding). If it does not show up right away,
unplug and replug the phone.

*NotifyAuto compare nel launcher di Android Auto con una schermata e il
pulsante "Cancella tutte".*

---

## v1.2 — 2026-07-31

### Added

- **A *Clear forwarded notifications* button** on the main screen: removes
  every notification created by NotifyAuto at once, on the phone and on the
  car screen.

### Changed

- **Self-cleaning.** When the original notification is read or dismissed on
  the phone, the forwarded copy disappears on its own, so the car's
  notification centre no longer fills up with things already handled.

*Pulsante per cancellare le notifiche inoltrate e pulizia automatica quando
l'originale viene letta sul telefono.*

---

## v1.1 — 2026-07-31

### Changed

- **Enabled apps pinned to the top**, in a dedicated section with a counter,
  so they can be turned off without hunting through the categories. Disabled
  apps stay grouped by category underneath.
- The list reorders itself when the app opens, when you search and when you use
  *Enable all* / *Disable all* — but **not** when you flip a single switch, so
  the row does not slip away under your finger while selecting several in a row.

*Le app attive vanno in cima in una sezione dedicata; la lista non si riordina
mentre tocchi gli interruttori.*

---

## v1.0 — 2026-07-31

First public version. Android Auto only displays messaging-style
notifications, so everything from ordinary apps (bank, weather, reminders…) is
dropped. NotifyAuto intercepts those and re-publishes them in a format Android
Auto displays and Assistant can read aloud.

### Added

- Pick which apps get forwarded, with a switch per installed app
- Search bar by app name or package name
- *Enable all* / *Disable all*, applied to the apps matching the current search
- Apps grouped by category (Games, Social, Music, …)
- *Forward only while connected to Android Auto*, on by default
- Skips ongoing notifications (music players, foreground services) and group
  summaries

Requires Android 8.0 or later. This APK was signed with the debug key — see
v2.0 for the move to a dedicated release key.

*Prima versione pubblica: scelta delle app da inoltrare, ricerca, categorie,
inoltro solo in auto. Richiede Android 8.0.*
