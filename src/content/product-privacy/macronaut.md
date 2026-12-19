---
# Source: section 8 of the Macronaut handoff for version 2.4 (Docs/Requests/Macronaut-Handoff.md).
# Keep this in step with PRIVACY.md in the Macronaut repository.
lastUpdated: 2026-12-19
---

This policy covers the Macronaut app for Android, version 2.4 and later.

## In short

Macronaut collects nothing. It has no account, no analytics, no ads and no crash reporting, and it can't connect to the internet. Everything you enter stays on your phone.

## What the app stores on your phone

What you enter is kept in the app's private storage on your phone:

- the foods you add and the meals you log;
- body measurements: weight, waist and body fat percentage;
- a profile used to calculate your targets: height, date of birth, sex (used only for one constant in the energy formula) and activity level;
- your targets, cheat days, training plans and training sessions;
- the app's settings.

It doesn't hold your name, email address, device identifiers, advertising ID, IP address, location or contacts.

## What leaves your phone

Nothing, unless you choose to export it.

- **No network.** The app has no internet permission, so it can't send or receive anything. A check on every release confirms this.
- **Export and import.** You can save a backup as a file in a place you choose, and import a backup, a food library or a training plan the same way. Those files are yours. The app doesn't send them anywhere.
- **Links.** Two links in Settings (the source code and the website) open your phone's browser at a fixed address. Nothing about you is sent with them.
- **Android backup.** Android's automatic backup and device-to-device transfer are turned off for this app, so your data isn't copied to Google Drive.

## Label photos

When you scan a nutrition label, the photo is taken by your phone's own camera app, or picked from your gallery. Macronaut reads it on the phone. The photo is kept in the app's temporary cache only while you review the result, and is deleted when you close the review. It isn't uploaded, and it isn't saved in the database or in backups.

## Permissions

Macronaut asks for no permissions. The internet, network state, notification and camera permissions are removed from the app. The camera is reached through your camera app, which needs no permission.

## Third parties

No third party receives any data. The app contains no analytics, advertising, crash-reporting or Google Play services libraries. The text-recognition library it uses (ONNX Runtime) has its telemetry turned off and can't connect anyway.

## Children and health

Macronaut isn't aimed at children. It isn't medical advice. If you're under 18, pregnant, managing a medical condition, or have a history of disordered eating, set your targets with a health professional.

## Keeping and deleting your data

Nothing is stored on any server, so there is nothing to request. Your data stays on your phone until you delete entries in the app, clear the app's storage, or uninstall it. Exported files stay wherever you saved them until you delete them.

## Changes

If a future version changes any of this, this policy will be updated before that version is released, and the date above will change.

Questions about Macronaut can also go to [GitHub Issues](https://github.com/MCLakshan/Macronaut/issues).
