---
version: alpha
name: 9mak
description: Personal site for a cloud engineer who snowboards, camps, plays guitar, and reads too many books.

colors:
  primary: "#1E2420"
  surface: "#F5F0E8"
  surface-alt: "#FDFAF5"
  accent-home: "#C4884F"
  accent-log: "#4A6B5A"
  accent-work: "#3D5A73"
  accent-play: "#8B4040"
  accent-now: "#7A736A"
  muted: "#9A9088"
  on-surface: "#2A2A2A"
  on-primary: "#F5F0E8"
  border: "#DDD8CF"

typography:
  display:
    fontFamily: Cormorant Garamond
    fontSize: 4rem
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: Cormorant Garamond
    fontSize: 3rem
    fontWeight: 600
    lineHeight: 1.15
  h2:
    fontFamily: Cormorant Garamond
    fontSize: 2rem
    fontWeight: 500
    lineHeight: 1.2
  h3:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.08em
  body-lg:
    fontFamily: Inter
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.75
  body-md:
    fontFamily: Inter
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: Inter
    fontSize: 0.75rem
    fontWeight: 500
    letterSpacing: 0.1em
  code:
    fontFamily: JetBrains Mono
    fontSize: 0.875rem
    lineHeight: 1.6

rounded:
  sm: 2px
  md: 4px
  lg: 8px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  2xl: 96px

components:
  nav-link:
    textColor: "{colors.muted}"
    typography: "{typography.label}"
  nav-link-active:
    textColor: "{colors.primary}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
  card:
    backgroundColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: 24px
---

## Overview

"The Field Notes" — a personal site that feels like a well-worn notebook belonging to someone who thinks deeply and lives broadly. Equal parts engineer's logbook and traveler's journal.

The design must feel like a place to linger. Not a resume. Not a portfolio pitch. A space where a visitor feels they're getting to know a real person — one who writes about ServiceNow in the morning and goes snowboarding in the afternoon.

## Philosophy

- **Warmth over precision**: Every design decision should make the page feel inhabitable, not impressive.
- **Ink on paper**: The aesthetic is analog-first. Cream, black, copper. No electric blues, no neon.
- **Quiet confidence**: No flashy animations. Motion is slow, purposeful — like turning a page.
- **System, not theme**: Colors shift subtly per section, but the typographic DNA is always the same.

## Colors

The palette is built around the feeling of a well-used notebook sitting on a wooden desk, lit by warm afternoon light.

- **Primary (#1E2420):** Deep ink — fountain pen on cream paper. Used for headings, nav, primary UI.
- **Surface (#F5F0E8):** Aged paper — the site's ground. Warmer than white, never clinical.
- **Surface-alt (#FDFAF5):** Lighter variant for cards and elevated elements.
- **Accent per section:** Each page section carries its own accent color, all drawn from nature and materials:
  - Home: Copper/amber `#C4884F` — campfire, warmth, arrival
  - Log: Forest `#4A6B5A` — reading in a cabin, moss on stone
  - Work: Slate blue `#3D5A73` — deep focus, desk lamp, sky before rain
  - Play: Rust `#8B4040` — workshop, experiment, worn brick
  - Now: Warm grey `#7A736A` — today's page, pencil marks

## Typography

Two personalities living in harmony:

- **Cormorant Garamond** for all display and heading text. Literary, unhurried, slightly formal in the best way. Suggests a person who reads physical books.
- **Inter** for all body, UI, and navigation. Clean and neutral — lets the reader focus on content.
- **JetBrains Mono** strictly for code blocks. Never decorative.

All font sizes are fluid. No element should feel cramped. Line heights are generous.

## Texture & Motion

- Subtle paper grain texture overlay on the background (low opacity, SVG noise or CSS)
- Transitions: 300ms ease, opacity + translateY(8px) — like a page settling
- No parallax. No scroll-jacking. Navigation should be predictable.
- Hover states: accent color underline on links, not background fills

## Page Differentiation

Each route carries its own accent color as a CSS custom property `--accent`. Layout and typography remain identical. The accent appears in: link underlines, active nav indicators, section rule lines, and subtle left-border accents on cards. The shift should feel like a room changing light, not a different house.
