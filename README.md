# Word Wheel Game Template

A re-usable, self-contained word-wheel game you can rebrand for any business
and restyle with a one-word theme change.

Built from `flower-city-fortune.html` — same game logic, same accessibility
work, but everything business-specific pulled out into a single config block.

```
game-templates/
├── README.md
├── word-wheel-template.html    ← the whole game, one file, ~60 KB
├── themes/                     ← screenshots of the five presets
└── examples/                   ← three finished rebrands, playable as-is
```

---

## Quick start

1. Open `word-wheel-template.html` in a plain-text editor (VS Code, Notepad,
   TextEdit — plain text only).
2. Scroll to the banner **`EDIT THIS BLOCK ONLY`** in the `<script>` tag.
3. Change the values. Save. Done.

Nothing else in the file needs to change — the header, page title, meta
description, footer, help panel, sample-content tag and trivia labels are all
filled in from the config at load time.

---

## The config block

| Section | What it controls |
|---|---|
| **1. Identity** | `gameName`, `tagline`, `business`, `title`, `metaDescription` |
| **2. Theme** | `theme` — one word, see below |
| **3. Guardrail labels** | `purchaseNoun`, `complianceLead`, `footerSampleName`, `sampleLabel` |
| **4. Categories** | `name`, one-line `note`, and `sample: true` for placeholder copy |
| **5. Phrases** | one array per category, keyed by the exact category name |
| **6. Trivia** | `q`, 2–5 `options`, `answer` index, `why`, `sample: true` |
| **7. Fallback** | last-resort puzzle if everything else fails validation |

Category names are the join key: `categories[].name` must match the key used in
`phrases` character for character (including `&` and capitalisation).

### The `sample` flag

`sample: true` marks **placeholder content**. The game then:

- shows the *"editable sample content"* tag beside the category chip, and
- labels trivia cards *"\<sampleLabel\> · editable sample content"*.

Leave it off for content your team has confirmed. The default config ships the
Rochester category as sample content, exactly as the original game does.

---

## Themes

Five presets ship in the file: **`warm`** (the original palette, also the
no-JavaScript default), **`midnight`**, **`ocean`**, **`autumn`**, **`slate`**.

Set one word in the config:

```js
theme: "ocean",
```

| Warm (default) | Midnight |
|---|---|
| ![warm theme](themes/warm.png) | ![midnight theme](themes/midnight.png) |

| Ocean | Autumn |
|---|---|
| ![ocean theme](themes/ocean.png) | ![autumn theme](themes/autumn.png) |

| Slate |
|---|
| ![slate theme](themes/slate.png) |

To add your own, copy any preset object in the `THEME PRESETS` section and edit
the hex values. Every colour in the game is a CSS variable — there are no
hard-coded colours left in the stylesheet.

### Contrast is checked, not assumed

All five presets were audited against **22 text/background pairs each (110
total)** using the WCAG 2.1 relative-luminance formula — body text, card text,
tile letters, keypad keys, buttons and their hover states, the topbar, the 21+
badge, chips, correct/wrong feedback, the compliance box and the focus ring.
**Every pair passes AA (4.5:1 for text, 3:1 for the focus ring).**

If you create a custom theme, run the same check before shipping it — light
text on a light hover state is the usual failure.

---

## Examples

Three finished rebrands live in [`examples/`](examples/) — open one and it
plays immediately:

| Example | Business | Theme |
|---|---|---|
| [`harbor-lights.html`](examples/harbor-lights.html) | Harbor Lights Cafe | `ocean` |
| [`page-and-spine.html`](examples/page-and-spine.html) | Page & Spine Books | `autumn` |
| [`cycle-works.html`](examples/cycle-works.html) | Cycle Works Shop | `midnight` |

They show a configured template end to end: content, guardrail wording, the
`sample` flag and a theme, all coming from the `CONFIG` block alone.
Details in [`examples/README.md`](examples/README.md).

---

## Still guaranteed by the template

- **One file.** No internet, libraries, fonts, images or other files.
- **Zero external references** — no `http://`, no `src=`, no `fetch`, no
  cookies, no local storage, no analytics, no player data saved.
- **Validates its own content** at startup and skips anything malformed,
  falling back to a built-in puzzle so the game never breaks.
- **Keyboard + screen-reader support** preserved (ARIA labels, live regions,
  focus handling, `prefers-reduced-motion`).
- **21+ notice and compliance-lead review note** are present in the header,
  footer and help panel.

---

## Content guardrails (apply to every rebrand)

- **21+ only** — stated prominently.
- No consumption, intoxication or increased-use encouragement.
- No dosage guidance, medical or wellness claims.
- No purchase prompts, product recommendations or prizes.
- Playing must not imply eligibility to purchase anything.
- Terpene questions: **aroma associations only**, never effects claims.
- Responsible use: **safe storage, away from children and pets**.
- Anything marked `sample: true` is placeholder copy — confirm before release.

> **Have the compliance lead review all content and any public or
> customer-facing use before release.**

This game and any advertising for it are not presented as legally approved or
compliant.

---

## Verified working

Tested in Chromium:

- default (warm) config — full round played, win and loss paths, help panel
  category list, trivia modal, skip/continue buttons, zero console errors;
- a fully rebranded config (different name, business, meta description,
  purchase noun, compliance lead, categories, phrases, trivia and the `ocean`
  theme) — every field propagated correctly, zero console errors.
