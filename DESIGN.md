# DESIGN.md — gretchenmaciolek.com

This file sets the visual rules for this site. Read it before changing any HTML or CSS. When a request conflicts with this file, follow this file and say so.

The site is plain HTML and one stylesheet (`styles.css`). There is no build step and no JavaScript framework. Keep it that way.

## Who the site is for

Hiring managers and recruiters in healthcare, insurance, financial services, government, and AI product teams. They read a case study to judge how I think. The design should help them read, then show the work.

## Design direction: the annotated document

My work is mapping forms to regulations, rules, and data, then turning them into something people can use. The site borrows the look of that work: a well-set document that someone has marked up while reading. That means highlighter marks, margin notes, numbered figures, and cited sources.

Use these touches sparingly. A page should read as a clean document first. The annotations are an accent, not the main event.

## Principles

1. **Reading comes first.** Every choice must make the text easier to read, or it doesn't go in.
2. **Show the work.** Real screenshots, diagrams, and artifacts from the project beat decoration. No stock photos, illustrations of people, or AI-generated images.
3. **One idea of emphasis per screen.** Each section gets at most one highlighted phrase or big number.
4. **Accessible by default.** WCAG 2.2 AA is the floor, not a goal.
5. **Quiet motion or none.** See Motion.

## Color

Defined as CSS custom properties in `:root` in `styles.css`. Never hard-code a color in a rule. Use the variable.

| Token | Value | Use |
|---|---|---|
| `--ink` | `#1d2329` | Body text, headings |
| `--ink-soft` | `#4a545e` | Metadata, captions, nav, margin notes |
| `--paper` | `#fbfaf7` | Page background (warm off-white, like paper) |
| `--rule` | `#d9d6cf` | Dividers and image borders (decorative only) |
| `--accent` | `#1f5f8b` | Links, hover states |
| `--accent-deep` | `#174a6c` | Big result numbers |
| `--accent-soft` | `#e8f0f6` | Background for callout boxes |
| `--marker` | `#f6e7b0` | Highlighter mark behind key phrases |

Checked contrast against `--paper`: ink 15.2:1, ink-soft 7.4:1, accent 6.6:1, accent-deep 9.0:1. Ink on marker is 12.8:1. Recheck contrast whenever a value changes.

Don't add new colors without adding a token here first.

## Typography

Two typefaces from Google Fonts:

- **Headings and the site name:** Source Serif 4, weights 600 and 700. It gives the site a voice and reads like a well-set document.
- **Body, navigation, and metadata:** Public Sans, weights 400 and 700, plus italic 400. This is the U.S. Web Design System typeface, kept as a quiet nod to government work.

CSS variables: `--serif: "Source Serif 4", Georgia, serif;` and `--sans: "Public Sans", system-ui, sans-serif;`

| Element | Font | Size | Weight | Line height |
|---|---|---|---|---|
| `h1` | serif | `clamp(2.2rem, 5vw, 3.2rem)` | 700 | 1.1 |
| `h2` | serif | 1.75rem | 600 | 1.2 |
| `h3` | serif | 1.25rem | 600 | 1.3 |
| Lede (`.lede`) | sans | 1.25rem | 400 | 1.5 |
| Body | sans | 1rem (root is 112.5%, about 18px) | 400 | 1.6 |
| Metadata, captions | sans | 0.88rem | 400 | 1.5 |
| Big result (`.big`) | serif | 3.5–4.5rem | 700 | 1 |

Rules:
- Body text stays within `--measure` (40rem) so lines stay a comfortable length.
- Use sentence case for all headings. No all-caps, except short figure labels ("FIG. 1"), which use letter-spacing of 0.08em.
- Don't use bold for emphasis inside paragraphs more than once per section.

## Layout and spacing

- Page width: `.wrap`, max 64rem, 1.5rem side padding.
- Spacing scale (use only these): 0.25, 0.5, 1, 1.5, 2, 3, 4, 5rem.
- Space between major sections: 3.5–5rem. Space before an `h2` is always more than the space after it.
- Home page exception: use 3rem from the intro to Selected work (1.5rem at 40rem and below) so the work appears sooner. At 40rem and below, the homepage main content has 1rem side padding, the lede uses body size, and the work list switches from two columns (metadata | content) to one.
- On the home page, follow the short intro with Selected work. Keep career context with the invitation to get in touch, next to the contact links.
- Case studies may use a right margin column on wide screens (above 60rem) for margin notes. On smaller screens, margin notes sit inline after the paragraph they belong to.

## Components

### Highlighter mark
Marks the one phrase a reader must not miss in a section.
- Markup: `<mark>phrase</mark>`
- Style: `background: linear-gradient(transparent 55%, var(--marker) 55%)`, so the mark sits under the lower half of the text, like a real highlighter. No padding or rounded corners.
- Limit: one per section.

### Big result
A single number with a one-sentence explanation (for example, "73% fewer claims sent to manual processing").
- Markup: existing `.result` and `.big`.
- Number in `--accent-deep`, serif.
- Limit: one per case study hero, plus at most one more in the body.

### Margin note
A short aside: a definition, a source, or a "why this matters."
- Markup: `<aside class="note">`
- Style: sans, 0.88rem, `--ink-soft`, with a 2px `--rule` left border.
- 40 words or fewer.

### Figure
Screenshots and diagrams from the project.
- Markup: existing `figure.shot` with `figcaption`.
- Caption starts with a figure label: "Fig. 1 — The two early directions I reviewed."
- Image border: 1px `--rule`, radius 4px. No drop shadows.
- Every image needs alt text that describes what the image shows, not just what it is.

### Facts list
The role/team/scale summary at the top of a case study. Keep the existing `.facts` grid.

### Quote
Research participant quotes. Keep the existing `blockquote` style. Reproduce quotes exactly as written, including original punctuation.

### Callout box
For a key principle or summary. Use rarely.
- Background `--accent-soft`, padding 1.5rem, radius 4px, no border.

## Imagery

- Use only real artifacts from my work: screenshots, flows, object maps, annotated forms.
- Crop screenshots tightly to the part that matters. Annotate with numbered markers when a caption refers to specific parts.
- Don't use stock photography, decorative illustrations, emoji, or icon sets.
- Don't show client details without permission.

## Motion

- Allowed: color and underline transitions on links and hover states, 150ms or less.
- Not allowed: scroll-triggered animation, parallax, animated backgrounds, shaders, page transitions, auto-playing anything.
- Wrap every transition in `@media (prefers-reduced-motion: no-preference)`.

## Accessibility

- WCAG 2.2 AA minimum.
- Visible focus style on every link and control: 2px solid `--accent` outline with a 2px offset. Never remove outlines.
- Links in body text are always underlined.
- Heading levels go in order. One `h1` per page.
- Pages must work at 400% zoom and at 320px wide without horizontal scrolling.
- Test with keyboard only before publishing any change.

## Don'ts

- Don't add a JavaScript framework, a CSS framework, or a build step.
- Don't add new fonts, colors, or spacing values outside this file.
- Don't center body text.
- Don't use gradients, glassmorphism, drop shadows, or dark mode for now.
- Don't make headings or copy punchier. Content changes go through me.
