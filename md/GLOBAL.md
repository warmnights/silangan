# Global CSS Reference

> **Purpose:** Lists what `css/style.css` already provides on every page: variables, global rules, utilities and shared components. It is the source of truth for what page stylesheets do **not** need to repeat.
> **Read when:** Before writing CSS in a page stylesheet, or when cleaning one up.
> **Related:** [overview.md](overview.md) · [colors.md](colors.md) · [css-writing-guide.md](css-writing-guide.md) · [css-property-guide.md](css-property-guide.md) · [html-writing-guide.md](html-writing-guide.md)

`style.css` is the final authority. This document summarizes it.

---

## 1. How to use this reference

- A declaration in a page stylesheet is a **duplicate** when it sets the same property to the same value that is already set here, directly or by inheritance. Duplicates are removed.
- A page stylesheet may **override** a global value with a different one. That is not a duplicate.
- A hard-coded value that matches a variable in `:root` (a hex or rgb color, a border line, a plate size) should use the variable.
- There is no `!important` anywhere in the project, and no hex or rgb colors outside `:root`.

---

## 2. Page structure

The full markup rules are in [html-writing-guide.md](html-writing-guide.md). The parts that affect CSS:

- Every page wraps all its content in one `<div class="container">`. The container sets the global max width (`--container-width`). Sections do not set their own `max-width` or `margin: 0 auto` for the page width. A narrower reading width inside a section (`max-width: 40rem; margin: 0 auto` on centered text) is fine.
- The header is `<header class="site-header">` holding `<nav class="site-nav full-bleed">`. It is the same on every page, and only `aria-current="page"` and the path prefix change. A page inside the More menu marks its own link in the dropdown. The footer is `<footer class="footer full-bleed">`.
- `<main id="main" tabindex="-1">` is the target of the skip link. `main:focus` has no outline on purpose.
- The home page starts with the hero (`.hero`). Every other page starts with a compact page header (`.page-header-section`). Neither has cards or a background image.
- A section whose line or background spans the full screen gets `full-bleed` in the HTML. Its page CSS does not repeat `width: 100vw`, `margin-inline-start: calc(50% - 50vw)` or the side padding. It sets only `--gutter-x` (when it needs a different one) and `padding-block`.
- `<ul class="list-reset">` removes bullets and left padding. It does not reset margin, so lists that need it set `margin: 0`.
- `class="visually-hidden"` hides text from the screen but keeps it for screen readers.

### Paths and the 404 page

Pages in `pages/` use `../` to reach the root. `index.html` uses no prefix. `404.html` uses root paths (`/css/style.css`) because it can be served from any URL, which works only when the site is served from a domain root, as on Vercel. Opened straight from a folder, `404.html` shows unstyled.

---

## 3. Images

- Dishes are top-down photos with a transparent background, kept in `assets/images/plates/`. They sit in a `<figure class="plate-image">` and float directly on the green. The thin ring behind each one holds the layout in place if the image is missing.
- Every `<img>` has `width` and `height` attributes with the file's real pixel size. They reserve space so the page does not jump. CSS still controls the displayed size, and the global `height: auto` keeps the shape.
- A rule that sets a fixed `height` on an image also sets `width: 100%` or `width: auto`, or the image distorts.
- The only other images are the favicon (`assets/images/logo/favicon.svg`) and the island groups map (`assets/images/map/`). The logo in the header and footer is text.
- Attribute layout and lazy loading are in [html-writing-guide.md](html-writing-guide.md).

---

## 4. What is already set globally

| Selector | Set by `style.css` |
| --- | --- |
| `*`, `*::before`, `*::after` | `box-sizing: border-box` |
| `html` | smooth scrolling (off under `prefers-reduced-motion`), `scroll-padding-top: var(--site-nav-height)`, `-webkit-text-size-adjust: 100%` |
| `body` | text color, `--page-bg` as the background color with `--page-gradient` on top (no repeat), `font-family: var(--font-body)`, `font-size: var(--text-base)`, `line-height: 1.75`, `margin: 0`, `overflow-x: clip`, `min-height: 100vh`, font smoothing |
| `h1`, `h2`, `h3`, `h4` | `margin: 0 0 0.75rem`, heading color, heading font, weight 400, `line-height: 1.2`, `text-wrap: balance` |
| `h2` | `font-size: var(--text-h2)` |
| `h3` | `font-size: var(--text-h3)` |
| `p` | `margin: 0 0 1rem` |
| `a` | `color: inherit`, no underline |
| `img`, `svg` | `display: block`, `max-width: 100%`, `height: auto` |
| `input`, `button` | `font-family: inherit` |
| `:focus-visible` | 2px solid `var(--focus-ring)` outline with a 3px offset |
| `main:focus` | no outline |
| Scrollbar | A dark bar on a darker track with no arrow buttons, for a mouse. A phone keeps its own thin bar, which only gets the thumb color. Firefox gets `scrollbar-color` and `scrollbar-width`. |

Utility and shared classes: `.container`, `.full-bleed`, `.list-reset`, `.visually-hidden`, `.skip-link`, `.label`, `.text-link`.

---

## 5. Shared components

Page stylesheets do not restyle these. A new page uses them before inventing a class.

### Buttons

`.button` is the filled button. `.button-outline` is added next to it for the outlined version: `class="button button-outline"`. Colors and hover come from the `--button-*` variables, and hover is the same on every button.

- `.button:disabled` is a button for a feature that is not built yet. It looks faded, shows the "not allowed" cursor and does not react to hover or press. It works for `.button` and `.button-outline`.
- `.button-block` stretches a button across its column.
- `.button-row` puts two or more buttons side by side, centered. It wraps on narrow screens and stacks on phones.
- Dark green text (`--color-ink`) is used on the gold button. Cream text on the gold would not be readable.

### Labels and links

| Class | Purpose |
| --- | --- |
| `.label` | The small gold line above a name or a heading. It is typed in capitals in the HTML, so CSS adds only letter spacing. |
| `.text-link` | A gold underlined link, for example "View Chicken Adobo →" |
| `.link-list` | A short stacked list of text links (browse links, related pages): `<ul class="link-list list-reset">` |
| `.link-row` | A short centered row of text links with a small label in front, such as "OR TRY" |

### Plates

Dishes are round plates that float on the page. There are two layouts.

| Class | Purpose |
| --- | --- |
| `.plate-image` | The `<figure>` that holds a plate: a thin ring, `--plate-size` wide, with the dish filling `--plate-fill` of it |
| `.plates-grid` | Three plates across, with the middle one lowered so the row feels like a menu. One column at 900px. |
| `.plate` | One dish: its image, a `.label`, an `h3`, a short `.plate-description` and a `.text-link` |
| `.plate-description`, `.plate-source` | The short description, and the small "Source:" line for a dish that has a cited source |
| `.plates-rows` | The list version: each dish in a row, with its plate on the left (`--plate-size-small`), its text on the right, and thin lines between the rows. Use it for a group of one, two or three dishes. On phones the plate goes above its text. |
| `.hero-plate` | The large plate beside the hero text (`--plate-size-large`) |

### Section header

`.section-header` is a centered block at the top of a section: a `.label`, an `h2` and one short line. It is at most 40rem wide.

### Page header and breadcrumb

Inner pages do not get a big hero. They open with a compact page header.

| Class | Purpose |
| --- | --- |
| `.page-header-section` | The first section of an inner page. A small gold diamond sits on its bottom edge, in the middle of the fading gold line that starts the next section. Always used with `full-bleed`. |
| `.page-header-only` | Added when nothing sits under the header (a coming soon page), so the diamond is switched off |
| `.page-header-content` | The centered block (at most 48rem wide) that holds the breadcrumb, `.label`, `<h1>` and intro. One word of the `h1` may be wrapped in `<em>` to color it gold. |
| `.page-header-intro` | The one short intro line |
| `.breadcrumb`, `.breadcrumb-list` | The breadcrumb: `<nav class="breadcrumb">` with an `<ol class="breadcrumb-list list-reset">`. The last item is `<li aria-current="page">`. The links are at least 44px tall to tap. |

### Layout and list blocks

| Class | Purpose |
| --- | --- |
| `.chapter` | A heading column (a numeral, a label and an `h3`) beside a wider content column, with a fading gold line above. Stack several to build a long page. |
| `.chapter-intro` | The heading column of a `.chapter`: the numeral, a `.label` and an `h3` |
| `.numeral` | A large gold serif number. It is decoration, so it gets `aria-hidden="true"`. |
| `.numbered-list` | An ordered list with thin lines between items and a small gold number in front of each (drawn by CSS): `<ol class="numbered-list list-reset">` |
| `.steps-list` | An ordered list of steps with a large gold numeral in front of each, for any real sequence such as recipe steps: `<ol class="steps-list list-reset">` |
| `.divided-list` | A plain list with a thin line between items, for ingredients or rows that hold a link: `<ul class="divided-list list-reset">` |
| `.facts-list` | A row of facts between two thin lines. Each is a small gold label with its value below it: a `<dl>` of `<div><dt>...</dt><dd>...</dd></div>` |
| `.split-content` | One big plate beside a block of text. The figure comes first, so the plate stays on top when it stacks. Wrap one word of the `h2` in `<em>` to color it gold. |
| `.closing-content` | A centered closing block for the end of a page: a label, an `h2`, one line and a button. `.split-description` and `.closing-description` are the muted lines in a split block and a closing block. |
| `.diamond-mark` | The small gold diamond, used as a quiet divider. It is decoration (`aria-hidden="true"`). |
| `.note` | A small muted line for fine print, such as a sample-data or "not formally cited" message |
| `.panel` | The one contained area: a thin gold frame, for a notice, a form or a map. Keep these rare. `.panel-columns` puts two blocks side by side inside it, and `.panel-aside` adds a thin line to the second one. |

### Form pieces

Forms are calm and open: a small gold label, then a field with a thin gold line under it. Every field has a real `<label>`, and the placeholder is never the only label.

| Class | Purpose |
| --- | --- |
| `.form-field` | A label and its input. The label is typed in capitals in the HTML. `.form-field input:disabled` is the faded state for a feature that is not built yet. |
| `.form-hint` | A small muted line under a field, such as a password rule |
| `.form-row` | Two small things on one line, like "Remember me" and "Forgot password?". It wraps on narrow screens. |
| `.form-check` | A checkbox with its text. The label is the tap area. |
| `.form-footer` | The area under a form: a fading gold line, then a short line of text and a button, centered |

The search box on the home page uses the same field variables (`--field-*`).

---

## 6. Parts of the page styled in `style.css`

Page stylesheets do not restyle these.

- **Skip link:** `.skip-link`. It is hidden until it receives keyboard focus.
- **Site header and navigation:** `.site-header`, `.site-nav`, `.site-nav-logo`, `.site-nav-links`, `.site-nav-dropdown`, `.site-nav-dropdown-menu`, `.site-nav-chevron`, `.site-nav-actions`, `.site-nav-divider`, `.site-nav-cta`, `.site-nav-toggle` (it holds two icons, `.icon-menu` and `.icon-close`, and the close icon shows while the menu is open). The header is sticky at `z-index: 10`, and the More menu is `z-index: 11`. The bar is a glass tint (`--header-bg`) with a blur (`--header-blur`) and is `--site-nav-height` tall. The logo is text, set in the heading font with `--logo-spacing`. Below 1080px the links and buttons collapse into a hamburger menu, where `nav.js` toggles `.is-open`. Without `backdrop-filter`, or when the visitor asks for less transparency, the bar is solid.
- **Hero (home page only):** `.hero`, `.hero-content`, `.hero-title`, `.hero-intro`, `.hero-search`, `.search-suggestions`, `.search-suggestions-label`. The hero fills the first screen (the screen height minus the nav bar, never taller than `--hero-max-height`) and centers its content in two columns. At 900px the plate goes on top and the text below it.
- **Home page sections:** `.fresh-finds-section`, `.popular-foods-section`, `.regional-discoveries-section`, `.trivia-section`, `.near-me-section`, `.random-food-section` and their parts (`.popular-foods-footer`, `.regions-list`, `.region`, `.region-name`, `.region-description`, `.trivia-content`, `.trivia-description`, `.trivia-highlight`, `.near-me-content`, `.near-me-info`, `.near-me-description`, `.random-food-content`). Every home section except Near Me has the same top and bottom space, `--section-space`. Near Me is a slimmer strip: `2.5rem` of space under its fading gold line.
- **Section lines:** every home section, the footer and every section after a page header starts with the fading gold line (`--line-fade`). On inner pages one rule in `style.css` (`.page-header-section ~ .full-bleed`) draws it, so a page stylesheet never adds its own border between sections. Lines between the rows of a list (`.region`, `.recipe`, `.numbered-list`) and lines inside a box stay solid (`--border-line`).
- **Footer:** `.footer`, `.footer-main`, `.footer-logo`, `.footer-brand`, `.footer-brand-tagline`, `.footer-links`, `.footer-about`, `.footer-bottom`, `.footer-legal`. The footer is a dark tint (`--footer-bg`) under a thin line.

---

## 7. Sections of `style.css`

In order: Breakpoints, Variables, Global (which also holds the scrollbar), Skip link, Site header and navigation bar, Buttons, Labels and links, Hero, Plates, Page header, Shared components, Home sections (with one banner for each section), Footer, Media queries.

The width and touch queries are collected at the bottom. Three groups sit beside the rules they change instead: the scrollbar queries (in Global), the glass header fallbacks (after the header rules) and the reduced motion block (after the button rules). Breakpoints are listed in [css-writing-guide.md](css-writing-guide.md#8-breakpoints-and-media-queries). In this file they are:

| Query | What it does |
| --- | --- |
| up to 1080px | The nav becomes a hamburger menu. `nav.js` uses 1081px as the desktop check. |
| up to 900px | The hero, the halo-halo fact, the plates, the regions, the near me notice, split blocks, chapters and panels stack. The footer goes to two columns. |
| up to 900px, or a touch screen | Links get a comfortable 44px tap area. |
| up to 640px | The footer goes to one column and its legal links stack. Plate rows and button rows stack. |
| 1081px and up, on a touch screen | The same tap area for the desktop nav. |

---

## 8. Variables

The variables are in `:root` at the top of `style.css`. What each color control changes, and how to try a new palette, is in [colors.md](colors.md).

| Group | Variables |
| --- | --- |
| Fonts | `--font-heading` (Cardo), `--font-body` (Poppins) |
| Page | `--page-bg` `#06170F`, `--page-bg-top` `#0B2A21`, `--page-glow` `#1B5240`, `--page-gradient`, `--page-gutter` |
| Base colors | `--color-text` `#F2E6CF`, `--color-text-muted`, `--color-heading`, `--color-ink`, `--color-primary` `#C9A45C`, `--color-shade` `#000000`, `--color-border` |
| Focus | `--focus-ring` |
| Buttons | `--button-bg`, `--button-text`, `--button-border`, `--button-bg-hover`, `--button-text-hover`, `--button-border-hover`, `--button-outline-text`, `--button-outline-border`, `--button-outline-bg-hover`, `--button-outline-text-hover` |
| Header | `--header-bg`, `--header-menu-bg`, `--header-blur` |
| Links and labels | `--link-text`, `--link-text-hover`, `--label-text`, `--label-size`, `--label-spacing` |
| Form fields | `--field-bg`, `--field-border`, `--field-text` |
| Plates | `--plate-size` (22rem), `--plate-size-large` (40rem), `--plate-size-small` (11rem), `--plate-fill` (88%) |
| Footer and scrollbar | `--footer-bg`, `--scrollbar-track`, `--scrollbar-thumb`, `--scrollbar-thumb-hover` |
| Text sizes | `--text-base`, `--text-small`, `--text-h1`, `--text-h2`, `--text-h3`, `--text-numeral` |
| Spacing | `--section-space` (space above and below every section), `--section-gap` (space under a section header) |
| Lines and motion | `--border-line` (a thin line in the border color), `--line-fade` (a thin gold line that fades out at both ends, drawn as a background at the top of a section), `--transition` (`0.2s ease`) |
| Shape and shadow | `--radius-md`, `--radius-pill`, `--shadow-menu` |
| Sizes | `--container-width` (1300px), `--site-nav-height` (72px), `--hero-max-height` (64rem), `--logo-spacing` |

Notes:

- Only `--radius-md` and `--radius-pill` exist. A circle uses `50%`, which the guides allow.
- `--gutter-x` is not in `:root`. `.full-bleed` sets it from `--page-gutter`, and a single section can override it.
- `--color-ink` is for text on the gold parts, which are the buttons. `--color-shade` is only for darkening (the footer tint, the scrollbar track and the menu shadow).
- Contrast (WCAG AA needs 4.5:1 for small text):

| Pair | Ratio |
| --- | --- |
| Cream text on `--page-bg` / `--page-bg-top` / the brightest glow | 14.9 / 12.4 / 7.3 |
| Muted cream on `--page-bg` / `--page-bg-top` / the brightest glow | 9.3 / 8.1 / 5.1 |
| Gold on `--page-bg` / `--page-bg-top` | 7.9 / 6.5 |
| Dark green on a gold button / on a hovered (cream) button | 7.9 / 14.9 |
| Gold on the brightest point of the glow | 3.8 |

  The glow is a faint band at the top of the page, behind the hero, and fades out. Gold on its brightest point is below 4.5:1, so small gold text is kept off the very top center of the page, or is kept large.

---

## 9. Fonts

The fonts are self-hosted `.woff2` files in `assets/fonts/`, declared with `font-display: swap`. Only the weights listed here are loaded, so only those are used.

| Family | Files | Used for |
| --- | --- | --- |
| Cardo | Regular (400), Italic (400), Bold (700) | Headings (`--font-heading`), the italic gold accent word and the large numerals |
| Poppins | Regular (400), Italic (400), SemiBold (600), Bold (700) | Body text (`--font-body`) |

Each page preloads `Cardo-Regular.woff2` and `Poppins-Regular.woff2` (see [html-writing-guide.md](html-writing-guide.md#1-page-skeleton)). Headings use weight 400.

---

## 10. Using `.full-bleed`

Add the class in the HTML, then set only the vertical spacing in CSS. The side gutter comes from `--page-gutter` in `:root`, which moves the gutter of every section at once. Most sections need nothing more than their spacing:

```css
.near-me-section {
    padding-block: 2.5rem;
    border-block: var(--border-line);
}
```

Set `--gutter-x` on a section only when it needs a different gutter. No section does today, and the variable goes on the first line of the rule (an illustration, not copied from the project):

```css
.example-section {
    --gutter-x: 1.5rem;

    padding-block: 3rem;
}
```

---

## 11. Reduced motion

`style.css` has one `@media (prefers-reduced-motion: reduce)` block, in the Buttons section. It turns off smooth scrolling, the button press (`.button:active`) and the flipping menu arrow. A page stylesheet whose own rules move something carries its own block. None does today. Color-only fades do not need one, and the gold diamond only sits in place. See [css-writing-guide.md](css-writing-guide.md#7-transitions-and-motion).

---

## 12. JavaScript

`js/nav.js` is the only script. It:

- adds and removes `.is-open` on `.site-nav`
- updates `aria-expanded` and `aria-label` on the toggle button
- closes the menu on Escape, on a click outside it, on a link click, and when the window grows past 1080px

Page stylesheets and pages do not need any other script. The More dropdown is a `<details>` element and is not handled by the script (see [bugs.md](bugs.md), item 4).