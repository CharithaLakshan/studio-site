---
# Source: the Macronaut session's website handoff for version 2.4 (Docs/Requests/Macronaut-Handoff.md).
title: Macronaut
slug: macronaut # PERMANENT: the app (2.4+) builds its links to /products/macronaut/ and /privacy/
type: app
tagline: An offline nutrition and training tracker for Android, with no account.
summary: Macronaut tracks food and training on Android, fully offline. A value you didn't enter counts as unknown, not zero, and every target shows its source. Free and open source.
status: released
platforms:
  - Android
pricingModel: free
price: Free
features:
  - Logs meals by weight against daily calorie and macro targets, and shows what a meal would do to the day before it is logged.
  - Counts a nutrient you didn't enter as unknown rather than zero, and marks every total that is missing something.
  - Reads a nutrition label from a photo on the phone, then checks the values against each other before anything is saved.
  - Plans and records strength training with supersets, drop sets, pyramid sets, RPE and a rest timer.
  - Shows progress over weeks (adherence, nutrition, weight trend and training volume) and holds back any insight until there is enough data for it.
  - Sets targets from named formulas, Mifflin–St Jeor among them, and shows the working.
  - Works with no account, no network access and no permissions. Data leaves the phone only as a backup file you export.
  - Starts empty, or with an optional library of 154 foods from USDA FoodData Central, 47 exercises and a beginner's plan.
featured: true
draft: false
releaseDate: 2026-12-18 # 2.3, the first public release. Current version: 2.4.
heroImage:
  src: ../../assets/products/macronaut/hero.png
  alt: "Three phones showing Macronaut: a calendar of days coloured by how each went against its target, a day's calories and macros with a ring of energy left, and a strength workout recording a set of lateral raises."
screenshots:
  - src: ../../assets/products/macronaut/shot-01.png
    alt: "Today's screen: a ring showing 1016 kcal left of 2180, bars for protein, carbs, fat, fibre and sodium, and the day's meals below."
  - src: ../../assets/products/macronaut/shot-02.png
    alt: A dinner being built from chicken breast and basmati rice, with bars showing what the day already holds and what this meal would add.
  - src: ../../assets/products/macronaut/shot-03.png
    alt: "A workout in progress: superset A with lateral raises and face pulls, set 1 of 3, with load and reps fields and last time's best."
  - src: ../../assets/products/macronaut/shot-04.png
    alt: An upper/lower training plan listing each day's exercises, with sets, rep ranges and a superset bracket.
  - src: ../../assets/products/macronaut/shot-05.png
    alt: A calendar heatmap of 13 weeks, each day coloured on plan, near or far from its target, with coverage and weekly comparisons.
  - src: ../../assets/products/macronaut/shot-06.png
    alt: Weekly bars of mean calories against target over 30 days, with adherence figures below.
  - src: ../../assets/products/macronaut/shot-07.png
    alt: A falling weight chart with a fitted trend line, the latest weight, the change and a weekly rate.
  - src: ../../assets/products/macronaut/shot-08.png
    alt: The goals form with weight, height, date of birth, sex and activity level, each with a line saying what it is used for.
# No trailer.
storeLinks:
  github: https://github.com/MCLakshan/Macronaut/releases
# TODO(charitha): Google Play is not submitted. If it ever is, add googlePlay (package app.macronaut).
primaryStore: github
systemRequirements:
  minimum:
    OS: Android 8.0 or later
    Processor: 64-bit ARM (arm64-v8a)
    Storage: 48.5 MB download, about 51 MB installed
    Network: Not required
    Google Play services: Not required
hasPrivacyPolicy: true
licence: GPL-3.0-or-later
sourceCodeUrl: https://github.com/MCLakshan/Macronaut
applicationCategory: HealthApplication
order: 1
---

Macronaut is an Android app for logging food by weight against calorie and macro targets, and for planning and recording strength training.

Most trackers count a nutrient you didn't enter as zero, and a day you didn't log as a fast. Macronaut doesn't. A missing value stays unknown, so a total that is missing something reads as a floor, like "79+?". Days you didn't log are left out of averages, and the screen says how many. Every target comes from a named formula, and the app shows the working.

It works with no account and no internet. It asks for no permissions at all; the internet permission is removed from the build. A nutrition label is read from a photo on the phone itself, and no photo is uploaded. Your data leaves the phone only as a backup file you export.

It's free and open source, under the GPL-3.0-or-later. The source code, the [changelog](https://github.com/MCLakshan/Macronaut/blob/main/CHANGELOG.md) and every release are on GitHub. Each release has the APK and its checksum, and updating keeps your data. To install it, you allow installs from your browser once; the README explains how.

## Limits

- It runs on 64-bit ARM phones only.
- It's in English only, and the label scanner reads English labels. Always check what it reads; it marks anything uncertain.
- There's no barcode lookup, because that needs a network.
- There's no sync and no cloud backup. To move to a new phone, export a backup file.
- There's no calories-burned figure, on purpose.

Macronaut isn't medical advice. If you're under 18, pregnant, managing a medical condition, or have a history of disordered eating, set your targets with a health professional.

Bugs and ideas go to [GitHub Issues](https://github.com/MCLakshan/Macronaut/issues). The optional starter library uses nutrition data from USDA FoodData Central.
