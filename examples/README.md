# Examples

Three finished rebrands of [`../word-wheel-template.html`](../word-wheel-template.html).
Each one is a complete, self-contained game — download it, double-click it, and
it plays. Then open it in a text editor and edit the `CONFIG` block to make it
yours.

They exist to answer one question: *what does a configured template actually
look like?*

---

## Harbor Lights — cafe, `ocean`

[Open `harbor-lights.html`](harbor-lights.html) · screenshot below

| Config field | Value |
|---|---|
| `gameName` | Harbor Lights Word Wheel |
| `business` | Harbor Lights Cafe |
| `theme` | `ocean` |
| `purchaseNoun` / `complianceLead` | coffee / cafe |
| `footerSampleName` / `sampleLabel` | Portland Picks / Portland pick |
| Categories | Coffee Basics, **Portland Picks** *(sample)* |
| Phrases | 5 + 4 · Trivia: 4 (2 marked sample) |

![Harbor Lights theme](harbor-lights.png)

---

## Page & Spine — bookstore, `autumn`

[Open `page-and-spine.html`](page-and-spine.html) · screenshot below

| Config field | Value |
|---|---|
| `gameName` | Page & Spine Word Wheel |
| `business` | Page & Spine Books |
| `theme` | `autumn` |
| `purchaseNoun` / `complianceLead` | books / bookstore |
| `footerSampleName` / `sampleLabel` | Ashfield Picks / Ashfield pick |
| Categories | Shelf Talkers, Story Shapes, **Ashfield Picks** *(sample)* |
| Phrases | 5 + 4 + 4 · Trivia: 4 (1 marked sample) |

![Page & Spine theme](page-and-spine.png)

---

## Cycle Works — bike shop, `midnight`

[Open `cycle-works.html`](cycle-works.html) · screenshot below

| Config field | Value |
|---|---|
| `gameName` | Cycle Works Word Wheel |
| `business` | Cycle Works Shop |
| `theme` | `midnight` |
| `purchaseNoun` / `complianceLead` | bikes / bike shop |
| `footerSampleName` / `sampleLabel` | Riverbend Routes / Route note |
| Categories | Bike Basics, Trail Talk, **Riverbend Routes** *(sample)* |
| Phrases | 5 + 5 + 4 · Trivia: 4 (1 marked sample) |

![Cycle Works theme](cycle-works.png)

---

## What each example demonstrates

- **Theme via one word.** Only `theme` changed — the colours are the shipped
  presets, already audited to WCAG AA.
- **Content is entirely config.** Categories, phrases, trivia and the fallback
  puzzle all live in the `CONFIG` block; no game code was touched.
- **The `sample` flag in practice.** Each example keeps one category marked
  `sample: true`, so the *"editable sample content"* tag and the labelled trivia
  card are visible in the real UI.
- **Guardrails travel with the template.** Every example still carries the 21+
  badge, the "word game only" disclaimer, the privacy and status footer, and the
  compliance-lead review note — only the purchase noun and compliance lead were
  reworded for the business.
- **Still one file with zero external references.** No network, no libraries, no
  fonts, no images, no stored player data.

## Verified

All three were loaded in Chromium: zero console errors, and every config field
(page title, header, tagline, footer, help-panel category list, guardrail
labels, computed theme colours) confirmed to render from `CONFIG`.

---

**Have the compliance lead review all content and any public or customer-facing
use before release.** These examples are not presented as legally approved or
compliant. Any business named here is fictional sample content.
