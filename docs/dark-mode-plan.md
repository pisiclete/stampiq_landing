# Dark mode plan for stampiq.io

Status: built 2026-12-17; checks V1–V6 pass. ADM in the page matrix needs Safari 27.3, which this machine does not have (Safari 27.2). Every item has an ID and a check. An item is done when its check passes.

## Background

Safari 27.3 (iOS, iPadOS, macOS) ships Adaptive Dark Mode. When the user has the system set to dark and accepts Safari's offer, Safari darkens light pages itself. It inverts how light or dark each colour is while keeping its hue. It also transforms light CSS gradients, recolours SVGs, inverts simple black-and-white bitmaps (logos) and may switch masks off. Photos and `<canvas>` are left unchanged. A page cannot detect that the transform is active.

Safari leaves a page alone when the page declares either of these:

- `color-scheme: light only` (meta tag or CSS on `:root`): the page stays light. Supported from 27.3 beta 2.
- `color-scheme: light dark`: the page provides its own dark styles.

Source: https://webkit.org/blog/18541/introducing-adaptive-dark-mode/

stampiq.io declares no `color-scheme` today, so Safari applies the transform to every page.

## Scope

The whole site ships in one release. All five files with their own `<head>` declare `light dark`, so Safari no longer transforms the site and every element in this plan follows our own dark values.

| ID | File | Change |
|---|---|---|
| S1 | `src/layouts/Layout.astro` | `<meta name="color-scheme" content="light dark">` in `<head>`; `color-scheme: light dark` on the global `html, body` rule (line 158). |
| S2 | `src/components/PromoPage.astro` | Same meta tag and CSS in its own `<head>` (line 62). |
| S3 | `src/components/blog/Redirect.astro` | Same meta tag in its own `<head>` (line 9). |
| S4 | `public/redirect.html` | Same meta tag, plus `color-scheme: light dark` on `body`. |
| S5 | `public/subscribe/index.html` | Same meta tag, plus `color-scheme: light dark` on `body`. |

### 2.1 Colour tokens

| ID | File | Change |
|---|---|---|
| T1 | `src/styles/tokens.css` | Add a dark value for every `--siq-*` colour in a `@media (prefers-color-scheme: dark) { :root { … } }` block. |
| T2 | `src/styles/tokens.css` | Add tokens that the migration needs but don't exist yet. The list comes from the hardcoded values in the appendix: `#F2F2F2`, `#F4F4F4`, `#EFEFEF`, `#CBCBCB`, `#5C5C5C`, `#555555` (`SIQ.fgSubtle`), `#333333`, header glass `rgba(255,255,255,0.92)`, on-green text `#FFFFFF`, the white overlays on green (`rgba(255,255,255,0.06…0.95)`), draft badge `#FFF4D6` / `#7A5600` / `#F0D48A`, chip active `#F0FCE4`. |
| T3 | `src/styles/tokens.css` | Dark values for the shadow tokens (lines 85–95) and the gradient tokens (lines 98–101). |
| T4 | `src/lib/tokens.js` | Every `SIQ` colour value becomes `'var(--siq-…)'`. No component concatenates these values with other strings, so the change is safe. `SIQ.greenTint`, `SIQ.greenTintLight` and `SIQ.fgSubtle` need matching CSS variables (T2). |
| T5 | `src/layouts/Layout.astro:158` | `html, body { background: #fff; color: #222; }` uses variables. |

### 2.2 Migrate hardcoded colours

Every line listed in the appendix is changed to use a `--siq-*` variable or `SIQ` value, or is marked as a fixed colour (section 2.4).

| ID | File | Lines |
|---|---|---|
| M1 | `src/styles/blog.css` | 101 lines (145 values), no variables today |
| M2 | `src/styles/legal.css` | 32 lines |
| M3 | `src/components/features.jsx` | 22 lines |
| M4 | `src/components/chrome.jsx` | 18 lines. Includes the header bar `rgba(255,255,255,0.92)` with `backdropFilter` (line 110). |
| M5 | `src/components/pricing.jsx` | 16 lines |
| M6 | `src/components/PromoPage.astro` | 16 lines |
| M7 | `src/components/social-proof.jsx` | 15 lines |
| M8 | `src/components/components.jsx` | 14 lines |
| M9 | `src/components/cta.jsx` | 10 lines |
| M10 | `src/components/events.jsx` | 9 lines. The section is hidden since 2026-11-22 via `.siq-ibb` but still in the build. |
| M11 | `src/components/hero.jsx`, `partner.jsx`, `webapp.jsx` | 5 lines each |
| M12 | `src/components/App.jsx`, `UnavailablePage.jsx`, `WaitlistPage.jsx`, `legal/LegalPage.jsx` | 1 line each |
| M13 | `src/styles/waitlist.css` | 5 lines. Includes the select chevron, a data-URI SVG with `stroke='%23888888'` (line 73), which CSS variables can't reach. It needs a second dark URI. |
| M14 | `public/redirect.html`, `public/subscribe/index.html` | 3 lines each |
| M15 | `src/i18n/translations.json` | 33 strings with `style="color:#4FA902;font-weight:600"` in `faq.a.devices`, `faq.a.privacy` and `faq.a.support` (11 languages each). Replace the inline style with a class defined in `tokens.css`. |

### 2.3 Gradient headlines

Text filled from a gradient (`background-clip: text`) running `#222222` → `#66E204`. The `#222222` end disappears on a dark background.

| ID | Location |
|---|---|
| G1 | `src/styles/tokens.css` lines 132, 143, 201 (via `--siq-grad-headline`, `--siq-grad-stats`) |
| G2 | `src/components/hero.jsx` lines 24–25, 42–43 |
| G3 | `src/components/components.jsx` lines 100–101, 110–111 (section headings, used on every page) |
| G4 | `src/components/features.jsx` lines 225–226 |
| G5 | `src/styles/legal.css` lines 14–17 |
| G6 | `src/styles/blog.css` lines 27–28, 377 |
| G7 | `src/components/PromoPage.astro` line 305 |

All seven use `var(--siq-grad-headline)` or `var(--siq-grad-stats)`, and those variables get a dark version (T3).

### 2.4 Elements that keep fixed colours

These must look identical in light and dark.

| ID | Element | Location | Rule |
|---|---|---|---|
| F1 | Sigi poses (6 SVGs) | `public/assets/sigi/*.svg`, shown via `<img>` in `components.jsx` `SigiPose`, `cta.jsx`, blog `Post.astro:93,97`, `Visual.astro:59` | SVG files stay unchanged. The drop shadows (`components.jsx:179`, `cta.jsx:125`, `blog.css:174,296,297`) need a dark-mode value or removal. |
| F2 | Sigi silhouette (mask) | `components.jsx:184–197` `SigiSilhouette`, used in `chrome.jsx` | The fill `rgba(255,255,255,0.10)` gets a value that is visible on dark. |
| F3 | App Store badges | `public/assets/badges/app-store.svg`, `badges/store/app-store-*.svg` (11) | Colours are not altered (Apple badge rules). The black badge on a dark page needs the white badge variant or an outline. |
| F4 | Google Play badges | `public/assets/badges/play-store.svg`, `badges/store/google-play-*.png` (11) | Same as F3, following Google's badge rules. |
| F5 | Desktop QR code | `PromoPage.astro:119–121, 241–249, 475–497` | `.qr-card` stays white with black modules in both themes. |
| F6 | Swiss flag | `components.jsx:67` `SwissFlag` | `#FF0000` and `white` stay fixed. |
| F7 | Stamp silhouettes | `public/assets/decor/stamp-silhouette-white.svg`, `-lightgreen.svg`, in `hero.jsx:51–66`, `cta.jsx:115`, `PromoPage.astro:127–130`, `Post.astro:74` | The light-green ones in `cta.jsx` sit on green, which stays (D2). The white ones in the hero, the promo page and the blog post hero sit on the page background and glare on dark: they carry the class `siq-decor-stamp`, which dims them with `filter: brightness(0.12)` in dark mode only. |
| F8 | Web badges | `public/assets/badges/web-badge-de.svg`, `web-badge-en.svg` | Check on a dark background. |

### 2.5 Images

| ID | Images | Action |
|---|---|---|
| I1 | App screenshots `public/assets/screens/{en,de,fr,it,nl,pl}/*.webp` (36), `screens/web/*.webp` (7) | Stay as they are (light). The frames around them are handled in R4. |
| I2 | Blog stamp images on assets.stampiq.io: 44 of 316 have transparent perforation edges | Check in the dark theme on `.card__media`, `.poster`, `.photo` and the page bands. |
| I3 | Blog phone screenshots (960×2080 JPGs) on assets.stampiq.io | Stay as they are (light). |

Blog images under `public/assets/blog/` are fixtures and are gitignored. The live blog loads its images from assets.stampiq.io.

### 2.6 Remaining items

| ID | Item | Change |
|---|---|---|
| R1 | `theme-color` | Add `<meta name="theme-color" media="(prefers-color-scheme: light)">` and a dark counterpart in `Layout.astro` and `PromoPage.astro`. |
| R2 | Turnstile | `WaitlistForm.jsx:188–194` doesn't set `data-theme`, so it defaults to `auto`. Check its appearance in dark. |
| R3 | Footer `#2D2F2A` (`--siq-footer-bg`) | Its dark value has to stay distinguishable from the dark page background. |
| R4 | Phone mockup frames (`components.jsx` `PhoneMockup`, `blog.css:152` `.phone`) | Black frames on a dark page need an outline or a lighter frame colour. |
| R5 | Light/dark button in the header | See D3. Checked in Chromium and WebKit: follows the device without a stored choice, the click switches and carries over to blog and promo pages, theme-color follows, no header overflow in 11 languages from 320 to 900 px. |

## Verification

### Automated checks

- [x] V1: no hardcoded colour remains outside `tokens.css` and the fixed colours in section 2.4. This command prints only lines on the fixed-colour list:
  `grep -rnE "#[0-9A-Fa-f]{3,8}\b|rgba?\(|'white'|\"white\"|\bwhite\b|\bblack\b" src/components src/layouts src/styles/blog.css src/styles/legal.css src/styles/waitlist.css public/redirect.html public/subscribe/index.html`
- [x] V2: `grep -c '4FA902' src/i18n/translations.json` prints `0`.
- [x] V3: every value in `src/lib/tokens.js` starts with `var(--siq-` or is a non-colour value.
- [x] V4: every `--siq-*` colour variable in `tokens.css` has a dark value: compare the variable names in `:root` with the dark block.
- [x] V5: after `npm run build`, every HTML file in `dist/` contains `name="color-scheme" content="light dark"`.
- [x] V6: `npm run build` succeeds.

### Page matrix

Each page is opened in three states:
- light: system appearance light
- dark: system appearance dark
- ADM: Safari 27.3 with Adaptive Dark Mode on and system appearance dark. The page must look identical to the dark state.

Browsers: Safari 27.3 on iOS and macOS, Chrome on desktop.

| Page | Contains |
|---|---|
| `/`, `/de/` | header, hero, features, pricing, social proof, partner, web app, final CTA, footer, Sigi, silhouette, badges, gradient headlines |
| `/p/<CODE>` on desktop | promo page, QR card, store badges, stamp silhouettes |
| `/p/<CODE>` on a phone | promo page with platform badge |
| `/waitlist` | form, select chevron, Turnstile |
| `/unavailable` | unavailable page |
| `/privacy.html`, `/terms.html`, `/delete-account.html` | legal pages, gradient headline |
| `/ops/`, `/ops/privacy`, `/ops/terms` | ops pages |
| `/blog/` with category and country filters | cards, chips, country menu, mobile filters |
| One blog post per block type: steps, checklist, tiles, specs, formats, stats, quote, note, compare, photo, animation, video embed, map | every `blog.css` component |
| Blog post with `visual.type` `phone`, `poster`, `sigi`, `map` | hero visuals, Sigi in the blog |
| A stamp post with transparent PNGs (for example `torun-stamp-1933-blue.png`) | perforation edges (I2) |
| `/404`, `/r/<CODE>` | 404 page |
| `/redirect.html`, `/subscribe/` | standalone HTML pages |

## Results

- V1: the grep leaves only the Swiss flag (F6), the `theme-color` values (R1) and the variable definitions in `public/redirect.html` and `public/subscribe/index.html`.
- V4: colour tokens without a dark value are the fixed ones: greens (D2), `--siq-white`, `--siq-black`, `--siq-on-white`, the white and black overlays, `--siq-danger` and `--siq-danger-hover` (red button with white text), `--siq-flag-red`, the green shadows, and gradients that resolve through dark-overridden stops.
- Light mode is unchanged: all 294 pages were screenshotted at 1280 and 390 px before and after (Chromium, full page) and compared pixel by pixel. What remains:
  - the QR code on the 12 `/p/` pages, which encodes the test server's port;
  - rounding of at most 2/255 in a few gradient pixels on `/`, `/de/`, `/404.html` and two blog posts;
  - one remote card photo on `/blog/day-trips/` resampled with a difference of at most 12/255, with identical markup.
- FAQ links from `translations.json` compute to `rgb(79, 169, 2)` and weight 600, before and after.
- Dark mode was reviewed in WebKit at 1280 and 390 px on the page matrix. Video, quote and Sigi-visual blog blocks exist only in fixtures, so there is no live page to view them on.
- Open: the ADM state of the page matrix on a device with Safari 27.3.

## Decisions

- D1: no dark screenshots; the light screenshots stay as they are.
- D2: brand green stays the same in dark mode: `--siq-green`, `--siq-green-dark`, `--siq-green-darker`, `--siq-grad-green` keep their light values, including the final CTA and green bands.
- D3 (revised 2026-12-18): a light/dark button in the header (`chrome.jsx` `ThemeToggle`). Without a stored choice the site follows the device setting; a click stores `theme` in localStorage. `ThemeScript.astro` in the page head sets `data-theme` on `<html>`, and the dark tokens apply under `:root[data-theme="dark"]`. The header breakpoints moved up by the button's width: Swiss Made 652, wordmark 520, language flag 428, Sign In 402. Above 900 the header ran off the right edge before this change (up to 1268 px in French, at every width in Romanian); now Swiss Made drops from 1137 to 1272, the nav links drop at 1136 and below, and Romanian uses tighter link spacing. Checked in Chromium and WebKit, 17 pages including legal, blog and waitlist, 320 to 1920 px: no overflow.
- D4: the whole site ships in one release.

## Appendix: line inventory

Lines with hardcoded colours as of commit `5a78d07`. Each line has to be migrated (2.2) or appear in section 2.4.

- `src/components/App.jsx`: 18
- `src/components/UnavailablePage.jsx`: 17
- `src/components/WaitlistPage.jsx`: 33
- `src/components/chrome.jsx`: 50, 66, 67, 76, 110, 129, 135, 138, 177, 187, 192, 198, 199, 205, 209, 217, 220, 221
- `src/components/components.jsx`: 67, 73, 75, 80, 81, 84, 98, 124, 125, 157, 159, 162, 179, 184
- `src/components/cta.jsx`: 11, 13, 43, 107, 108, 109, 110, 125, 129, 130
- `src/components/events.jsx`: 45, 54, 76, 94, 96, 100, 129, 131, 141
- `src/components/features.jsx`: 19, 25, 40, 47, 58, 67, 74, 75, 78, 85, 86, 94, 101, 103, 105, 113, 122, 124, 204, 225, 242, 265
- `src/components/hero.jsx`: 42, 51, 56, 61, 66
- `src/components/partner.jsx`: 12, 27, 30, 41, 44
- `src/components/pricing.jsx`: 12, 107, 110, 116, 117, 125, 141, 153, 173, 174, 176, 184, 193, 194, 206, 212
- `src/components/social-proof.jsx`: 28, 30, 34, 37, 41, 42, 49, 59, 70, 72, 91, 92, 167, 186, 196
- `src/components/webapp.jsx`: 26, 44, 56, 67, 70
- `src/components/legal/LegalPage.jsx`: 12
- `src/components/PromoPage.astro`: 127, 128, 129, 130, 311, 337, 355, 388, 396, 438, 439, 440, 539, 544, 545, 552
- `src/layouts/Layout.astro`: 158
- `src/styles/blog.css`: 15, 16, 20, 27, 35, 38, 44, 45, 51, 54, 55, 56, 63, 64, 68, 69, 73, 74, 78, 90, 91, 92, 93, 95, 98, 101, 103, 104, 106, 115, 116, 127, 130, 131, 135, 140, 142, 143, 144, 145, 148, 152, 154, 157, 160, 161, 162, 168, 170, 174, 203, 204, 205, 206, 207, 208, 214, 215, 216, 248, 249, 259, 261, 262, 263, 267, 270, 271, 273, 285, 286, 287, 288, 289, 296, 297, 306, 308, 309, 317, 318, 319, 321, 322, 325, 330, 343, 344, 345, 346, 357, 359, 362, 363, 375, 376, 377, 378, 379, 383, 384
- `src/styles/legal.css`: 14, 22, 28, 36, 44, 50, 57, 68, 72, 84, 87, 91, 92, 98, 104, 110, 118, 124, 125, 136, 145, 153, 160, 161, 172, 176, 188, 189, 190, 194, 195, 196
- `src/styles/waitlist.css`: 53, 67, 73, 92, 96, 114
- `src/styles/tokens.css`: 85–95 (shadows), 98–101 (gradients), 277, and the `white` keyword in `.siq-pill`, `.siq-pill--neutral`, `.siq-cta`, `.siq-input`
- `src/i18n/translations.json`: 2660–2670, 2780–2790, 2870–2880
- `public/redirect.html`: 22, 23, 30
- `public/subscribe/index.html`: 24, 25, 32
