# Known Issues and Fixes

> **Purpose:** Records the problems found in the latest review of the site, in priority order, with the fix for each.
> **Read when:** Deciding what to fix next, or before submitting the project.
> **Related:** [overview.md](overview.md) · [improvement-plan.md](improvement-plan.md) · [global.md](global.md) · [colors.md](colors.md) · [css-property-guide.md](css-property-guide.md)

**Scope of the review.** The review covered 15 HTML pages, 12 CSS files and 1 JS file from the emerald and gold redesign. The checks were run by script (paths, anchors, headings, labels, ids, ARIA, CSS rules and variables) and by rendering every page at 320, 375, 768, 1024 and 1440px wide to look for sideways scrolling. The pages were not judged by eye, so items marked **Check in browser** still need a visual check. The zip had no `assets/` folder, so image, font and favicon files could not be checked.

**Status.** Nothing here stops the site from working. Five items remain. Items 1 and 5 are quick fixes. Items 2, 3 and 4 wait for the JavaScript stage in [improvement-plan.md](improvement-plan.md) or need a small wording change.

This file is a snapshot. When an item is fixed, remove it from the table and the list below.

| # | Problem | Where | Priority | Effort |
|---|---|---|---|---|
| 1 | Three links on the Map page point to ids that do not exist | `pages/map.html`, `pages/regions.html` | High | Small |
| 2 | 37 "Read about" and search links all open the "coming soon" page | 5 pages | Medium | Small |
| 3 | The home page search is disabled, but it is the first thing visitors see | `index.html` | Medium | Small |
| 4 | The More menu does not close on Escape or outside click | `js/nav.js` | Medium | Small |
| 5 | Small gold text on the brightest part of the page glow is below 4.5:1 | `css/style.css` | Medium | Small |

---

## 1. Three links on the Map page point to ids that do not exist

**Problem.** Each island group on the Map page links to a part of the Regions page:

- `regions.html#luzon-favorites`
- `regions.html#visayas-favorites`
- `regions.html#mindanao-favorites`

`regions.html` has no element with any of these ids. The ids on that page are on the headings (`luzon-title`, `visayas-title`, `mindanao-title`). The links open the Regions page at the top instead of at the right island group.

**Fix.** Add the id to the three chapter sections in `pages/regions.html`:

```html
<section class="chapter" id="luzon-favorites" aria-labelledby="luzon-title">
<section class="chapter" id="visayas-favorites" aria-labelledby="visayas-title">
<section class="chapter" id="mindanao-favorites" aria-labelledby="mindanao-title">
```

These are on lines 166, 280 and 361. The header height is already handled by `scroll-padding-top` on `html`, so the section heading will not hide under the nav.

## 2. 37 "Read about" and search links all open the "coming soon" page

**Problem.** Every dish link goes to `food-details.html`, which says "Dish Pages Coming Soon". It is on 5 pages:

| Page | Links |
|---|---|
| `index.html` | 8 |
| `pages/foods.html` | 11 |
| `pages/top-foods.html` | 7 |
| `pages/regions.html` | 7 |
| `pages/random-food.html` | 4 |

**Impact.** A visitor who taps "Read about Kinunot" lands on a page that has nothing about Kinunot. The link text promises more than the page gives.

**Fix, simple.** Keep the links, but make the text honest, for example "Dish page coming soon", or link to `foods.html` until the dish pages exist.

**Fix, complete.** Build the dish pages. This is the dish pages stage in [improvement-plan.md](improvement-plan.md).

## 3. The home page search is disabled, but it is the first thing visitors see

**Problem.** The hero has a search box and a Search button, both with `disabled`. The line "Try a search:" under it offers two suggestions (Chicken Adobo, Sinigang) that open the "coming soon" page. The hero text no longer promises that search works, which is better than before, but a disabled box in the first screen can still look broken.

**Fix, simple.** Change "Try a search:" to "Popular dishes:", and add a short "Dish search is coming soon." line, or replace the box with two buttons (Top Foods, All Foods).

**Fix, complete.** Make it work. This is Stage 2.2 of [improvement-plan.md](improvement-plan.md). A small script sends the search to the All Foods page and filters the plates there.

The README lists search as a known limitation.

## 4. The More menu does not close on Escape or outside click

**Problem.** "More" in the nav is a `<details>` element. `js/nav.js` handles only the hamburger menu (`.is-open`). On a wide screen the More menu stays open when the page is clicked or Escape is pressed. It closes only when "More" is clicked again.

**Check in browser.** On a wide screen, open More, then click elsewhere on the page.

**Fix.** The project avoids JavaScript, so this is optional. The menu works with mouse and keyboard as it is. To add it, place this inside the `(function () { ... })();` in `js/nav.js`, before the closing line:

```js
    // The "More" dropdown: close it on Escape or when clicking outside
    var dropdown = nav.querySelector('.site-nav-dropdown');

    if (dropdown) {
        document.addEventListener('click', function (event) {
            if (!dropdown.contains(event.target)) {
                dropdown.removeAttribute('open');
            }
        });

        document.addEventListener('keydown', function (event) {
            if (event.key === 'Escape' && dropdown.hasAttribute('open')) {
                dropdown.removeAttribute('open');
                dropdown.querySelector('summary').focus();
            }
        });
    }
```

## 5. Small gold text on the brightest part of the page glow is below 4.5:1

**Problem.** The page background is a soft glow at the top (`--page-glow`, `#1B5240`) falling off to dark green. Gold (`--color-primary`, `#C9A45C`) has this contrast:

| Gold on | Ratio |
|---|---|
| `--page-bg` (`#06170F`) | 7.9:1 |
| `--page-bg-top` (`#0B2A21`) | 6.5:1 |
| `--page-glow` (`#1B5240`) | 3.8:1 |

Inner pages open with the breadcrumb, the gold `.label` and the h1 right where the glow is brightest. Small gold text (`--label-size` is 0.75rem) needs 4.5:1.

**Check in browser.** Open All Foods or Top Foods and look at the breadcrumb and the gold line under the nav. If it reads clearly, the real background there is darker than the full glow color and this can wait.

**Fix.** Mix a little cream into the label gold. In `:root`:

```css
--label-text: color-mix(in srgb, var(--color-text) 30%, var(--color-primary));
```

That gives about 4.7:1 on the full glow and still looks gold. The breadcrumb current page (`.breadcrumb-list [aria-current="page"]`) uses `--color-primary` and can use `--label-text` too.

---

## Checked and fine

- Every local `href` and `src` in the HTML points to a path in the right form for its folder, and every `#anchor` on the same page has a matching `id`. The only broken anchors are the three in item 1. Files in `assets/` were not in the zip, so whether they exist could not be checked.
- No duplicate ids. Every `aria-controls` and `aria-labelledby` points to a real id.
- Every class in the HTML has a CSS rule. The only unused classes in the CSS are `is-open`, which `nav.js` adds, and `form-hint`, which is a shared component not used yet.
- No undefined CSS variables (`--recipe-plate-size` is defined inside `recipes.css`), no hex or rgb colors outside `:root`, no `!important`, no id selectors, and balanced braces in all 12 CSS files. The stray `.button-outline:hover` line is gone from `style.css`.
- All 15 pages have one `<h1>`, headings in order, a unique `<title>` in the `Page | Silangan` format, a unique meta description, `lang`, a viewport tag, the skip link, `<main id="main" tabindex="-1">` and `nav.js`.
- `aria-current="page"` is on the right nav link on every page. The Login, Sign Up, Forgot Password, Terms, Privacy and Food Details pages are not in the nav, so they have none.
- The header and footer are identical on all pages apart from the path prefix and `aria-current`. `404.html` and `food-details.html` add a hidden "More from Silangan" heading in the footer.
- Every `<img>` has `alt`, `width` and `height`. Every input has a label or `aria-label`, and the two checkboxes are wrapped in their label.
- No page scrolls sideways at 320, 375, 768, 1024 or 1440px.
- `nav.js` works as written: the button, Escape, outside click, link click and resizing to desktop all close the hamburger menu.

## Informational, not issues

- **`404.html` uses root paths** (`/css/style.css`). This is correct on Vercel. It looks unstyled when the file is opened straight from a folder, so test it through the live site or a local server.
- **The forms use `method="get"`.** They are switched off, so nothing is sent. When login and sign-up are built, change them to `method="post"`, or a password would end up in the address bar.
- **External links** (Kawaling Pinoy, Visit Bicol and so on) open in the same tab and have no `rel`. This is fine for the project.
- **Open Graph tags** (the preview card when the link is shared) and `<meta name="theme-color" content="#06170F">` are not set. This is an improvement, not a fix. See [improvement-plan.md](improvement-plan.md).
- **Files to prepare:** these images are referenced and should exist in `assets/images/plates/`: `chicken-adobo`, `sinigang`, `lechon`, `lechon-kawali`, `halo-halo`, `sisig`, `chicken-inasal`, `chicken-pastil`, `pancit-canton`, `turon`, `bicol-express`, `kinunot`, `pinangat`, `kinalas`, `ilocos-empanada` and `la-paz-batchoy` (all `.png`). The Map page also needs `assets/images/map/island-groups-philippines.png`.

## Check in browser before submitting

1. Home hero: the search box and the "Try a search:" line (item 3), then the breadcrumb and gold text at the top of All Foods and Top Foods (item 5).
2. On the Map page, click each island group. The Regions page should open at that group (item 1).
3. Open the More menu on a wide screen, then click outside it and press Escape (item 4).
4. Scroll with a mouse in Chrome or Edge. The scrollbar should be green with no arrows. On a phone it should keep the thin system scrollbar.
5. Recipes and Random Food: the facts rows should show thin lines above and below.
6. Tab through a page. The gold focus ring should be visible on every link and button, including inside the footer.
7. Turn on "reduce motion" in the system settings. Smooth scrolling and the button press should stop.
8. Reload a long page such as All Foods with the Network tab open. Content should not jump as images load, and the `.woff2` fonts should load with no 404s.
9. Download the project to a new location and open `index.html`. The `css`, `pages`, `js` and `assets` folders must still be in place, and the styles, images and fonts must load.