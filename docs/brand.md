# Brand guidelines

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../brand/logo-dark.svg">
    <img src="../brand/logo.svg" alt="Blindspot" width="300">
  </picture>
</p>

## Idea: the gap

A blind spot is the part of the view you don't see until something points at it. The mark
is a ring, the field of view, broken at two o'clock. The violet dot sits in the gap: the
piece you were missing, now visible. That is the whole product in one shape. Blindspot
does not judge the code; it shows you where to look.

## Mark

| File                                                      | Use                                  |
| --------------------------------------------------------- | ------------------------------------ |
| [`brand/mark.svg`](../brand/mark.svg)                     | On light backgrounds                 |
| [`brand/mark-dark.svg`](../brand/mark-dark.svg)           | On dark backgrounds                  |
| [`brand/logo.svg`](../brand/logo.svg)                     | Mark and wordmark, light backgrounds |
| [`brand/logo-dark.svg`](../brand/logo-dark.svg)           | Mark and wordmark, dark backgrounds  |
| [`brand/social-preview.png`](../brand/social-preview.png) | GitHub social preview (1280 × 640)   |

**Construction** (64 × 64 grid): a ring of radius 22 and stroke width 8 with round caps,
open from −73° to 3° (measured clockwise from three o'clock). A dot of radius 6 sits on the
ring's path at −35°, centred in the gap. Ring and dot never touch.

**Rules**

- The minimum size is 16 px. Below that, use the word "Blindspot" instead.
- Keep clear space of at least the dot's diameter on every side.
- The ring takes the text colour (Ink or Paper). The dot is always Signal.
- Don't rotate the mark, close the gap, move the dot, outline it, or add effects.

## Colour

| Token  | Light     | Dark      | Use                                           |
| ------ | --------- | --------- | --------------------------------------------- |
| Ink    | `#121218` | —         | Text and the ring on light backgrounds        |
| Paper  | `#fafaf7` | —         | Backgrounds, and the ring on dark backgrounds |
| Signal | `#5b3fd6` | `#b4a6ff` | The dot, focus rings, small accents           |

Signal passes WCAG AA for text against every report background: 6.3–6.7:1 in light mode and
7.8–8.7:1 in dark mode. A test in `packages/report` checks this.

**Signal is violet on purpose.** The report's bands use red, orange, yellow, green and grey
to mean High, Elevated, Moderate, Low and Insufficient evidence. The brand must never borrow
a band colour, and band colours must never decorate the brand. Otherwise the logo would
read as a risk level.

## Type

- System fonts only: `system-ui` for text and `ui-monospace` for paths and hashes. The HTML
  report works offline under a strict Content Security Policy, so it loads no web fonts.
- The wordmark is lowercase **blindspot**, bold, with slightly tight tracking. Artwork
  that ships text (the logos and the social preview) names Inter first.
- In sentences, write **Blindspot** with a capital B.
- The tagline is **Know the code.**, always with the full stop.

## Voice

Blindspot describes; it does not predict ([ADR 0008](decisions/0008-descriptive-not-predictive.md)).

| Do                                                | Don't                          |
| ------------------------------------------------- | ------------------------------ |
| "Total cognitive complexity is 86 (top 2% here)." | "This file is dangerous."      |
| "Worth a careful review before you change it."    | "This file will break."        |
| "The attention index sorts files for review."     | "Blindspot predicts bugs."     |
| "Most recent changes came from one contributor."  | "Only Alice understands this." |

- Describe files, never people. Never rank, name or blame a developer.
- Give numbers with context: compared with what, and over which window.
- Say what Blindspot could not see as plainly as what it could.
- A test fails the build on predictive wording ("predicts", "bug-prone", "accurately" and
  similar) in product copy. See `packages/core/src/hygiene.test.ts`.

## Where the brand appears

- **HTML report:** the mark sits inline beside the wordmark, and Signal is used for the dot
  and focus rings. The mark is inline SVG, so the report's CSP keeps `img-src 'none'`.
  For the same reason there is no favicon.
- **Terminal:** "Blindspot" in the header is bold violet when color is on, and plain
  otherwise.
- **READMEs:** the logo, switching between light and dark versions.
- **GitHub Action:** the Marketplace badge is the `eye-off` icon in purple, the closest
  match GitHub's fixed icon and colour set allows.
- **GitHub social preview:** upload `brand/social-preview.png` under Settings → General →
  Social preview.

To regenerate the PNG after changing the SVG, render `brand/social-preview.svg` with
`rsvg-convert` and the Inter font installed (`apt-get install librsvg2-bin fonts-inter`).
