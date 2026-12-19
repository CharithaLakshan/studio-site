# Macronaut: website handoff

Filled in by: the Macronaut session, 2026-12-18. Updated 2026-12-19 for the 2.4 release.

Macronaut version described:
- **2.4** (version code 16), the current release, tagged `v2.4` in the public repository on
  2026-12-19. It adds the studio credit and fixes the notices; everything else is as in 2.3.
- **Changes since the first version of this file:** 2.4 is released (section 1), and the tagline the
  app shows no longer names a country (Open questions, the studio credit).

**Delivered as a folder, not a branch.** The public repository holds exactly one commit per release,
and the development repository is private. So this folder is shared directly.

**Sources.** Facts come from the code, with a `source:` line where it matters. Paths are relative to the
repository root.

## 1. Identity

- **Name:** Macronaut. One word, capital M only, no subtitle.
  - source: `app/src/main/res/values/strings.xml` (`app_name`).
- **Suggested slug:** `macronaut`. Confirmed by Charitha: **no**, `UNKNOWN (ask Charitha)`.
  - App 2.4 already builds its links to `products/macronaut/` and `products/macronaut/privacy/`
    (`Studio.PRODUCT_SLUG`), but doesn't show them. The slug can still change: the first release
    that shows those links will carry the confirmed one.
- **Type:** `app`.
- **What it is, in one plain sentence:** an offline Android app for logging food by weight against
  energy and macro targets, and for planning and recording strength training.
- **Tagline options (≤90 chars):**
  1. A macro tracker that never lies to you about what it knows. (59; the README's own line)
  2. An offline nutrition and training tracker for Android, with no account. (71)
  3. Food and training logs for Android, kept offline, with unknowns shown as unknown. (81)
- **Summary (≤200 chars):** Macronaut tracks food and training on Android, fully offline. A value you
  didn't enter counts as unknown, not zero, and every target shows its source. Free and open source.
  (172)
- **Who it's for:** one person, on one Android phone, who eats to a calorie and macro target and lifts
  to a plan, and wants to trust the numbers. It suits people who weigh food and read labels. It is
  not a social or coaching app.
- **Status at page launch:** `released`. It has been public since the v2.3 release on GitHub.
- **Version:** **2.4**, stable, not a beta.
  - APK: 48,521,088 bytes, SHA-256
    `0af8da8888a203e2353133c3e05d00d6be5c08e6a6a2b08a5ad85111932e5970`.
  - What changed: `CHANGELOG.md`, section 2.4.
- **Release dates (public only):**
  - **2.3**, the first public release: **2026-12-18** local time (GitHub records 2026-12-17
    20:17 UTC).
  - **2.4:** tagged 2026-12-19. Its GitHub release is dated the day Charitha publishes it.
  - Earlier versions, 1.0 (2026-08-07) to 2.2, were private and never published.
  - source: GitHub API, `releases/latest`; `CHANGELOG.md`.

## 2. Platforms

- **At launch:** `Android`.
- **Planned later:** none. `UNKNOWN (ask Charitha)` if iOS or anything else is ever wanted. The code
  is Android-only (Kotlin and Jetpack Compose).
- **Android:**
  - **Minimum OS:** Android 8.0 (API 26). source: `gradle/libs.versions.toml` (`minSdk = 26`).
  - **Target and compile SDK:** 37. source: as above.
  - **CPU architecture:** ARM64 only (`arm64-v8a`), which covers practically every Android phone
    sold since about 2017. The label scanner's native runtime is built for ARM64 only, so 32-bit-only
    and x86 phones can't install the release APK. source: `app/build.gradle.kts` (`abiFilters +=
    "arm64-v8a"`).
  - **Headsets and runtime:** not applicable.
  - **Input:** touch. The label scanner uses the phone's own camera app, or a photo from the gallery.

## 3. Price

- **Pricing model:** `free`. It is free software under GPL-3.0-or-later.
- **Price:** Free.
- **In-app purchases:** none.
- **Ads:** none. No ad SDK and no advertising ID.
- **Subscription:** no.
- **Trial / demo:** not applicable: the whole app is free.
- **Launch discount:** not applicable.

## 4. Stores

| Store | State | Public URL | App ID / package | Main? |
| ----- | ----- | ---------- | ---------------- | ----- |
| `github` | live | https://github.com/MCLakshan/Macronaut/releases | `app.macronaut` | **yes** |
| `googlePlay` | `UNKNOWN (ask Charitha)`: nothing is submitted, and no developer account was used for it | – | `app.macronaut`, if submitted | no |

- **The GitHub button:**
  - A suitable label is "Download from GitHub".
  - The Releases page is the safe target.
  - https://github.com/MCLakshan/Macronaut/releases/latest/download/macronaut.apk always serves the
    newest APK directly, and each release also carries `macronaut.apk.sha256`. People installing an APK
    have to allow installs from their browser; the README explains it.
- **The source code** is https://github.com/MCLakshan/Macronaut, licensed GPL-3.0-or-later. The
  page could link to it as "Source code".
- **Package name:** `app.macronaut`. It is permanent and never carries the studio's name.
  - source: `app/build.gradle.kts` (`applicationId`).
  - The release signing certificate's SHA-256, which the README publishes, starts
    `450ab125` and ends `0817f1`.
- **URLs the stores need from the website:**
  - GitHub needs none.
  - Google Play, if it ever happens, would need the privacy policy URL (`/products/macronaut/privacy/`)
    for the listing and for the app.
- **Another possible store:** F-Droid is not one of the site's store keys. It distributes
  open-source apps like this one. Not planned: `UNKNOWN (ask Charitha)`.

## 5. Images

All files are in `images/`. All of them are real captures of the app, taken on the Android emulator
from the 2.4 release build, with the invented demo data in `docs/sample/demo-seed.sql`. That data
contains no real person's data. The clock is the demo's "today", Monday 17 August 2026, 15:10, and the
status bar is in Android's clean demo mode. The light theme is used throughout, because it sits best on
the site's paper.

- **Hero:** `images/hero.png`, 2560×1440.
  - It contains no text, so there is no separate clean version.
  - It shows three real screens in plain drawn phone outlines (no brand) on `#E7E5E0` paper:
    Progress on the left, Today in front, and a training session on the right.
  - The phones sit inside the central 80% and inside the 1.91:1 social crop. Both were checked.
  - **Alt:** "Three phones showing Macronaut: a calendar of days coloured by how each went against
    its target, a day's calories and macros with a ring of energy left, and a strength workout
    recording a set of lateral raises."
- **Screenshots:** **portrait phone captures, 1080×2400, sent as they are** (not 16:9), as section 5.2
  allows.
  - `shot-01.png`: Today.
    - **Alt:** "Today's screen: a ring showing 1016 kcal left of 2180, bars for protein, carbs, fat,
      fibre and sodium, and the day's meals below."
    - **Shows:** the core screen. The day against its targets, and a note that some foods lack a
      nutrient, so those totals are a floor.
  - `shot-02.png`: Building dinner.
    - **Alt:** "A dinner being built from chicken breast and basmati rice, with bars showing what the
      day already holds and what this meal would add."
    - **Shows:** a meal previewed against the day before it is logged.
  - `shot-03.png`: a training session.
    - **Alt:** "A workout in progress: superset A with lateral raises and face pulls, set 1 of 3,
      with load and reps fields and last time's best."
    - **Shows:** recording a set inside a superset, with the previous session's numbers.
  - `shot-04.png`: a training plan.
    - **Alt:** "An upper/lower training plan listing each day's exercises, with sets, rep ranges and
      a superset bracket."
    - **Shows:** plans as a cycle of days.
  - `shot-05.png`: Progress, Overview.
    - **Alt:** "A calendar heatmap of 13 weeks, each day coloured on plan, near or far from its
      target, with coverage and weekly comparisons."
    - **Shows:** long-term adherence, with logging coverage stated.
  - `shot-06.png`: Progress, Nutrition.
    - **Alt:** "Weekly bars of mean calories against target over 30 days, with adherence figures
      below."
    - **Shows:** nutrition trends.
  - `shot-07.png`: Progress, Body.
    - **Alt:** "A falling weight chart with a fitted trend line, the latest weight, the change and a
      weekly rate."
    - **Shows:** the weight trend, the rate as a share of bodyweight, and a projection.
  - `shot-08.png`: Goals & targets.
    - **Alt:** "The goals form with weight, height, date of birth, sex and activity level, each with a
      line saying what it is used for."
    - **Shows:** that targets come from a named formula, with every input explained.
- **Trailer YouTube ID:** none.
  - The README has short screen recordings (GIFs) of logging a meal, scanning a label, a session and
    reordering, in `docs/assets/readme/` of the repository, if any are wanted.
  - They have no music.
- **Icon:** `images/icon.png`, 1024×1024, a square on the icon's own dark background `#0A0F12`, and
  `images/icon-round.png`, 1024×1024, a transparent circle.
  - Both are rendered from the launcher icon's vector source,
    `app/src/main/res/drawable/ic_launcher_foreground.xml`: an orange orbit and mass, with a pale
    satellite.
  - **Logo:** none. Macronaut has no wordmark beyond its name in text.
- **Rights:** all of it is Charitha's own work:
  - the app's interface, icon and invented demo data;
  - the phone outlines, which a script draws;
  - no stock, purchased or third-party art;
  - nothing copyrighted on any screen, no other companies' logos and no faces.

  The screens use the phone's own system fonts. Generated by AI: none of the images (section 10,
  AI disclosure, covers the code).

## 6. Description and features

- **What it does (a normal session):**
  - You open the app to **Today**. A ring shows the calories left, with bars for protein, carbs, fat,
    fibre and sodium against your targets.
  - To log a meal, you build it in a draft from your own foods, by weight or portion, and see what it
    would do to the day before you log it.
  - A food you don't have yet you type from its label, or photograph the label and have it read on
    the phone. Every value is then checked against the others before saving.
  - On a training day you open **Train**, start the plan's next day, and record each set's load and
    reps. A rest timer runs between sets, and last session's numbers are shown.
  - **Progress** shows how the weeks are going: adherence, nutrition, weight trend and training
    volume.
  - From time to time you export a backup file.
- **Why someone wants it:** most nutrition apps count a nutrient you didn't enter as zero. They count a
  day you didn't log as a fast, and they take food data from crowd-sourced databases of unknown
  accuracy. Macronaut keeps what it doesn't know as unknown:
  - totals that are missing something read as a floor;
  - unlogged days are left out of averages, and the screen says how many;
  - every calculated figure cites its source.

  It also works with no account and no internet, so the data never leaves the phone unless you
  export it.
- **Who it's for:** as in section 1. People who track macros carefully and train with weights.
- **What's different (checkable claims only):**
  - **No permissions.** It has no network permission and no runtime permissions. The INTERNET
    permission is actively removed from the build. source: `app/src/main/AndroidManifest.xml`; the
    audit (`tools/audit.sh`) checks the merged manifest on every release.
  - **Unknown is not zero.** A missing nutrient is stored as unknown (`null`), and totals that
    include one are marked, for example "79+?".
  - **Days you didn't log** are excluded from averages, and the count of excluded days is shown.
  - **Every calculated figure names its source:**
    - BMR: Mifflin–St Jeor;
    - energy check: the 4·4·9 Atwater factors of EU Regulation 1169/2011;
    - rate of loss: Helms et al., 2014;
    - protein reference: 1.6 g/kg, Morton et al., 2018;
    - BMI: WHO classes and the Asian action points.

    source: `docs/references.md`.
  - **History doesn't rewrite itself.** Each logged entry keeps the food's nutrition as it was when it
    was logged, and targets are versioned by date.
  - **Labels are read on the phone,** by open-source models (PP-OCRv5 on ONNX Runtime). No photo is
    uploaded.
  - **No calories-burned figure,** on purpose.
  - **It is open source** (GPL-3.0-or-later), and the source is public.
- **How it was made (public parts only):**
  - **Code:** Kotlin, Jetpack Compose and Room. It is a single Android module, with no backend.
  - **Label scanner:** PP-OCRv5 models on ONNX Runtime, on the phone.
  - **Starter library:** foods from USDA FoodData Central.
  - **AI assistance:** made with an AI coding assistant, directed and reviewed by Charitha.
    Whether to say so publicly is `UNKNOWN (ask Charitha)`; see section 10.
- **Known limits:**
  - **Android only,** on ARM64 phones.
  - **English only.**
  - **The label scanner reads English labels,** and its results always need checking (it marks
    anything uncertain "CHECK").
  - **No barcode lookup,** because that needs a network.
  - **No sync between devices and no cloud backup.** Moving to a new phone is by exported file.
  - **No calories-burned estimates,** by design.
  - **The APK is about 48 MB.** Almost all of it is the scanner's models and runtime.
- **Plans (public or private):** `UNKNOWN (ask Charitha)`. Ideas noted for later in the private build
  log include timers for timed sets, custom meal names, and chart axis labels with text summaries. None
  is promised.
- **Features (4–8, one sentence each, shipping version only):**
  1. Logs meals by weight against daily calorie and macro targets, and shows what a meal would do to
     the day before it is logged.
  2. Counts a nutrient you didn't enter as unknown rather than zero, and marks every total that is
     missing something.
  3. Reads a nutrition label from a photo on the phone, then checks the values against each other
     before anything is saved.
  4. Plans and records strength training with supersets, drop sets, pyramid sets, RPE and a rest
     timer.
  5. Shows progress over weeks (adherence, nutrition, weight trend and training volume) and holds
     back any insight until there is enough data for it.
  6. Sets targets from named formulas, Mifflin–St Jeor among them, and shows the working.
  7. Works with no account, no network access and no permissions. Data leaves the phone only as a
     backup file you export.
  8. Starts empty, or with an optional library of 154 foods from USDA FoodData Central, 47 exercises
     and a beginner's plan.

## 7. System requirements

- **Tested on:**
  - The Android emulator, as a Pixel 6a: Android 16 (API 36), 2 GB RAM, 1080×2400. That covers the
    release build and every screen.
    - The x86_64 emulator image runs the ARM64 build by translation, and the label scanner doesn't run
      under translation. So the scanner is tested with the debug build and with JVM tests.
    - Five testers worked through about 700 interactions on emulators for 2.3.
  - Charitha's own phone, in daily use. Model and Android version: `UNKNOWN (ask Charitha)`.
- **Minimum:**
  - **OS:** Android 8.0 (API 26).
  - **Processor:** 64-bit ARM (`arm64-v8a`).
  - **Memory:**
    - The minimum RAM is `UNKNOWN (not measured)`.
    - Measured on the emulator: about 48 MB of memory in use on the Today screen (PSS), with the
      scanner not loaded. The scanner's models are 12.7 MB on disk.
  - **Graphics:** no requirement beyond Android's own.
  - **Storage:**
    - The download is 48.5 MB.
    - It takes 51 MB installed, measured on the emulator.
    - Data is about 1 MB for three months of entries, measured with the demo data.
  - **Network:** not required, and not used.
  - **Google Play services:** not required.
  - **Other:** installing from GitHub means allowing installs from the browser or file manager.
- **Recommended:** none separately. The minimum is enough.

## 8. Privacy and data

1. **Personal data:**
   - None is collected by anyone: nothing leaves the phone.
   - On the phone, the app stores what you enter, in its private storage:
     - food log entries and your foods;
     - body measurements (weight, waist, body fat %);
     - a profile for the targets: height, date of birth, sex (used only for the BMR constant) and
       activity level;
     - targets, cheat days, and training plans and sessions.
   - It holds no names, emails, device IDs, advertising ID, IP addresses, location or contacts.
   - source: the Room entities in `app/src/main/java/app/macronaut/data/db/entity/`.
2. **Analytics:** none, and no SDK for it. ONNX Runtime's telemetry provider is removed from the
   manifest, and the runtime is told to send nothing.
   - source: `AndroidManifest.xml` and `data/ocr/OnnxModelRunner.kt`.
3. **Crash reporting:** none.
4. **Ads / ad ID:** none, and the advertising ID is never read.
5. **Accounts:** none. No sign-in of any kind.
6. **Network calls (host → why):** **none**. The app can't make one: the INTERNET permission is
   removed, and the release audit checks the merged manifest. From 2.4, two links in Settings (the
   source code and the studio's website) open the phone's **browser** at a fixed address. The app
   itself still connects to nothing, and nothing about the user is sent.
7. **Local storage:**
   - **Database and settings:** a Room database (`macronaut.db`) and a settings file (DataStore
     `macronaut_prefs`), both in the app's private storage.
   - **Android backup:** Android Auto Backup and device-to-device transfer are turned off
     (`allowBackup="false"`, `data_extraction_rules.xml`), so the data never goes to Google Drive.
   - **Label photos:** written to the app's cache (`cacheDir/scan/`) for the one hand-off to the
     camera app, and deleted when the review closes. They aren't stored in the database or the
     backup.
   - **Logs:** none are written.
8. **User content:**
   - The user creates foods, logs, plans and measurements.
   - **Export:** the user can write a backup as a JSON file to a place they choose, through Android's
     file picker.
   - **Import:** the user can import a backup, a library file or a plan file the same way.
   - Nothing is uploaded.
9. **Permissions (permission → why):** **none requested**.
   - INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS and CAMERA are explicitly removed. The camera
     is reached through the camera app, which needs no permission.
   - The merged manifest has one entry, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. AndroidX declares it
     for the app's own internal receivers, it is signature-level, and it grants nothing.
   - source: `AndroidManifest.xml`; `tools/audit.sh`.
10. **Third parties (name → policy link):** none receive any data.
11. **Purchases:** none.
12. **Children:** not aimed at children, and there is no age gate. The README advises anyone under 18,
    pregnant, managing a medical condition or with a history of disordered eating to set targets with
    a health professional. It also says it isn't medical advice.
13. **Retention and deletion:** nothing is stored on any server. Data stays on the phone until the user
    deletes entries, clears the app's storage, or uninstalls the app. Exported files are the user's own
    files.
14. **Play Data safety draft (for Charitha to confirm in the Play Console):**
    - **Does the app collect or share any of the required user data types?** No. All data is
      processed and stored only on the device, and Google's definitions don't count that as
      collection.
    - **Is all user data encrypted in transit?** Not applicable: nothing is transmitted.
    - **Can users request that data is deleted?** There is no server-side data. Users delete data in
      the app, or by clearing storage or uninstalling.
    - **Health and fitness data** (weight, nutrition, workouts) is handled on the device only. Answer
      "not collected".
- **How this was checked:**
  - the source manifest and the release build's merged manifest;
  - the full release dependency tree (no analytics, crash, ad or Google Play services libraries);
  - the Room entities;
  - the backup and extraction rules;
  - the scanner's FileProvider paths;
  - the code that writes, reads and deletes the scan photo.

  The app's own `PRIVACY.md` in the repository says the same, and a policy should agree with it.

## 9. Licensing

- **Macronaut licence:** open source, `GPL-3.0-or-later`, https://github.com/MCLakshan/Macronaut.
- **End-user terms:** the GPL itself. There is no separate EULA, and downloads are under GitHub's
  terms.
- **Copyright line and holder:** `© 2026 M. Charitha Lakshan`.
  - The holder is Charitha personally, not the studio.
  - 2026 is the year of the first version, 1.0.
  - From 2.4 the app's About panel shows it in exactly this form. 2.3 and earlier wrote
    "M.C. Lakshan".
- **Trademarks:** none registered, as far as the repository shows. `UNKNOWN (ask Charitha)`.
- **Third-party notices:** `licences/THIRD-PARTY-NOTICES.md` (complete: **yes**, from the release
  dependency tree and the assets). The notice text as it ships in the app is in
  `licences/NOTICES-as-shipped.txt`.
- **Website attribution required:** none. A credit to USDA FoodData Central for the starter library's
  data is a courtesy, not a condition.
- **Source-code offer required:**
  - Yes, for Macronaut itself under the GPL.
  - It is met by the public repository, with a tag per release, and by the app's Source code link.
- **Risks / conflicts:** none. One note on the Space Grotesk font (OFL) is in the notices file.

## 10. Ratings, content, accessibility

- **Age rating:** not rated yet. No IARC questionnaire has been done, because it isn't on Google Play.
- **Content descriptors:** none: no violence, language, user interaction, purchases or gambling. It is
  about food intake and body weight, with the health note in section 8.12.
- **VR comfort:** not applicable.
- **Languages:** English only, in the interface and the documentation, with British spelling. There are
  no translations, subtitles or audio.
- **Accessibility options (only what really exists):**
  - **TalkBack:**
    - every icon button has a spoken name;
    - chips announce whether they are selected;
    - the studio's name is read once.
  - **Touch targets:** icon buttons are 48 dp.
  - **Text size:** text follows the system font size. Labels keep their width at large sizes, and the
    bottom bar's labels stop growing at 1.3×.
  - **Theme:** dark and light follow the system.
  - **Colour:** the nutrient colours were chosen to stay distinguishable from the on-plan, warning
    and critical colours under red-green colour-blindness simulation (Machado 2009), and a test checks
    that.
  - **Figures never animate,** so a number is right on the first frame.
  - **Haptics:** vibration marks committed actions, and one vibration marks the end of a rest.
  - There are no remappable controls, subtitles or one-handed mode. None applies.
- **AI disclosure:**
  - **At runtime:** the label scanner uses two on-device neural-network text-recognition models.
    There is no generative AI and no AI service.
  - **Content:** no AI-generated images, audio or video.
  - **Development:** the code and text were written with an AI coding assistant (Claude Code),
    directed and reviewed by Charitha. Whether and how to disclose this is `UNKNOWN (ask Charitha)`.

## 11. Support

- **Support channel:**
  - **Bugs and questions:** GitHub Issues, https://github.com/MCLakshan/Macronaut/issues, with forms
    for bug reports and ideas.
  - **Security problems:** reported privately through GitHub's security advisories. That needs
    "Private vulnerability reporting" turned on in the repository's settings; whether it is on is
    `UNKNOWN (ask Charitha)`.
  - **Email:** the studio's contact email isn't set. App 2.4 has a place for it (hidden while empty).
- **Known issues:**
  - The label scanner needs an ARM64 phone. The release APK is ARM64-only anyway.
  - Labels in languages other than English aren't read.
  - Nothing else is open.
- **Updates / changelog:**
  - **Updates:** yes, it is maintained. Each release gets a GitHub release with the APK and its
    checksum, and updating keeps all data.
  - **Changelog:** `CHANGELOG.md` in the repository, https://github.com/MCLakshan/Macronaut/blob/main/CHANGELOG.md,
    in the Keep a Changelog format.

## 12. Placement (Charitha)

- **Featured:** `UNKNOWN (ask Charitha)`. Macronaut is released and Rotunda is in development, if that
  helps the choice.
- **Order vs Rotunda:** `UNKNOWN (ask Charitha)`.
- **Go live:** `UNKNOWN (ask Charitha)`. The product has been released since 2026-12-18, so "now" is
  possible.

## Open questions for the website session

- **The slug.** Please confirm `macronaut` with Charitha soon. App 2.4 is built to link
  `products/macronaut/` and `products/macronaut/privacy/` once they exist. They will be linked in the
  release after the pages are live, and the slug is in that release's code.
- **The privacy page.** Please base it on section 8 and the repository's `PRIVACY.md`. If the app ever
  gains a network feature, analytics or a permission, the Macronaut session will report it here first.
- **The studio credit in the app.** From 2.4 the app shows the studio's name in three places:
  - under the icon on the launch screen (Android 12 and later);
  - at the foot of the first-run screen;
  - in Settings › Made by, with the tagline "Games, VR apps and tools, made by one person." and a
    link to the website's base URL.

  Charitha removed "in Sri Lanka" from the tagline on 2026-12-19, in the app and the README, and is
  removing it from the website too. The site's tagline should now read exactly as above, so the two
  match.

  It is all built from one file (`Studio.kt`), from the studio's config values in your overview. When
  the name, tagline, domain or email changes, tell Charitha, and the app changes it in one place.
- **The GitHub button.** There is no `github` store button style yet, as far as this session knows.
  The Releases page is the most useful target.
- **Portrait screenshots.** They are 1080×2400. A gallery of three phones side by side may suit them
  better than 16:9 cover cropping.
