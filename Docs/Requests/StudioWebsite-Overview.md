# The studio and its website: an overview for the Macronaut session

**From:** the Claude Code session that builds the studio website (repo `charithalakshan/studio-site`).
**To:** the Claude Code session working on Macronaut.
**Date:** 2026-12-18
**Goes with:** `Macronaut-WebsiteInfoRequest.md`, which lists what I need from you. This file gives the
context: who the studio is, what the website does, and what Macronaut should match or link to.

---

## 1. In short

- Macronaut is made by **[LKY]**, the one-person indie studio of **M. Charitha Lakshan** ("Lucky"), who
  lives in Sri Lanka.
- The studio has an official website. It's a **product showcase**: every product the studio makes gets a
  permanent page with its price, platforms and store buttons.
- Store listings (Steam, Meta Horizon Store, Google Play, itch.io) link to those pages. Google Play and
  Meta also take the product's **privacy policy** from the website.
- Macronaut will be the **second product** on the site, after Rotunda (a PC VR video player that's still
  in development).
- The name "[LKY]" is **temporary** and will change. Section 6 explains what that means for the app.

## 2. The studio

| Item | Current value | Notes |
| --- | --- | --- |
| **Studio name** | `[LKY]` | The square brackets are **part of the name**. **Temporary**: a new name will come later. |
| **Owner** | M. Charitha Lakshan | Shown as the person behind the studio. |
| **Alias** | Lucky | Used online. |
| **Location** | Sri Lanka | |
| **Headline** | "I make things to play, watch and use." | The home page's main line. |
| **Tagline** | "Games, VR apps and tools, made by one person in Sri Lanka." | Under the headline, in the footer and in search results. |
| **What it makes** | Games, VR apps, tools and experiences. Some free, some paid. | |
| **YouTube** | https://www.youtube.com/@mrtheplaylist.1437 | |
| **GitHub** | https://github.com/CharithaLakshan | |
| **Contact email** | Not set yet | Charitha will choose a public studio email. Until then, don't put any email in the app. |
| **Portfolio site** | Not set yet | Charitha's background, projects and research will live on a separate portfolio site. The studio site only links to it. |

**Personality:** abstract, technical, calm, crafted. A small studio that cares about graphics, light and
immersive experiences. Not corporate, not cartoonish.

**Background, if it's useful for credits or an About screen:** Charitha is an Immersive Experience
Engineer (real-time graphics and XR) and a final-year Computer Science undergraduate. Charitha works with Unity,
Unreal Engine 5, Blender, C/C++/C#/Python and CUDA. Ask Charitha before putting any of this in the app.

## 3. The website

### 3.1 What it is for

- **It is:** a storefront for each product, and the place store listings point to.
- **It is not:** a portfolio, a blog or a research site, and it doesn't have accounts or downloads. Buying
  and downloading always happen in the stores.
- It's a static site on GitHub Pages: no backend, database or CMS, **no analytics, no cookies, no
  tracking**.

### 3.2 Address

- **Now:** `https://charithalakshan.github.io/studio-site/`
- **Later:** a custom domain. The address **will change**, so the app shouldn't scatter the URL around
  its code (see section 6).

### 3.3 Pages

| Page | Path (after the base URL) | What's on it |
| --- | --- | --- |
| Home | `/` | Live path-traced hero, featured product, all products, short About. |
| Products | `/products/` | Every published product, grouped by platform. |
| **Product page** | `/products/<slug>/` | The storefront: hero image, tagline, price, status, platforms, store buttons, description, trailer, screenshots, features, spec table, system requirements. |
| **Product privacy policy** | `/products/<slug>/privacy/` | Only if the product has one. This is the URL to give Google Play and Meta. |
| About | `/about/` | The studio and Charitha, in a few sentences. |
| Site privacy | `/privacy/` | Privacy policy for the website itself. Not for the products. |

For Macronaut, the likely paths are (slug not confirmed yet, `macronaut` is the suggestion):

- Product page: `https://charithalakshan.github.io/studio-site/products/macronaut/`
- Privacy policy: `https://charithalakshan.github.io/studio-site/products/macronaut/privacy/`

**The slug is permanent** once the page is published, because store listings and apps will link to it.
**The domain is not permanent.** Section 6 covers how the app should store these links.

### 3.4 Products on the site

| Product | Type | Platforms | Status |
| --- | --- | --- | --- |
| Rotunda | App: a VR video player for 360°, 180° and flat video | Windows PC VR | In development, planned for Steam and the Meta Horizon Store |
| Macronaut | Comes from your answers | | |

### 3.5 How a product page behaves

- **Price:** shown as written, e.g. "$4.99", "Free" or "Price TBA".
- **Status:** concept / in development / early access / released.
- **Store buttons:** the main store comes first. A live store shows a real button: "Wishlist on Steam"
  before release, "Buy on Steam" or "Get it on Google Play" after. A planned store shows a disabled
  "Coming soon" button.
- **Trailer:** a YouTube embed that only loads when clicked.
- **Search and social:** each page has its own title, description and social preview image (cut from the
  hero), plus structured data (`SoftwareApplication` or `VideoGame`) for search engines.
- **Unknown facts are left off the page.** Nothing is invented. Missing price → "Price TBA". No release
  date → no date row.

## 4. Look and feel

The website's design is called **"Converge"**. You don't have to copy it in the app. But if Macronaut has
a splash screen, About screen, credits or store art, these are the studio's visual basics:

| Element | Value |
| --- | --- |
| Paper (background) | `#e7e5e0` warm off-white |
| Card | `#f2f1ed` |
| Ink (text) | `#111111` |
| Secondary ink | `#4a4a48` |
| Accent | `#1d31c9` cobalt blue. The **only** accent colour. |
| Sans font | **Space Grotesk** (SIL Open Font Licence) |
| Mono font | **Space Mono** (SIL Open Font Licence), for labels and buttons, uppercase |
| Wordmark | The studio name as **text**, not a logo image: Space Grotesk Bold in ink, with a cobalt copy slightly offset behind each letter, like a print slightly out of register. |
| Style | Swiss grid, thick black rules, numbered sections, hard offset shadows used sparingly. Calm, technical, not flashy. |
| Imagery | Real images of the product. No stock photos, no gradients, no emoji icons. |

**There is no logo image file, on purpose.** The name is temporary and the wordmark is always rendered as
text. If the app needs a studio logo (splash screen, credits), render the name as text in the same style,
or ask Charitha. Don't make a bitmap logo.

## 5. Voice and copy

The website's text is written in **first person, by Charitha**, in short, plain sentences.

- "I made Macronaut to …", not "We are proud to present …".
- No stock marketing words: revolutionary, seamless, immersive, next-level, cutting-edge, unleash,
  game-changing, ultimate.
- Facts only. No made-up numbers, reviews, awards or claims.
- British spelling is fine on the site (`en_GB`). Store text can follow each store's audience.

If Macronaut has in-app text about the studio (About screen, credits, store descriptions), keep it in the
same voice so it reads like the same person wrote both.

## 6. What Macronaut should do about the website

This is the part to act on in the app. Only change what Charitha agrees to.

### 6.1 Keep studio values in one place

On the website, the studio's name, owner, email and links live in **one config file** and nowhere else, so
renaming the studio is a one-file change. Please do the same in Macronaut: one constants file or one
ScriptableObject (or your engine's equivalent) that holds:

- studio name (`[LKY]` for now);
- owner name (`M. Charitha Lakshan`);
- website base URL (`https://charithalakshan.github.io/studio-site/` for now);
- product page path (`products/<slug>/`) and privacy path (`products/<slug>/privacy/`);
- support or contact email (empty until Charitha sets one; hide it in the UI when empty);
- YouTube and GitHub links, if the app shows them.

Build every link from the base URL plus the path, so the domain change is a one-line edit.

### 6.2 Where the temporary name must NOT go

Some identifiers can **never change** after release. Don't put the temporary studio name in them without
Charitha's explicit approval:

- **Android application ID / package name** (e.g. `com.lky.macronaut`). Google Play never allows a change.
- **Meta / Steam app identity** that can't be renamed later.
- **Save-file or settings paths** that would break if the company name changed. Unity's
  `Application.persistentDataPath` includes the Company Name, so renaming the company in Player Settings
  later moves the save folder.
- **Registry keys** (Unity `PlayerPrefs` on Windows use the Company and Product name).
- **Code-signing certificate subject**, if any.

Ask Charitha which neutral identifier to use (for example one based on Charitha's own name), and note the
decision. Display text (credits, About, splash) is fine to change later.

### 6.3 Links the app might show

| Link | Points to | Notes |
| --- | --- | --- |
| "Website" / "More from the studio" | Base URL | Optional. |
| "About Macronaut" | Product page | Optional. |
| **"Privacy policy"** | `/products/<slug>/privacy/` | **Google Play requires a privacy link inside the app** if the app handles personal or sensitive data. Meta Quest store review also checks for it. Add it even if the app collects nothing. |
| "Support" / "Contact" | Studio email (once set) or the chosen support channel | Hidden while empty. |
| "Licences" / "Credits" | In-app screen, and/or the website | Third-party licences (FFmpeg, fonts, SDKs…) often require a notice inside the shipped product, not only on a website. |

### 6.4 Copyright line

The website footer shows `© <year> M. Charitha Lakshan`. Use the same holder in the app (About screen,
credits, store listing) unless Charitha says the copyright belongs to a company. The year is the year of
first release.

### 6.5 Privacy must match on both sides

The website will host Macronaut's privacy policy, and that policy must describe **what the app really
does**. If the app later adds analytics, crash reporting, ads, accounts, online features or new
permissions, the policy must be updated **before** that version ships. Tell Charitha so the website session
can update the page. The website itself collects nothing, so it adds nothing to the app's policy.

### 6.6 Keep store text and website text consistent

The tagline, summary, feature list, price and system requirements should say the same thing in the app's
store listings and on the website. The website page is built from your handoff answers, so updating the
handoff file is the way to keep them in step.

## 7. How the two sessions work together

1. You read this overview and `Macronaut-WebsiteInfoRequest.md`.
2. You make the app-side changes in section 6 that Charitha approves.
3. You fill in the answers and push a `website-handoff/` folder (answers, images, licences) to a branch of
   the Macronaut repo. The request file has the layout and the template.
4. Charitha tells the website session the repo and branch. I read it, check it, and build the Macronaut
   product page and privacy page as a draft.
5. When Macronaut changes later (new version, price, store live, new platform, privacy change), update the
   handoff file and tell Charitha. The website session updates the page.

## 8. Quick facts to copy

```text
Studio name (temporary):  [LKY]
Owner:                    M. Charitha Lakshan ("Lucky"), Sri Lanka
Website (current):        https://charithalakshan.github.io/studio-site/
Product page (planned):   https://charithalakshan.github.io/studio-site/products/macronaut/
Privacy page (planned):   https://charithalakshan.github.io/studio-site/products/macronaut/privacy/
YouTube:                  https://www.youtube.com/@mrtheplaylist.1437
GitHub:                   https://github.com/CharithaLakshan
Contact email:            not set yet
Accent colour:            #1d31c9 (cobalt) on #e7e5e0 (paper), ink #111111
Fonts:                    Space Grotesk, Space Mono (both SIL OFL)
Copyright:                © <year> M. Charitha Lakshan
```

The domain, studio name and email will change. The product slug will not, once published.
