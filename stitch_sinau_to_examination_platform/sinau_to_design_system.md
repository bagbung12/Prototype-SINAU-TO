---
name: "SINAU TO Design System"
description: "Clean, high-contrast academic SaaS design system for SINAU TO, an Indonesian online Try Out and examination platform."
---

## Overview

SINAU TO ("Persiapkan Dirimu, Raih Hasil Terbaik.") is a modern SaaS EdTech platform built for Indonesian SMP and SMA students and academic administrators. The interface is **calm, structured, and focused** — prioritizing legibility during long examination sessions, scannable analytics on dashboards, and zero visual clutter.

The visual language pairs crisp white surfaces (`#FFFFFF`) over a soft light-blue to pale-yellow gradient canvas (`#EAF2FF` → `#FEF7D6`) with authoritative Deep Blue (`#2563EB`) for primary actions and Indigo (`#6366F1`) for secondary highlights. Cards use generous rounded corners, hairline borders, and subtle elevation rather than heavy shadows or decorative gradients.

## Colors

The palette preserves the SINAU TO brand colors: Deep Blue (`#2563EB`) as primary, Indigo (`#6366F1`) as secondary brand accent (paired with `#494BD6` for accessible white-text buttons and `#E1E0FF` for soft indigo containers), over a calm, airy light-blue and pale-yellow page canvas (`#EAF2FF` → `#FEF7D6`) supporting crisp `#FFFFFF` content cards.

- **Primary (`#5278C9`):** Muted slate-cornflower blue used for primary CTAs ("Mulai Try Out", "Mulai Pengerjaan"), active navigation states, and key interactive controls (auth panels keep `#2563EB` `royal-blue` to match the illustrations).
- **Secondary / Indigo (`#696CB8` / `#7C80D8`):** Soft muted indigo used for secondary actions, academic badges, chart series, and "Tandai Ragu-ragu" review highlights.
- **Surfaces:** Calm, timeless 2-tone soft pastel gradient background (`bg-surface-soft`: soft blue `#E4EDF9` → `#F1F5FC` → warm cream `#F7F4E8`), paired with a clean soft-blue sidebar (`bg-sidebar-soft`: `#EAF1FB` → `#E1EBF8`), `#FFFFFF` elevated cards (`surface-container-lowest`), and `#EDF2FA` subtle wells (`surface-container-low`).
- **Semantic Status:** Softened state-only usage — Sage emerald (`#2E8B57`) for completed/correct answers, Warm amber (`#B87324`) for "Tandai Ragu-ragu" / upcoming schedules, and Soft crimson (`#C94A4A`) for countdown urgency / incorrect answers.

```yaml
colors:
  deep-blue: "#5278C9"
  indigo-brand: "#7C80D8"
  primary: "#5278C9"
  on-primary: "#FFFFFF"
  primary-container: "#E4ECFF"
  on-primary-container: "#102A63"
  primary-hover: "#3A64BC"
  secondary: "#6366B8"
  on-secondary: "#FFFFFF"
  secondary-container: "#EAE9FF"
  on-secondary-container: "#1E1B5E"
  surface: "#F1F6FF"
  on-surface: "#0F172A"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#EDF3FE"
  surface-container: "#E5EAF2"
  surface-container-high: "#D4DCE8"
  on-surface-variant: "#475569"
  outline: "#CBD5E1"
  outline-variant: "#E2E8F0"
  success: "#2E8B57"
  on-success: "#FFFFFF"
  success-container: "#E6F9EE"
  on-success-container: "#002109"
  warning: "#B56100"
  on-warning: "#060606"
  warning-container: "#FEF3C7"
  on-warning-container: "#2F1500"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FEE2E2"
  on-error-container: "#410002"
```

## Typography

**Plus Jakarta Sans** anchors all headings, dashboard KPIs, and card titles with geometric clarity. **Inter** handles body copy, examination questions, answer choices, and dense data tables for effortless reading over 90–120 minute sessions. **Source Code Pro** renders countdown timers, exam codes, and tabular numeric columns.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-lg:
    fontFamily: "Source Code Pro"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first **12-column Fluid Grid** inside a persistent `256px` left sidebar shell (`w-64`) on student and admin portals, with a distraction-free centered layout (`max-w-7xl`) for the Examination Interface. Mobile viewports (`< 1024px`) collapse the sidebar into a slide-over drawer and stack multi-column grids into single columns. Spacing follows a strict **4px/8px** scale.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Minimalist SaaS elevation relies on **tonal layering** and **1px hairline borders** (`outline-variant` `#E2E8F0`) rather than heavy drop shadows. Primary cards sit on `#FFFFFF` (`surface-container-lowest`) against the `#F8FAFC` (`surface`) canvas with subtle `shadow-sm` (`0 1px 2px rgba(15, 23, 42, 0.04)`). Interactive modals and confirmation dialogs use `shadow-xl` with a translucent backdrop scrim.

## Shapes

Clean, approachable SaaS geometry: `12px` (`md`) for cards, panels, and modals; `8px` (`DEFAULT`) for buttons, inputs, and table rows; `6px` (`sm`) for question navigator tiles; and `9999px` (`full`) for status pills and avatars.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, fast, and purposeful — never decorative or distracting during exams. Hover and selection states respond in `150ms`; dialogs and drawers enter smoothly in `200ms`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Language:** Natural, clear Indonesian tailored to SMP/SMA students and school/EdTech administrators.
- **Tone:** Encouraging, academic, and trustworthy — never overly slangy or cartoonish.
- **Labels & CTAs:** Action-oriented Indonesian verbs ("Mulai Try Out", "Mulai Pengerjaan", "Tandai Ragu-ragu", "Kembali ke Dashboard", "Tambah Paket Try Out").
- **Numbers & Dates:** Indonesian locale formatting (`1.240 Peserta`, `84,5`, `24 Des 2026, 09.00 WIB`) with `tabular-nums` on all scores, timers, and table figures.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

## Do's and Don'ts

- **Do** keep every screen clean, high-contrast, and scannable with generous whitespace.
- **Do** use realistic Indonesian student names, school names (e.g., SMAN 3 Bandung, SMPN 1 Surabaya), and authentic UTBK-SNBT / TKA / PTS subjects.
- **Don't** use excessive gradients, neon glows, or playful cartoon illustrations.
- **Don't** use generic Tailwind color classes (`bg-blue-600`, `text-gray-500`) — always use design system tokens.
