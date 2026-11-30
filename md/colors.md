# Color Controls

> **Purpose:** Lists the variables that control the colors of the page, buttons, header, links, labels, form fields, footer and scrollbar, what each one changes, and where it is used. Use it to try a new palette quickly.
> **Read when:** Changing colors, trying a palette, or adding a new button, link or section.
> **Related:** [overview.md](overview.md) · [global.md](global.md) · [css-writing-guide.md](css-writing-guide.md) · [bugs.md](bugs.md)

The variables are in `:root` at the top of `css/style.css`. The base colors come first, and the **QUICK CONTROLS** block follows them. Every page uses them, so one change shows up on every page.

The site is a dark emerald page with cream text and gold details. Dark green text is used only on the gold buttons.

---

## 1. How to change colors

There are two layers, and both live in `:root`.

| Layer | Variables | What a change does |
| --- | --- | --- |
| Base palette | `--page-bg`, `--page-bg-top`, `--page-glow`, `--color-text`, `--color-primary`, `--color-ink`, `--color-shade` | Changes everything that uses that color, including parts with no quick control (nav links, breadcrumb, numerals, diamonds, borders) |
| Quick controls | `--button-*`, `--header-*`, `--link-*`, `--label-*`, `--field-*`, `--footer-bg`, `--scrollbar-*`, `--page-gradient` | Changes one kind of element only |

Each quick control starts as a base color, for example `--button-bg: var(--color-primary);`. To change only the buttons, replace the right-hand side with a color:

```css
--button-bg: #D8B56A;
--footer-bg: color-mix(in srgb, var(--color-shade) 40%, transparent);
```

Hex colors are written in capitals and only inside `:root`. A see-through color is written with `color-mix` (a color mixed with `transparent`), never with `rgba`. To go back to following the base palette, put the `var(--color-...)` value back.

### Trying a new palette

Four base colors set the whole look. Change these and the rest follows:

| Variable | Now | What it is |
| --- | --- | --- |
| `--page-bg` | `#06170F` | The darkest green, at the bottom of the page |
| `--page-bg-top` | `#0B2A21` | The green at the top of the page |
| `--page-glow` | `#1B5240` | The soft light at the top center |
| `--color-primary` | `#C9A45C` | Gold: buttons, links, labels, logo, numerals, diamonds |
| `--color-text` | `#F2E6CF` | Cream: text and headings |

`--color-ink` (the text on gold buttons) is the same as `--page-bg`. `--color-shade` is black, used for shadows and to darken. `--color-text-muted` is `--color-text` at 78%, so it follows the cream.

---

## 2. Buttons

Used by `.button` and `.button-outline`, the Search button in the home hero (`.hero-search button`) and the skip link.

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--button-bg` | Filled button: background | `--color-primary` (gold) |
| `--button-text` | Filled button: text | `--color-ink` (dark green) |
| `--button-border` | Filled button: border | `--color-primary` |
| `--button-bg-hover` | Filled button: background on hover | `--color-text` (cream) |
| `--button-text-hover` | Filled button: text on hover | `--color-ink` |
| `--button-border-hover` | Filled button: border on hover | `--color-text` |
| `--button-outline-text` | Outline button: text | `--color-primary` |
| `--button-outline-border` | Outline button: border | `--color-primary` |
| `--button-outline-bg-hover` | Outline button: background on hover | `--color-primary` |
| `--button-outline-text-hover` | Outline button: text on hover | `--color-ink` |

Notes:

- An outline button (`button button-outline`) has a see-through background. On hover it fills with gold and its text turns dark green.
- A disabled button (the "Show Another Dish" button, the sign-in buttons) is faded to 70% and does not react to hover. It keeps its normal colors.
- The Search button in the hero follows `--button-bg` and `--button-text`, so a new button color shows there too.

---

## 3. Header

The navigation bar is dark glass. It runs the full screen width and has three controls.

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--header-bg` | The see-through tint over the page | `--page-bg` at 40% |
| `--header-menu-bg` | The almost solid tint behind the dropdown and the open phone menu | `--page-bg-top` at 96% |
| `--header-blur` | How much the page behind the bar is blurred | `14px` |

Notes:

- The logo, the menu button and the current page link are gold. The other links are cream and turn gold on hover. They follow `--color-primary` and `--color-text`.
- At 40% the page shows through the bar, so cream links over a bright dish plate can be harder to read. Check the links while scrolling before lowering it.
- Browsers without `backdrop-filter`, and visitors who ask for less transparency, get a solid bar in `--page-bg`, and a solid dropdown in `--page-bg-top`.

---

## 4. Links and labels

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--link-text` | Text links (`.text-link`) | `--color-primary` |
| `--link-text-hover` | Text links on hover, and form field borders on hover and focus | `--color-text` |
| `--label-text` | Small gold lines (`.label`, the footer headings, the footer tagline, form labels, the fact names and the list numbers) | `--color-primary` |
| `--label-size` | Size of those small lines | `0.75rem` |
| `--label-spacing` | Space between their letters | `0.16em` |

Small gold text is at its weakest on the brightest part of the page glow. See the contrast table below and item 5 in [bugs.md](bugs.md).

---

## 5. Page background

The page is painted once, on the `body`. There is no texture, no image and no section background.

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--page-gradient` | The soft glow at the top, falling off to dark green | A radial gradient of `--page-glow`, over a linear gradient from `--page-bg-top` to `--page-bg` |

Every section is open on this gradient. The only framed area is `.panel`, which has a thin gold line and no background. To make one section solid, set the background in that section's own rule.

### Text on the page

| Text | Color | On `--page-bg` | On `--page-bg-top` | On `--page-glow` |
| --- | --- | --- | --- | --- |
| Cream text and headings | `--color-text` | 14.9:1 | 12.4:1 | 7.3:1 |
| Muted cream | `--color-text-muted` | 9.3:1 | 8.1:1 | 5.1:1 |
| Gold | `--color-primary` | 7.9:1 | 6.5:1 | 3.8:1 |

Gold on the full glow is below 4.5:1, which small text needs. The glow only reaches that color near the top center of the page, so check the breadcrumb and labels at the top of the inner pages in a browser.

---

## 6. Form fields

Used by the hero search box and by `.form-field`.

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--field-bg` | Field background | `--page-bg` at 45% |
| `--field-border` | The thin gold line of the field | `--color-primary` |
| `--field-text` | Text typed into the field | `--color-text` |

Notes:

- The placeholder is muted cream. A field label is always a real `<label>`, in the small gold style (`--label-text`).
- On hover and focus the field line turns cream (`--link-text-hover`).
- The checkbox color follows `--color-primary`.

---

## 7. Footer and scrollbar

| Variable | Changes | Starts as |
| --- | --- | --- |
| `--footer-bg` | The footer background, a darker layer over the page | `--color-shade` at 25% |
| `--scrollbar-track` | The scrollbar track | `--color-shade` at 45% over `--page-bg` |
| `--scrollbar-thumb` | The scrollbar thumb | `--color-text` at 25% over `--page-glow` (a light green) |
| `--scrollbar-thumb-hover` | The scrollbar thumb on hover | `--color-text` at 45% over `--page-glow` |

Notes:

- The footer text is muted cream, the headings and the logo are gold, and the links turn gold on hover. Muted cream on the footer is 9.3:1 or better.
- Chrome, Edge and Safari use the scrollbar only with a mouse, and show it with no arrow buttons. A phone keeps its own thin scrollbar and only gets the thumb color. Firefox gets a thin scrollbar in the same colors.
- The thumb on the track is 3.9:1, which is enough for a non-text part.

---

## 8. Not covered by these controls

These use the base palette directly, so change them through the base colors, or ask for a control:

- Nav links, the logo and the menu button
- Headings (`--color-heading`, which follows `--color-text`)
- Borders and thin lines: `--color-border` is gold at 35%, and `--border-line` uses it. `--line-fade` is the fading gold line at the top of each section (gold at 45%, fading out at both ends). The plate ring, the row dividers, the panel and the diamonds' lines all follow the border color.
- The gold diamonds, the numerals, the breadcrumb current page and the trivia highlight (`--color-primary`)
- The focus ring, which has its own variable, `--focus-ring`. It is gold on every surface, because every surface is dark green.
- The dropdown shadow (`--shadow-menu`, black at 35%)

---

## 9. Check the contrast

When text and background colors change, check each pair with a contrast checker. Small text needs at least 4.5:1.

| Text | On | Now |
| --- | --- | --- |
| `--button-text` | `--button-bg` | 7.9:1 |
| `--button-text-hover` | `--button-bg-hover` | 14.9:1 |
| `--button-outline-text` | the page, at its lightest | 3.8:1 (see above) |
| `--color-text`, `--color-heading` | the page, at its lightest | 7.3:1 |
| `--color-text-muted` | the page, at its lightest | 5.1:1 |
| `--color-primary` (gold text) | the page, at its lightest | 3.8:1 |

The full list of pairs is in [global.md](global.md).

---

## 10. Adding new things

- A new button uses `class="button"`, or `class="button button-outline"`. It takes its colors from the `--button-*` variables.
- A new link uses `class="text-link"`. A new small gold line uses `class="label"`.
- A new full-width section carries `full-bleed` in the HTML and needs no background, because the page gradient shows through. Add a background only to make one section solid.
- A contained area, like a form or a notice, uses `class="panel"`. Keep these rare.
- A new gold detail uses `var(--color-primary)`, and new text uses `var(--color-text)` or `var(--color-text-muted)`. Never write a hex color outside `:root`. If a new color is needed, add a variable in the matching group in `:root`, with a short comment.