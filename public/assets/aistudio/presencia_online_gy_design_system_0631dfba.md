---
name: "Presencia Online GY"
description: "Clean, trustworthy, high-contrast SaaS landing page system for local small businesses in Georgetown, Guyana."
---

## Overview

**Presencia Online GY** is a friendly, approachable, and trustworthy digital service helping small business owners in Georgetown, Guyana—shops, salons, car washes, restaurants, and local trades—appear on Google Maps, launch a clear website, and receive customers directly via WhatsApp.

The visual language draws from modern, conversion-focused done-for-you SaaS landing pages: generous white space, crisp dark neutral typography, soft neutral gray card surfaces, and a single vibrant emerald-green accent inspired by WhatsApp for every primary action. Every element is designed for non-technical business owners on mobile phones first, scaling cleanly to desktop with zero visual clutter.

## Colors

The palette draws inspiration from the flag of Guyana—combining vibrant Guyana green, golden yellow, crisp red accents, and deep `#111111` neutral ink—balanced against generous white (`#FFFFFF`) and warm light-gray (`#F5F5F2`) backgrounds so the page feels modern, trustworthy, and approachable.

- **Primary (Guyana Green):** Deepened to `#00823C` (from `#009E49`) where paired with `#FFFFFF` text so primary buttons, section accents, and the final CTA banner meet WCAG AA contrast, with `#009E49` preserved in `guyana-green` for icons and accent markers.
- **Secondary (Golden Yellow):** `#FCD116` paired with `#111111` text for "Nuevo servicio" badges, the highlighted comparison column header, step numbers, and warm tint highlights (`#FEF7D6`).
- **Small Accent (Red):** `#CE1126` reserved strictly for small details such as thin divider accents, hover markers, and negative comparison icons.
- **Neutrals & Surfaces:** `#111111` for headings, body copy, and the footer; `#FFFFFF` and `#F5F5F2` for alternating sections.
- **WhatsApp Floating Action:** Classic accessible WhatsApp green (`#15803D`) with white icon.

```yaml
colors:
  guyana-green: "#009E49"
  whatsapp: "#15803D"
  on-whatsapp: "#FFFFFF"
  primary-container: "#006B31"
  on-primary-container: "#FFFFFF"
  secondary-tint: "#FEF7D6"
  on-secondary-tint: "#111111"
  light:
    primary: "#00823C"
    on-primary: "#FFFFFF"
    secondary: "#FCD116"
    on-secondary: "#111111"
    secondary-container: "#FCD116"
    on-secondary-container: "#111111"
    tertiary: "#CE1126"
    on-tertiary: "#FFFFFF"
    error: "#CE1126"
    on-error: "#FFFFFF"
    error-container: "#FDE8EA"
    on-error-container: "#8C0B1A"
    background: "#FFFFFF"
    on-background: "#111111"
    surface: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F5F2"
    surface-container: "#EBEBE6"
    surface-container-high: "#E0E0DA"
    on-surface: "#111111"
    on-surface-variant: "#444444"
    outline: "#6B6B66"
    outline-variant: "#DCDCD6"
    inverse-surface: "#111111"
    inverse-on-surface: "#FFFFFF"
    inverse-primary: "#FCD116"
  dark:
    primary: "#4ADE80"
    on-primary: "#003919"
    secondary: "#FCD116"
    on-secondary: "#111111"
    secondary-container: "#3D3200"
    on-secondary-container: "#FCD116"
    tertiary: "#FF8A93"
    on-tertiary: "#5F0010"
    error: "#FF8A93"
    on-error: "#5F0010"
    error-container: "#8C0B1A"
    on-error-container: "#FDE8EA"
    background: "#111111"
    on-background: "#F5F5F2"
    surface: "#111111"
    surface-container-lowest: "#0A0A0A"
    surface-container-low: "#1A1A18"
    surface-container: "#242421"
    surface-container-high: "#2E2E2B"
    on-surface: "#F5F5F2"
    on-surface-variant: "#C7C7C0"
    outline: "#8E8E87"
    outline-variant: "#3D3D38"
    inverse-surface: "#F5F5F2"
    inverse-on-surface: "#111111"
    inverse-primary: "#00823C"
```

## Typography

A single modern sans-serif family, **Plus Jakarta Sans**, carries the entire hierarchy with geometric clarity, open counters, and warm approachability in both Spanish and English. **Geist Mono** is reserved for tabular phone numbers and step numerals. Every display and headline level above `32px` defines a `-mobile` counterpart for phone viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 54px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-lg:
    fontFamily: "Geist Mono"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  mono-lg-mobile:
    fontFamily: "Geist Mono"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
```

## Layout & Spacing

The layout uses a **Mobile-First Fluid Grid** (`16px` horizontal page padding, single-column stack) that expands at desktop (`lg:`) into a **Fixed-Max-Width 12-Column Grid** (`max-w-6xl` / `1152px`, `24px`–`32px` gutters). Every section alternates cleanly between white (`light-surface`) and soft neutral gray (`light-surface-container-low`) with generous vertical breathing room (`48px`–`80px`). All interactive tap targets (buttons, toggles, links) maintain at least `44px` height on mobile.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 72px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering and subtle hairline outlines** rather than heavy drop shadows. Feature cards sit on `light-surface-container-low` or `light-surface` with `1px` `light-outline-variant` borders. Only the Google Maps business card mockup in the hero and the floating mobile WhatsApp button use a soft, diffused ambient shadow to lift them cleanly off the canvas.

## Shapes

Friendly, modern rounded geometry runs consistently across every container and control: `rounded-full` (`9999px`) for language pills and status badges, `rounded-md` (`12px`) for primary and secondary action buttons, and `rounded-xl` (`20px`) for service cards, comparison tables, and the Google Maps business card mockup.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, immediate, and understated. Button hover and press states respond within `120ms` using color and subtle opacity shifts; language toggle transitions happen instantaneously without layout shift. Nothing loops or bounces.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Friendly, plain-spoken, trustworthy, and practical. Speaks directly to small business owners ("tu negocio", "tus clientes") without marketing jargon or technical buzzwords.
- **Capitalisation:** Sentence case across all headings, cards, and buttons.
- **Bilingual parity:** Spanish (`es`) is the default language; switching to English (`en`) via the header toggle updates all headings, body copy, and CTAs cleanly without changing layout structure.
- **Button and action labels:** Clear action verbs naming the channel ("Escríbenos por WhatsApp", "Llamar · +592 746 6063", "Consultar por WhatsApp", "Abrir Facebook").
- **No invented proof:** Zero fabricated testimonials, ratings, client counts, prices, or turnaround promises.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
