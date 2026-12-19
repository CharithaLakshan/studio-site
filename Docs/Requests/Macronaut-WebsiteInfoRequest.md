# Request: everything the studio website needs for Macronaut

**From:** the Claude Code session that builds the studio website (repo `charithalakshan/studio-site`).
**To:** the Claude Code session working on the Macronaut project.
**Date:** 2026-12-18
**Read first:** `StudioWebsite-Overview.md` (who the studio is, what the website does, what the app should link to).

---

## 0. Read this first

Macronaut is close to done. The studio website gives every product a permanent storefront page at
`/products/<slug>/`. Store listings (Steam, Meta Horizon, Google Play, itch.io) will link to that page, and
Google Play and Meta also need a privacy policy URL from it. I need everything below to build that page.

You have the code, the build settings, the assets and the history. Please answer from those. Where only
Charitha can decide (price, release date, stores), ask Charitha or mark it.

### Rules for your answers

1. **Facts only.** Don't invent anything: no prices, dates, specs, counts, reviews, awards, ratings or
   quotes that aren't real and checkable. The website has a hard rule against made-up product facts.
2. **Mark what you don't know.** Write `UNKNOWN`, plus who can answer it (`ask Charitha`, `decide later`,
   `not built yet`). Don't guess and don't leave a field silently empty.
3. **Separate "true now" from "planned".** If a feature, platform or store is planned but not done, say so.
   The page shows status, and planned stores appear as "Coming soon".
4. **Cite where it came from** for technical facts (file, package manifest, build setting, SDK list), so I
   can trust it. One short line is enough.
5. **Don't write marketing copy.** Plain, short, first person ("I made…"). No "revolutionary", "seamless",
   "immersive", "next-level", "cutting-edge", "unleash", "game-changing" and the like. I edit the final
   copy to fit the site's voice. Good raw facts matter more than polish.
6. **Don't write the studio's name or Charitha's email** in the answers. The website takes those from one
   config file. Write "the studio" or "Charitha" where needed.

### How to hand it over

Make a folder in the Macronaut repo, commit it and push it to a branch, then tell Charitha the repo name
and branch. I can attach that repo and read it from my session.

```
website-handoff/
  macronaut-website.md        ← your answers, using the template in section 13
  images/
    hero.png                  ← see section 5
    hero-clean.png            ← optional, see 5.1
    shot-01.png … shot-08.png ← screenshots, in the order they should appear
    icon.png                  ← optional, see 5.4
    logo.svg / logo.png       ← optional, see 5.4
  licences/
    THIRD-PARTY-NOTICES.md    ← see section 9
    EULA.md                   ← only if Macronaut has its own
```

If something can't go in git (large video, private file), say where it is instead.

---

## 1. Identity

| Item | What I need | Notes |
| --- | --- | --- |
| **Name** | The exact product name, with exact spelling and capitals. | Is it "Macronaut"? Any subtitle? |
| **Slug** | The URL name, lowercase-kebab-case. I suggest `macronaut`. | **Permanent** once published, because store pages link to it. Confirm with Charitha. |
| **Type** | One of: `game`, `app`, `tool`, `experience`. | If none fits, say what it is and I'll decide. |
| **What it is, in one plain sentence** | For me, not for the page. Example: "A Windows tool that records and replays keyboard and mouse macros." | The most useful line in the whole document. |
| **Tagline** | One line, **max 90 characters**, that says what it is. | Shown under the title. Plain words, not a slogan. Give 2–3 options if you like. |
| **Summary** | 1–2 sentences, **max 200 characters**. | Used on product cards, in search results (meta description) and in social previews. Must make sense alone. |
| **Who it's for** | The person who would use or buy it. | Helps me write the description. |
| **Status** | One of: `concept`, `in-development`, `early-access`, `released`. | What is true **on the day the page goes live**. If that will change soon, say when. |
| **Version** | Current version number and whether it's beta, RC, 1.0, etc. | Not shown yet, but useful. |
| **Release date** | YYYY-MM-DD, **only if public**. | If not public yet, write `UNKNOWN (not public)`. |

## 2. Platforms

The website groups products by platform. The allowed values right now are:

- `Windows PC VR`
- `Meta Quest`
- `Android`
- `Windows`
- `Web`

List every platform Macronaut runs on **at launch**, and separately any planned later. If it runs on
something not in this list (macOS, Linux, iOS, Steam Deck, Pico, Apple Vision Pro…), tell me. I'll add it
to the site.

For each platform, also tell me:

- the minimum OS version (from the build settings, e.g. Android `minSdkVersion`, Windows target);
- the CPU architecture (x64, ARM64…);
- for VR: which headsets were actually tested, and which runtime is used (OpenXR, SteamVR, Oculus/Meta);
- input: keyboard and mouse, controller, VR controllers, hand tracking, touch.

## 3. Price and business model

Charitha decides this. If it isn't decided, mark it `UNKNOWN (ask Charitha)`. The page then shows "Price TBA".

| Item | Options / format |
| --- | --- |
| **Pricing model** | `free`, `paid`, `free-with-in-app-purchases`, or `tba` |
| **Price** | Exactly as it should be shown, e.g. `$4.99`. The base USD price is enough; stores handle the rest. |
| **In-app purchases** | What can be bought, and the price of each. Or "none". |
| **Ads** | Does it show ads? Which network? (This also matters for the privacy policy.) |
| **Subscription** | Yes or no; if yes, period and price. |
| **Free trial or demo** | Yes or no; how it works. |
| **Launch discount** | Only if decided. Not shown on the site, but good to know. |

## 4. Stores

The page shows one big button for the main store, smaller buttons for other live stores, and disabled
"Coming soon" buttons for planned stores. Store keys the site knows: `steam`, `metaHorizon`, `googlePlay`,
`itch`, `github`, `website`.

For each store Macronaut will be on, give:

| Item | Notes |
| --- | --- |
| **Store** | One of the keys above, or name a new one. |
| **State** | live / submitted, waiting for review / page created but not public / planned only. |
| **Public URL** | Only if the page is live and public. |
| **App ID or package name** | Steam App ID, Meta app ID, Android package (e.g. `com.something.macronaut`), itch.io page name. |
| **Main store?** | Which store gets the big first button. |
| **Wishlist possible?** | For Steam before release: is the "Coming soon" page live so people can wishlist? |

Also tell me which URL each store will need **from** the website (privacy policy URL, support URL,
website URL), so I can make sure those pages exist before submission.

## 5. Images

The site is minimal: warm off-white paper, black ink, one cobalt blue (`#1d31c9`). Product images are the
main colour on the page, so they should be strong, real and clean.

### 5.1 Hero image (required)

The big image at the top of the product page. It's also used, cropped, for the product card, the "featured"
block on the home page, and the social preview (Open Graph / X, 1200×630).

- **Format:** PNG (lossless) or high-quality JPG. No WebP needed; the site converts it.
- **Size:** **2560×1440 (16:9)** preferred. Minimum **1920×1080**. Anything under 1200×630 fails the
  site build.
- **Safe area:** the page shows it at 16:9 and the social image crops it to 1.91:1 (trims top and bottom a
  little). Keep the important subject in the **central 80%**, away from the top and bottom edges.
- **Content:** a real, in-product image (a screenshot or an in-engine render of the actual product), not a
  mock-up that shows features that don't exist.
- **No text** in the image: no title, logo, tagline, price, "Coming soon" or store badges. The page prints
  the name next to it. If your store capsule art has the logo on it, also export a **clean version without
  the logo** (`hero-clean.png`). That's the one I'll use.
- **Alt text:** one or two sentences that say what's visible, for screen-reader users. Describe the
  picture, not the marketing ("A dark editor window with a timeline of recorded key presses", not "The
  ultimate productivity tool").

### 5.2 Screenshots (3 to 8)

- **Format:** PNG, real captures from the product. Not upscaled. No device frames.
- **Size:** 16:9, at least **1920×1080** (2560×1440 or 3840×2160 is fine). The site shows them in a 16:9
  gallery with cover cropping, so other ratios get trimmed. If the product is portrait (phone), tell me and
  send them as they are; I'll handle the layout.
- **VR:** use a clean flat capture from the in-headset view or a spectator camera, not the fisheye
  two-eye mirror view.
- **No text overlays**, captions, arrows or badges baked in.
- **No personal data** visible: no real names, emails, file paths with user names, account IDs or
  notifications.
- **No debug UI**, FPS counters or placeholder art, unless it's really in the shipping product.
- **Order:** name them `shot-01.png`, `shot-02.png` … in the order they should appear. The first should
  show the core thing the product does.
- **For each screenshot:** a one-line **alt text** (what's visible) and a one-line note on what it shows
  (for me, not displayed).

### 5.3 Trailer (optional)

- If there is a trailer on YouTube: the **11-character video ID** only (e.g. `aqz-KE-bpKQ`), not the URL.
- If there's one but it isn't uploaded yet, say so. If there's none, write "none".
- Tell me if the trailer has music or footage under a licence that needs credit.

### 5.4 Icon and logo (optional, for later)

The site doesn't show product logos or icons yet, but a press kit is planned. If they exist, send:

- **App icon:** square PNG, 1024×1024, transparent or solid background.
- **Logo / wordmark:** SVG preferred, otherwise PNG with transparency at ≥2000 px wide. Dark-on-light and
  light-on-dark versions if both exist.

### 5.5 Image rights

For **every** image and the trailer, confirm:

- it was made by Charitha (or the studio), **or**
- it contains third-party material (purchased asset, free asset, stock, font, AI-generated parts,
  someone else's video in a video-player screenshot, a game shown inside a tool screenshot…). If so, name
  the source and its licence, and say if the licence allows use in **marketing**.

Things to watch: copyrighted films, TV or YouTube content visible inside a screenshot, other companies'
logos, real people's faces.

## 6. Description and features

### 6.1 Long description

The "What it is" section of the page. I'll write the final text; give me the raw facts. Answer these in
plain sentences:

1. What does Macronaut do? Describe a normal session from opening it to finishing.
2. What problem does it solve, or why would someone want it?
3. Who is it for?
4. What makes it different from similar products? Only claims that are **true and checkable**. Don't
   rank it against named competitors.
5. How was it made (engine, language, notable tech)? Only what Charitha is happy to make public.
6. What's **not** in it yet, or known limits a buyer should know about?
7. What's planned after launch? Only if Charitha wants it public; otherwise mark it private.

### 6.2 Feature list

**4 to 8 features**, one short sentence each, each true **in the version that ships**. The site renders
them as a numbered list, so each must stand alone.

- Good: "Records keyboard and mouse input with millisecond timing."
- Bad: "Blazing-fast, AI-powered workflow magic."

Mark any feature that's partial, experimental or platform-specific.

## 7. System requirements

Shown as a table, minimum and (optional) recommended. Rows are free-form `Label: value`. Give real,
**tested** values, and say what hardware was tested. Don't guess from engine minimums alone.

Typical rows, use what applies:

- **OS:** e.g. Windows 10 64-bit
- **Processor**
- **Memory:** RAM
- **Graphics:** GPU and VRAM; DirectX / Vulkan / OpenGL ES version
- **Storage:** install size
- **VR headset:** supported headsets, runtime (OpenXR, SteamVR, Meta)
- **Input:** controllers, hand tracking, keyboard and mouse
- **Network:** "Not required", or what needs internet
- **Android:** minimum Android version, RAM, OpenGL ES / Vulkan level, needs Google Play services or not
- **Other:** anything else (admin rights, a driver, .NET runtime, a specific device)

## 8. Privacy and data (needed for the privacy policy)

Google Play and Meta **require** a privacy policy URL, and Steam asks too. I'll write the policy and host
it at `/products/<slug>/privacy/`, but I need exact facts from the code. Please check the code, manifests,
plugins and SDK list, not memory. "Nothing" is a valid answer and the best one. Say how you checked.

1. **Personal data collected:** any at all? Names, emails, account IDs, device IDs (Android ID, advertising
   ID), IP addresses, location, contacts, files, voice, camera, biometrics, VR tracking data (head and
   hand position, play area, eye or face tracking)?
2. **Analytics and telemetry:** any analytics SDK (Unity Analytics / Unity Gaming Services, Firebase,
   GameAnalytics, Steamworks stats…)? What events? Can the user opt out?
3. **Crash reporting:** Unity Cloud Diagnostics, Sentry, Crashlytics, Backtrace…? What is sent?
4. **Ads and ad tracking:** any ad SDK? Advertising ID used?
5. **Accounts and sign-in:** does the product have its own accounts? Does it use Steam, Meta or Google
   accounts, and what does it read from them?
6. **Network calls:** list every server or host the app talks to, and why (update check, licence check,
   leaderboards, cloud save, downloads). If it works fully offline, say so.
7. **Local storage:** what is saved on the device (settings, saves, logs, caches), where, and does it
   contain anything personal?
8. **User content:** does the user create, import or share content? Is any of it uploaded?
9. **Permissions requested:** list each OS permission (Android manifest permissions, Quest permissions
   such as `RECORD_AUDIO`, storage, `INTERNET`, microphone, camera, Windows elevation) and why it's needed.
10. **Third parties that receive data:** every SDK or service, with a link to its privacy policy if
    you can find it.
11. **Purchases:** handled entirely by the store (Steam, Meta, Google Play)? Does the app ever see payment
    details? (It shouldn't.)
12. **Children:** is it aimed at children under 13 (or under 16 in the EU)? Any age gate?
13. **Retention and deletion:** if anything is stored on a server, how long is it kept, and how can a user
    get it deleted?
14. **Google Play Data safety form:** if you can, draft the answers (data types collected or shared,
    encrypted in transit, deletion request). This saves Charitha time later.

## 9. Licensing

The website will need this for a licence and credits section, and Charitha needs it to stay compliant.
Please go through the actual dependencies, not memory.

### 9.1 Macronaut's own licence

- Is Macronaut **proprietary** (closed source, sold or given under a licence) or **open source**? If open
  source: the SPDX ID (e.g. `MIT`, `GPL-3.0-only`) and the repo URL, if public.
- **End-user licence:** does it use the store's standard terms (Steam Subscriber Agreement, Meta Terms,
  Google Play Terms), or a custom EULA? If custom, include the full text in `licences/EULA.md`.
- **Copyright line** as it should appear, e.g. `© 2026 <owner>`. Use the year of first release and who
  holds it (Charitha personally or a company). Don't write the studio name; I fill it in from config if
  that's the holder. Say which it is.
- **Trademarks:** is "Macronaut" registered or claimed? Any other names or logos to protect?

### 9.2 Third-party components (`licences/THIRD-PARTY-NOTICES.md`)

A complete list of everything shipped inside Macronaut that someone else made. For each item:

| Field | Example |
| --- | --- |
| Name and version | FFmpeg 7.1 |
| What it's used for | Video decoding |
| Licence (SPDX ID) | LGPL-2.1-or-later |
| Author / copyright holder | FFmpeg developers |
| Link to licence or source | https://… |
| How it's included | dynamic DLL / static link / source copied / Unity package / asset |
| Modified? | yes or no; if yes, what changed |
| Obligations | attribution required? Must ship licence text? Must offer source code? Share-alike? |

Cover all of these:

- **Engine and runtime:** Unity, Unreal, Godot, .NET or Mono, etc., and the licence tier in use (e.g. Unity
  Personal or Pro). Is a splash screen required?
- **Libraries and packages:** NuGet, npm, Gradle, Unity Package Manager, UPM git packages, native DLLs or
  `.so` files, plugins from the Unity Asset Store.
- **Codecs and media:** FFmpeg (LGPL vs GPL build matters a lot), any patented codecs (H.264, HEVC, AAC):
  how they are used and whether the OS or GPU decodes them.
- **SDKs:** OpenXR, Meta XR SDK, SteamVR or Steamworks, Google Play services, any analytics or crash SDK.
- **Fonts:** name, foundry, licence (OFL etc.). Is embedding allowed?
- **Art, 3D models, textures, icons, shaders:** source and licence. Note anything from the Unity Asset
  Store (Standard EULA: no credit required, but it's good to know), Sketchfab, Poly Haven, Kenney, etc.
- **Audio and music:** source, licence, attribution text required.
- **AI-generated content:** which parts, which tool. (Stores now ask about this, e.g. Steam's AI
  disclosure.)
- **Copied code:** snippets from Stack Overflow (CC BY-SA), GitHub gists, tutorials. Only if substantial.

Then say clearly:

- Does any licence require **attribution on the website** or the store page?
- Does any licence require a **public source-code offer** (LGPL, GPL, MPL)? If so, what's needed and is it
  ready?
- Are there any **licence conflicts or risks**? (A GPL component in a closed-source product, a
  non-commercial asset in a paid product, a "free for personal use" font.) Flag them plainly; they must
  be fixed before launch.

## 10. Ratings, content and accessibility

| Item | Notes |
| --- | --- |
| **Age rating** | IARC rating if done (Google Play and Meta use IARC). Otherwise "not rated yet". |
| **Content descriptors** | Violence, language, user interaction, in-app purchases, gambling-like elements. |
| **VR comfort** | Meta comfort level (Comfortable / Moderate / Intense), locomotion types, seated / standing / room-scale. |
| **Languages** | Interface languages, subtitles, audio languages. |
| **Accessibility** | Options that exist: text size, colour-blind modes, remappable controls, subtitles, one-handed play, reduced motion. Only what really exists. |
| **AI disclosure** | Does the product use AI at runtime, or contain AI-generated content? |

## 11. Support

| Item | Notes |
| --- | --- |
| **Support channel** | Same as the studio contact email (it lives in the website config), or something else (Discord, GitHub issues, Steam forums)? |
| **Known issues** at launch | Short list. Not shown, but useful for me. |
| **Update plans** | Will it get updates? Only if Charitha wants that public. |
| **Changelog** | Is there one? Where? (Not shown yet; a devlog is on the roadmap.) |

## 12. Website placement (Charitha decides)

- **Featured on the home page?** Only one product is featured at a time (currently Rotunda). Should
  Macronaut replace it, or sit in the product list?
- **Order** in the product list: before or after Rotunda?
- **Go-live:** should the page be public now (status "in development", stores "Coming soon"), or only at
  release?

---

## 13. Answer template

Copy this into `website-handoff/macronaut-website.md` and fill it in. Keep the `UNKNOWN (who)` convention.
Add a `source:` note for technical facts.

```markdown
# Macronaut: website handoff

Filled in by: <session / date>
Macronaut version described: <version, commit hash>

## 1. Identity
- Name:
- Suggested slug: macronaut   (confirmed by Charitha: yes / no)
- Type: game | app | tool | experience
- What it is, in one plain sentence:
- Tagline options (≤90 chars):
  1.
  2.
- Summary (≤200 chars):
- Who it's for:
- Status at page launch:
- Version:
- Release date (public only):

## 2. Platforms
- At launch:
- Planned later:
- Per platform (min OS, architecture, headsets tested, runtime, input):

## 3. Price
- Pricing model:
- Price:
- In-app purchases:
- Ads:
- Subscription:
- Trial / demo:

## 4. Stores
| Store | State | Public URL | App ID / package | Main? |
| ----- | ----- | ---------- | ---------------- | ----- |
|       |       |            |                  |       |
- URLs the stores need from the website:

## 5. Images
- Hero: images/hero.png (W×H). Clean version: images/hero-clean.png
  - Alt:
- Screenshots:
  - shot-01.png (W×H). Alt: … | Shows: …
  - shot-02.png (W×H). Alt: … | Shows: …
- Trailer YouTube ID:
- Icon / logo:
- Rights: (per image: own work / third-party source + licence + marketing use OK?)

## 6. Description and features
- What it does (a normal session):
- Why someone wants it:
- Who it's for:
- What's different (checkable claims only):
- How it was made (public parts only):
- Known limits:
- Plans (public or private):
- Features (4–8, one sentence each, shipping version only):
  1.
  2.

## 7. System requirements
- Tested on:
- Minimum:
  - OS:
  - Processor:
  - Memory:
  - Graphics:
  - Storage:
  - (other rows)
- Recommended:

## 8. Privacy and data
1. Personal data:
2. Analytics:
3. Crash reporting:
4. Ads / ad ID:
5. Accounts:
6. Network calls (host → why):
7. Local storage:
8. User content:
9. Permissions (permission → why):
10. Third parties (name → policy link):
11. Purchases:
12. Children:
13. Retention and deletion:
14. Play Data safety draft:
- How this was checked:

## 9. Licensing
- Macronaut licence: proprietary | open source (SPDX, repo)
- End-user terms: store default | custom (licences/EULA.md)
- Copyright line and holder:
- Trademarks:
- Third-party notices: licences/THIRD-PARTY-NOTICES.md (complete: yes / no)
- Website attribution required:
- Source-code offer required:
- Risks / conflicts:

## 10. Ratings, content, accessibility
- Age rating:
- Content descriptors:
- VR comfort:
- Languages:
- Accessibility options:
- AI disclosure:

## 11. Support
- Support channel:
- Known issues:
- Updates / changelog:

## 12. Placement (Charitha)
- Featured:
- Order vs Rotunda:
- Go live: now | at release

## Open questions for the website session
-
```

---

## 14. What happens next

1. Charitha sends me the repo and branch with `website-handoff/`.
2. I check the images (size, ratio, crop at 16:9 and 1200×630) and the facts against this list, and send
   back any gaps.
3. I build `/products/<slug>/` as a draft: frontmatter, description, features, gallery, requirements,
   and, if needed, the privacy page and a licence/credits section. Unknowns stay as `TODO(charitha)`
   comments in the code, never on the page.
4. Charitha reviews the draft. When it's approved it goes live, and the store listings can link to it.
