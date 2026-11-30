# Improvement Plan

> **Purpose:** Lists what to do next on Silangan, from easiest to hardest, with the effort and prerequisites for each, and the files that still need to be prepared.
> **Read when:** Choosing what to work on after the fixes in [bugs.md](bugs.md).
> **Related:** [overview.md](overview.md) · [bugs.md](bugs.md) · [colors.md](colors.md) · [global.md](global.md) · [html-writing-guide.md](html-writing-guide.md) · [css-writing-guide.md](css-writing-guide.md)

**Current state.** Silangan is a static HTML and CSS site with one small script (`js/nav.js`). The emerald and gold redesign is finished on all 15 pages: a dark green page with a soft glow, cream text, gold labels and thin gold lines, a glass header, and round plates that float on the green instead of cards. No old CSS or old class names are left. Five items are open in [bugs.md](bugs.md).

**What the site still depends on.** The design only looks finished once the real files are in place. The pages expect 16 plate photos, 7 font files, a favicon and a map image (see [Files the pages expect](#files-the-pages-expect)). The zip used for this plan had no `assets/` folder, so none of these could be checked.

**How the stages work.** Each stage builds on the one before. The site is finished after any stage, so work can stop at any point. Fix the items in [bugs.md](bugs.md) first, because a few are visible to visitors.

**Constraint.** The project keeps JavaScript to a minimum (see [overview.md](overview.md)). Stage 1 needs only HTML and CSS. Stage 2 needs beginner JavaScript and is optional. Stage 3 changes how the project is built.

| Label | Meaning |
|---|---|
| **Effort** | Small: under an hour. Medium: an evening. Large: several days. |
| **Needs** | What must be learned or added beyond HTML and CSS |
| **Skip if** | A reason not to do it |

---

## The look to keep

The design follows four reference pictures: a website mockup, a poster series, a top-down plate photo on flat green, and a menu with plates joined by thin gold lines. Two of them (the mockup and the menu) have garbled AI text, and the other two are another brand's work. **Only the mood, colors and layout ideas are used.** Their logos, wording and photos are never copied. Filipino heritage comes from the content and small details, not from loud patterns.

| Reference idea | Status in the site |
|---|---|
| Deep green gradient with a soft glow, gold and cream text | Done. `--page-gradient`, `--color-primary` and `--color-text` in [colors.md](colors.md). |
| Dark panels with thin gold borders | Done, and rare on purpose. `.panel` is used only for a notice, a form or a map. |
| Small gold uppercase labels and thin gold lines | Done. `.label` and `--border-line`. |
| Top-down plates floating on the green | Done. `.plate` with the round ring `.plate-image`. The ring is the fallback when a photo is missing. |
| An accent word in a thin script, small gold diamond marks | Partly. The accent word is gold Cardo Italic (the `<em>` in the hero title). Diamond marks exist. A true script font is not used. |
| A gold brush swoosh and scattered spices and leaves | Not used. They need image files (see 1.5). |
| Plates joined by thin gold lines, with small text beside each | Not used. Optional, CSS only (see 1.5). |

Anything added from now on has to match this list: calm, premium, editorial, open layouts, static, and no scroll animation.

---

## Files the pages expect

These are the files the HTML and CSS point to. Keep the exact names, because Vercel and Linux are case-sensitive.

| Files | Folder | Format and size | Shows |
|---|---|---|---|
| 16 plates (listed below) | `assets/images/plates/` | PNG, 800×800, transparent background | One dish, seen from directly above, centered |
| 7 fonts: `Cardo-Regular`, `Cardo-Italic`, `Cardo-Bold`, `Poppins-Regular`, `Poppins-Italic`, `Poppins-SemiBold`, `Poppins-Bold` | `assets/fonts/` | `.woff2` | The heading font (Cardo) and the body font (Poppins) |
| `favicon.svg` | `assets/images/logo/` | SVG | The site icon |
| `island-groups-philippines.png` | `assets/images/map/` | PNG | The three island groups, used on the Map page |

The 16 plates, ranked by how many pages use them. Start with the first ones, because they are seen the most:

| Plate | Pages | Plate | Pages |
|---|---|---|---|
| `chicken-adobo.png` (also the home hero) | 5 | `bicol-express.png` | 3 |
| `sinigang.png` | 5 | `sisig.png` | 2 |
| `pinangat.png` | 4 | `pancit-canton.png` | 2 |
| `lechon.png` | 4 | `chicken-inasal.png` | 1 |
| `halo-halo.png` | 4 | `lechon-kawali.png` | 1 |
| `kinunot.png` | 3 | `ilocos-empanada.png` | 1 |
| `kinalas.png` | 3 | `la-paz-batchoy.png` | 1 |
| `turon.png` | 3 | `chicken-pastil.png` | 1 |

---

## Stage 1: HTML and CSS only

### 1.1 Look at the redesign in a browser
**Effort:** small. **Needs:** a browser.

The review in [bugs.md](bugs.md) was run by script, so the pages were not judged by eye. Before anything else, check:
- Every page at 360px, 768px and 1280px, in portrait and landscape
- A page with a missing plate. The round ring should still show, and the layout should hold
- The small gold text over the brightest part of the glow (bugs.md, item 5)
- The glass header over a busy part of a page, and with "reduce motion" and "reduce transparency" turned on in the system settings
- Tabbing through each page with only the keyboard
- A fresh copy of the project folder opened from `index.html`

**Skip if** never. This is the cheapest way to find what to fix next.

### 1.2 Real plate photos
**Effort:** large. **Needs:** a phone camera or licensed photos, and a background-removal tool.

This is the biggest visual step left. The design depends on 16 cutouts, and a plate that looks fake breaks the whole editorial feel. A set of AI-generated plates usually shows the same problems: a fine repeating mesh on the skin or crust, one saturated glossy color everywhere, a perfect round plate with perfect symmetry, and pieces that blend into each other. Real photos are uneven and a little imperfect, and that is what makes them look real.

**One set, shot the same way.** The 16 plates sit next to each other on the Top Foods, All Foods and Regions pages, so they need to match:
- Directly overhead (90 degrees), one lens or camera
- Soft daylight from a window, no flash, the light from the same side every time
- A plain, matte surface, with the dish centered and filling the frame
- No hands, text, logos or garnish that is not part of the dish
- A background removed cleanly (no light halo around the edge), and the plate's own soft shadow kept if the tool allows
- Exported as a square canvas, 800×800 or more, with the plate centered and about 88% of the width (`--plate-fill`), so it fills the ring

**Where to get photos.**
- **Shoot them yourself.** This gives the most consistent set and avoids license questions. A phone, a window and a plain table are enough.
- **Licensed photos.** Wikimedia Commons, Unsplash and Pexels have food photos. Read each license. Creative Commons licenses such as CC BY and CC BY-SA require a credit, and CC BY-SA also requires the same license on an edited copy, so a cutout counts. Most stock photos are not shot from directly above, so the choice is small.
- Keep a list of every photo's source and license for the credits page (see Content ideas).

**Remove the background** with Photopea or GIMP (free), or an online tool such as remove.bg or Photoroom. Check the edge on a dark green background before saving, because a white halo only shows on dark.

**Then make them smaller.** PNG files with transparency are large. Export each plate as **WebP with transparency** in Squoosh, usually far smaller than PNG. The plate sizes are `--plate-size` (22rem, a plate in a row), `--plate-size-large` (40rem, the home hero) and `--plate-size-small` (11rem, a list row). An 800px file covers a row plate on a sharp screen. The hero plate looks better at about 1280px. Use `srcset` if both sizes are made, and keep `width` and `height` at the real size of the full file. When a file's name changes from `.png` to `.webp`, every `src` in the HTML changes too.

**Skip if** the plates are already real photos, in which case do only the WebP step.

### 1.3 Share previews and search engine basics
**Effort:** small. **Needs:** HTML only, and one image.

Pasting the link into Messenger, Discord or a group chat currently gives a plain link, because no page has Open Graph tags. They go in the `<head>` of each page:

```html
<meta property="og:title" content="Filipino Food &amp; Culture | Silangan">
<meta property="og:description" content="Discover Filipino dishes, region by region.">
<meta property="og:image" content="https://silangan-ph.vercel.app/assets/images/readme/silangan-hero.png">
<meta property="og:url" content="https://silangan-ph.vercel.app/">
<meta property="og:type" content="website">
<meta name="theme-color" content="#06170F">
```

`theme-color` is the page background (`--page-bg`), and it colors the browser bar on phones. Also add:
- `<link rel="canonical" href="...">` on each page
- a `robots.txt` and a `sitemap.xml` in the root, listing the 14 public pages
- an Apple touch icon (a 180×180 PNG of the logo)

The preview image must be a full URL. Make a dedicated 1200×630 picture, for example one plate on the dark green with the site name, instead of reusing the README screenshot, which may still show the old design. New head tags go in the order described in [html-writing-guide.md](html-writing-guide.md#1-page-skeleton).

### 1.4 The real logo
**Effort:** small once the logo exists. **Needs:** a logo file (SVG).

The logo is text for now: "SILANGAN" in the heading font, in `.site-nav-logo` and `.footer-logo`. Swapping it needs an image and a few lines of CSS:

```html
<a href="index.html" class="site-nav-logo">
    <img
        src="assets/images/logo/logo.svg"
        width="171"
        height="26"
        alt="Silangan">
</a>
```

1. Draw the logo as an SVG, in gold, with a transparent background. Do not trace or reuse the logos in the reference pictures.
2. Replace the text in the header and the footer on all 15 pages, and use the file's real `width` and `height`.
3. In `style.css`, `.site-nav-logo` and `.footer-logo` currently set `font-size` and `letter-spacing`. Replace those with an image height (for example `height: 1.75rem`), keep `width: auto`, and keep the link at least 44px tall for touch.
4. Update `favicon.svg` to match.
5. Update the header example in [html-writing-guide.md](html-writing-guide.md) and [silangan-style-guide-compact.md](silangan-style-guide-compact.md) in the same commit.

**Skip if** the logo is not ready. The text logo is a complete design.

### 1.5 Finishing details from the references
**Effort:** small to medium each. **Needs:** CSS, and sometimes one image file.

These are optional. Each one adds a little of the mood and costs a little complexity. Add them one at a time, look at the page, and remove any that makes it busier.

- **Thin gold lines joining the plates** (the menu picture). Pure CSS with a pseudo-element border between plates on wide screens, hidden below 900px so phones stay clean. Only if it can stay simple.
- **A gold brush swoosh** behind a plate (the plate picture). One SVG file, drawn by hand in Inkscape or Figma and used as a `background-image` on one section. Never copy the other brand's artwork.
- **A few scattered spices and leaves.** Transparent PNGs of real ingredients you photograph (bay leaf, peppercorns, lemongrass, a piece of banana leaf), used sparingly with `alt=""`.
- **A thin script accent word** (the poster picture). The gold Cardo Italic accent already does this job. A true script font would add one more `.woff2` file and one more font to preload. Fonts on Google Fonts are free under open licenses, but check the license of whichever one is chosen. Skip if the italic is enough.
- **Diamond corner marks on a `.panel`**, such as the map frame. Pure CSS.

Static only. No scroll effects and no new JavaScript.

### 1.6 Print styles for recipes
**Effort:** small. **Needs:** CSS only.

A `@media print` block in `recipes.css` that hides the header, footer and buttons, and switches to black text on a white page with no gradient. People print recipes, and the dark page would waste ink.

### 1.7 Contrast and glass header checks
**Effort:** small. **Needs:** a contrast checker.

- Apply the fix for small gold text on the glow from [bugs.md](bugs.md), item 5, or confirm in the browser that it is not needed.
- The glass header has fallbacks for browsers without blur and for "reduce transparency". Test both once, and test Windows "forced colors" (High Contrast) too.
- Re-check any new color pair against [colors.md](colors.md) before it is used.

### 1.8 Page transitions
**Effort:** small. **Needs:** CSS only.

```css
@view-transition {
    navigation: auto;
}
```

In supporting browsers, moving between pages fades instead of flashing. Other browsers ignore it. Check current support on caniuse.com, and wrap it in `@media (prefers-reduced-motion: no-preference)` so it respects reduced motion.

### 1.9 Cache headers on Vercel
**Effort:** small. **Needs:** one config file.

A `vercel.json` caches fonts and images for a long time:

```json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ]
}
```

**Skip if** files are edited without renaming them. Visitors keep the old copy for a year, so a changed plate needs a new name (for example `sinigang-v2.webp`).

### 1.10 Test and measure
**Effort:** small. **Needs:** Chrome.

The scores make useful evidence for reviewers and show what to fix next.
- **Lighthouse** (Chrome DevTools, Lighthouse tab): performance, accessibility, best practices, SEO
- **W3C HTML validator** (validator.w3.org) and **CSS validator** (jigsaw.w3.org/css-validator)
- **WAVE** or **axe DevTools** browser extensions for accessibility
- Manual tests at 360px, 768px and 1280px wide

### 1.11 Housekeeping
**Effort:** small.

- `style.css` has a `.form-hint` rule that no page uses. Delete it or use it.
- After any page change, re-run the check that every class in the HTML has a rule, and every rule has a class (`is-open` is added by `nav.js` and is the only expected exception).
- When a convention changes, change the guide in the same commit (see [overview.md](overview.md), section 5).

A light theme was in an earlier version of this plan. It is dropped, because the dark green look is the design.

---

## Stage 2: a little JavaScript

None of these needs a framework. Each is 20 to 60 lines in `js/`, loaded with `defer` like `nav.js`, and each is built so the page still works if the script fails (progressive enhancement). Adding any of them lifts the "one script" constraint in [overview.md](overview.md), so that document, [global.md](global.md) and the guides are updated in the same change.

### 2.1 Close the More menu properly
**Effort:** small. The fix is in [bugs.md](bugs.md), item 4. It is a short first script with a visible result.

### 2.2 Dish search and filter
**Effort:** medium. **Needs:** `querySelectorAll`, `addEventListener`, `data-` attributes.

The hero search box and button are disabled until this exists.
1. Put the dish name and main ingredients in `data-name` and `data-ingredients` on each plate in `foods.html`.
2. On input, hide the plates that do not contain the text (`plate.hidden = true`).
3. Show a "No dishes found" line when nothing matches.
4. Enable the home search box and send it to `foods.html?q=adobo`, then read `q` from the URL on the All Foods page.

### 2.3 A real "Random food" button
**Effort:** small. **Needs:** an array and `Math.random()`.

The Random Food page shows one big plate and a disabled "Show Another Dish" button. Keep a list of the dishes (name, region, plate file, link) in a script, and pick one on click. Do not show the same dish twice in a row.

### 2.4 Recipe helpers
**Effort:** medium. **Needs:** `localStorage`.
- A servings scaler (2, 4, 6) that multiplies ingredient amounts
- Tick-off boxes for ingredients and steps that remember what was ticked
- A "Print recipe" button (`window.print()`) that works with 1.6

### 2.5 Favorites
**Effort:** medium. **Needs:** `localStorage`, arrays.

A heart button on each plate that saves the dish name in `localStorage`, plus a "My favorites" section. This gives the disabled Log In page a reason to exist later.

### 2.6 Back-to-top and "you are here" navigation
**Effort:** small. A back-to-top link on long pages (All Foods, Recipes), and highlighting the current section in a table of contents with `IntersectionObserver`. Keep it motion-free for visitors who ask for reduced motion.

### 2.7 Near Me with the browser's location
**Effort:** medium to large. **Needs:** the Geolocation API.

The Near Me page shows Albay as a sample area and lists no restaurants. Asking for permission and sorting real places by distance needs a list of real, verified restaurants. "Permission denied" is always handled, the static sample stays as the fallback, and the location is never sent anywhere.

### 2.8 A real map
**Effort:** medium to large. **Needs:** an outside library.

Replace the static island-groups image with a Leaflet map using OpenStreetMap tiles, with pins for regions or restaurants. The OpenStreetMap credit must stay on the map. Leaflet loads from a CDN, and the static image stays as the fallback. The map frame is one of the few places a thin-bordered panel fits the design.

---

## Stage 3: bigger steps

These change how the project is built, and reviewers may expect plain files. They are worth doing only to learn them.

### 3.1 Put the dishes in one data file
**Effort:** large. **Needs:** JSON and JavaScript, or a static site generator.

Every dish currently appears by hand in several pages (home, All Foods, Top Foods, Regions, Random Food), and 37 links on 5 pages point to the same "coming soon" page (home 8, All Foods 11, Top Foods 7, Regions 7, Random Food 4). A single `foods.json` with every dish (name, region, category, plate file, ingredients, steps) can build the plates, so changing a dish is one edit.

### 3.2 Real dish detail pages
**Effort:** large. **Needs:** 3.1, or a lot of copy and paste.

Replace `food-details.html` with a page for each dish. The layout is already decided by the design: one large top-down plate, a readable text column, a facts list with thin gold lines, and related dishes as small plates (`--plate-size-small`). Build the first page by hand, check it against the guides, then copy it for the next dishes. Each page needs checked content: no invented facts, and a source for anything stated about a dish's origin. The 37 links are updated to match. Starting with the six most-used plates (adobo, sinigang, pinangat, lechon, halo-halo, kinunot) keeps it manageable.

### 3.3 Shared header and footer with a build step
**Effort:** large. **Needs:** Node and a tool such as Eleventy.

The header and footer are copied into all 15 pages. A build step could include them from one file. It pays off only when the site grows, and the submitted files would be the built output. For a school project handed in as plain files, leaving them copied is fine.

### 3.4 Working accounts and saved favorites
**Effort:** large. **Needs:** a backend service.

Use a service such as Supabase or Firebase Auth. **Never write custom password storage.** Follow the service's sign-up flow, then save favorites per user. `privacy.html` must be updated to match what is actually stored.

### 3.5 Installable and offline
**Effort:** large. **Needs:** a web app manifest and a service worker.

Lets people install Silangan on a phone's home screen and read saved recipes offline. It suits a recipe site. It comes after 3.1 so the files to cache are known.

### 3.6 Filipino and English
**Effort:** large.

A language toggle (`lang="fil"` and `lang="en"`) with the text kept in two JSON files. Worth doing only when the Filipino text is written by, or checked by, a native speaker.

---

## Content ideas

These need no code.

- A source for each dish. The Bicol dishes carry the note that the regional attributions are based on general knowledge and not formally cited. Adding a source for each one lets that note go.
- Real restaurant details for Near Me, only from reliable sources. Until then the page keeps its "sample area" notice, and no restaurants are listed.
- A short story for each dish: where it comes from, what it tastes like, when it is served.
- More dishes per region. Visayas and Mindanao have fewer than Luzon.
- A glossary page (kinilaw, sinigang, sawsawan, merienda).
- A credits and sources page for the photo sources and licenses (see 1.2) and the recipe sites that are linked.
- Alt text that names the dish and the view, as the plates already do ("Kinunot, seen from above").

## Developer habits

- **Stylelint** with the `stylelint-order` plugin can check property order automatically from [css-property-guide.md](css-property-guide.md). It runs on the author's computer and does not change the site.
- **Prettier** keeps indentation and spacing consistent.
- Short, clear **commit messages**, with one commit per fix.
- A **page redesign prompt** keeps AI-assisted pages in the same style. Give it the finished `index.html`, `style.css` and the guides, and use it for any new page (the dish pages, a credits page). After each page, check the output against [html-writing-guide.md](html-writing-guide.md) and [css-writing-guide.md](css-writing-guide.md), and update the docs.
- A **changelog** or GitHub Releases to mark the submitted version (`v1.0`).
- **Vercel branch previews**, so each change is tested on its preview link before merging to `main`.

## Suggested order

1. Fix [bugs.md](bugs.md) items 1 and 5. Choose the wording fix for items 2 and 3.
2. Do 1.1 and look at every page in a browser.
3. Make the real plate photos (1.2), most-used first. This sets the quality of the whole site.
4. Add the real logo (1.4) when it is ready, and the share previews (1.3), which need a logo or plate image.
5. Run Lighthouse and the validators (1.10), and fix what they find.
6. Pick one Stage 2 feature, probably 2.2 (dish search), because the home page already shows the search box.
7. Add dish pages (3.1 and 3.2) if time allows before the deadline.
8. Leave accounts, offline support and translation for a later version.