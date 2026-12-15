# Personal Visual Style Guide — Karan Ruparell

This document defines the visual language, layout rules, colour tokens, typography, and editorial standards for `kruparell.github.io` (and future personal web projects). It synthesises three specific influences:

1. **Amanda Matthes (`amanda-matthes.github.io`):** Card-free, two-column reading layout divided strictly by `1px` hairlines and clean tabular logs.
2. **Vitus Benson (`vitusbenson.github.io`):** Crisp academic bibliography rows, flat `1px solid` rectangular action buttons, BibTeX drawers, and a restrained light/dark theme toggle.
3. **ECMWF Visual Language (`ecmwf.int`):** Sharp `0px` geometry, light-weight (`300`) display headings, technical cerulean/navy palette, and structured print-like rules.

---

## 1. Core Design Principles

- **Editorial Restraint:** The content—research, papers, talks, and links—is the interface. Decoration must never compete with reading.
- **Lines, Not Boxes:** Separate sections, updates, publications, and timeline rows with whitespace and `1px solid` horizontal hairlines rather than shaded cards or bordered containers.
- **Technical Clarity:** Prefer tabular, aligned dates, crisp rectangular controls, and predictable visual hierarchy inspired by meteorological bulletins and academic monographs.
- **Single-Page Utility:** Keep the main page concise and scannable via collapsible history (`Show all` updates) and inline BibTeX drawers rather than spreading thin content across unnecessary subpages.

---

## 2. Hard "Anti-AI" Ban List

Future edits and pages **must not** introduce any of the following motifs:

- **No rounded cards or containers:** Never apply `border-radius: 6px`–`16px` to content boxes, buttons, inputs, tables, or code blocks. Never use `border-radius: 999px` pill chips, tag pills, or status badges.
- **No content cards or bento grids:** Do not wrap bio paragraphs, update items, experience entries, or publications inside shaded boxes, KPI stat banners, or multi-column card grids.
- **No drop shadows or hover float lifts:** Zero `box-shadow` declarations and zero `transform: translateY(...)` hover animations.
- **No gradients or glowing accents:** Zero linear/radial gradients on backgrounds, buttons, borders, or headline text; zero `4px`–`5px` coloured left/top border accent stripes on blocks.
- **No pastel washes or weird neons:** Avoid lavender/mint/peach backgrounds, high-saturation neons, purple-on-dark palettes, or multi-hue category colour-coding. One primary accent colour per mode is sufficient.
- **No icon clutter or decorative badges:** Do not decorate section headings, lists, or navigation links with arbitrary icons, emojis, or pulsing status dots.
- **No LLM filler prose:** Write direct, plain, factual English. Avoid hollow phrases such as *"delving into"*, *"leveraging cutting-edge"*, *"passionate trailblazer"*, or *"bridging the gap"*.

---

## 3. Colour System

Two paired modes are supported via `data-theme="light"` and `data-theme="dark"` on `<html>`, defaulting to the visitor's OS preference (`prefers-color-scheme`) with `localStorage` persistence.

### Light Mode — *ECMWF Technical Print* (Default)

| Token | Hex | Role |
|---|---|---|
| `--bg` | `#FFFFFF` | Primary page canvas |
| `--bg-subtle` | `#F3F6F9` | Subtle technical surface (BibTeX drawer only) |
| `--ink` | `#111315` | Primary body copy |
| `--ink-strong` | `#000000` | Headings, paper titles, active emphasis |
| `--ink-muted` | `#585A5D` | Dates, affiliations, secondary metadata |
| `--rule` | `#D0D5DD` | `1px` table row and item dividers |
| `--rule-strong` | `#111315` | `1px` section header rules and rectangular button outlines |
| `--accent` | `#007DB8` | ECMWF Cerulean — links, venue tag borders, active states |
| `--accent-strong` | `#0B2E59` | ECMWF Forecast Navy — link hover and high-emphasis accents |

### Dark Mode — *Synoptic Slate*

| Token | Hex | Role |
|---|---|---|
| `--bg` | `#1E2328` | Primary charcoal-slate page canvas |
| `--bg-subtle` | `#262C33` | Subtle slate surface (BibTeX drawer only) |
| `--ink` | `#D6DCE2` | Primary body copy |
| `--ink-strong` | `#FFFFFF` | Headings, paper titles, active emphasis |
| `--ink-muted` | `#8B949E` | Dates, affiliations, secondary metadata |
| `--rule` | `#363E47` | `1px` table row and item dividers |
| `--rule-strong` | `#525C68` | `1px` section header rules and rectangular button outlines |
| `--accent` | `#4DA6DE` | Synoptic Steel-Cerulean — readable link accent on dark slate |
| `--accent-strong` | `#82C4EE` | Link hover and high-emphasis accents |

### Usage Rules
- Only `--bg-subtle` may be used as a secondary background surface, and **strictly** for inline BibTeX `<pre>` drawers (and optional print/code blocks).
- Never combine multiple accent hues inside the same theme. Links, active nav markers, and venue tags all share `--accent` / `--accent-strong`.
- Maintain WCAG AA contrast across both modes for all body copy, muted dates, and accented links.

---

## 4. Typography System

Two typefaces from the IBM Plex family provide a technical yet crisp editorial voice:

- **Primary Sans (`IBM Plex Sans`):** Weights `300`, `400`, `500`, `600`.
- **Technical Monospace (`IBM Plex Mono`):** Weights `400`, `500`. Strictly reserved for tabular dates, venue tags, action buttons, and BibTeX drawers.

| Element | Font Family | Size | Weight | Line Height | Tracking / Case |
|---|---|---|---|---|---|
| Site Title (`h1`) | `IBM Plex Sans` | `1.65rem` (`26.4px`) | `300` | `1.15` | `-0.01em` |
| Section Heading (`h2`) | `IBM Plex Sans` | `0.8125rem` (`13px`) | `600` | `1.2` | `+0.08em`, `uppercase`, `1px solid var(--rule-strong)` bottom border |
| Body Copy (`p`, `td`) | `IBM Plex Sans` | `0.9375rem` (`15px`) | `400` | `1.6` | Normal |
| Paper / Role Title | `IBM Plex Sans` | `0.9375rem` (`15px`) | `600` | `1.45` | Normal |
| Dates & Timeline Labels | `IBM Plex Mono` | `0.8125rem` (`13px`) | `400` | `1.55` | `font-variant-numeric: tabular-nums` |
| Venue Tags & Action Buttons | `IBM Plex Mono` | `0.72rem` (`11.5px`) | `500` | `1.2` | `+0.03em` |
| BibTeX Code Drawer | `IBM Plex Mono` | `0.74rem` (`11.8px`) | `400` | `1.5` | Normal |

---

## 5. Geometry, Layout Grid & Components

### Geometry
- **Global rule:** `border-radius: 0` on all buttons, venue tags, code drawers, tables, dividers, and theme toggles.
- **Sole exception:** `.profile-photo` uses `border-radius: 50%` (`144px × 144px`, `object-fit: cover`, `1px solid var(--rule)` border). No other element on the site is rounded.

### Layout Grid
- **Outer container (`.site-wrapper`):** `max-width: 980px`, centred (`margin: 0 auto`), padding `3.5rem 2rem 4rem`.
- **Desktop grid (`> 860px`):** Two columns — `240px` sticky left sidebar (`position: sticky; top: 3.5rem`) + `4.5rem` column gap + `minmax(0, 1fr)` main reading column.
- **Tablet / Mobile collapse (`<= 860px`):** Single column (`grid-template-columns: 1fr`), static sidebar separated from main content by a `1px solid var(--rule-strong)` bottom rule. Below `560px`, date/venue columns stack cleanly above each item.

### Core Components
1. **Sidebar (`.sidebar`):**
   - Circular portrait (`144px × 144px`).
   - Light (`300`) `h1` name + concise muted subtitle (`PhD Researcher · AI & Hydrology` / `University of Reading & ECMWF`).
   - Vertical in-page section nav (`About`, `Updates`, `Publications`, `Experience`) bounded by `1px solid var(--rule)` top and bottom hairlines.
   - Plain vertical contact links (`Email`, `Google Scholar`, `GitHub`, `LinkedIn`, `Bluesky`, `ORCID`, `Download CV`) — clean text links without icons.
   - Flat `1px solid` monospace `#theme-toggle` button (`Dark theme` / `Light theme`).
2. **Hairline Tables (`.updates-table`, `.timeline-table`):**
   - `width: 100%; border-collapse: collapse`.
   - Fixed-width monospace date column (`7.25rem` for Updates, `8.5rem` for Experience) on the left; content cell on the right.
   - Every row separated strictly by `border-bottom: 1px solid var(--rule)`.
   - Updates default to the most recent 10 entries, toggled by a flat `1px solid` rectangular button (`Show all 20 updates` / `Show fewer updates`).
3. **Publication Rows (`.pub-list`):**
   - Two-column row grid (`5.5rem` left metadata column + `minmax(0, 1fr)` details column) separated by `border-bottom: 1px solid var(--rule)`.
   - Left column holds a sharp `0px`-radius `1px solid var(--accent)` `.venue-tag` (`arXiv`, `HESSD`, `ESSOAr`, `AIES`, `ECMWF`, `EGU`) and monospace year.
   - Right column holds bold title, author list (self-author underlined in `--accent`), italic venue string, flat `1px solid` rectangular outline buttons (`Paper`, `Preprint`, `arXiv`, `PDF`, `Code`, `BibTeX`), and an inline toggleable `.bibtex-drawer` with a sharp `Copy` control.
4. **Links & Interactive States:**
   - Prose links use `--accent` with a subtle `1px solid transparent` bottom border that turns `currentColor` (`--accent-strong`) on hover.
   - Rectangular buttons invert or shift border and text colour to `--accent` on hover—never changing scale, shadow, or vertical offset.
