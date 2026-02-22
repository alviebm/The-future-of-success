![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Design System

Reference for all visual tokens and patterns used across The Future of Success. Components and pages should align with these values; see [README](README.md) for doc index.

---

## Color Palette

### Section and Page Backgrounds

| Token | Hex | Usage |
|-------|-----|--------|
| `primary` | `#cde1fe` | Hero tints, CTAs, accents |
| `background-light` | `#f5f7f8` | Default page background (light) |
| `background-dark` | `#0f1723` | Dark sections, footer, dark mode |
| `pastel-pink` | `#fce4ec` | About/founder sections, Resources hero |
| `pastel-blue` | `#e3f2fd` | Alternate sections |
| `pastel-cream` | `#fff9f0` | Warm sections |
| `pastel-gray` | `#f0f2f5` | Neutral sections, donor form area |
| `cream` | `#fffbeb` | Career tools section |
| `warm-cream` | `#fdf8f1` | Warm alternate |
| `light-gray` | `#f5f5f5` | Events, neutral sections |
| `pink-soft` | `#ffe4e6` | Soft pink accents |
| `donor-gray` | `#f0f2f5` | Donation form container |

### Text Colors

| Token | Hex / Ref | Usage |
|-------|-----------|--------|
| Headings (light) | `#0f172a` (slate-900) | H1–H4 on light backgrounds |
| Headings (dark) | `#f8fafc` (white/slate-100) | Headings on dark sections |
| Body (light) | `#334155` (slate-700) | Primary body on light |
| Body (dark) | `#cbd5e1` (slate-300) | Body on dark |
| Muted | `#64748b` (slate-500) | Captions, labels |
| Accent | `#2563eb` (blue-600) or `primary` | Links, highlights |

### Buttons and Interactive

| Token | Hex / Ref | Usage |
|-------|-----------|--------|
| Primary button fill | `#cde1fe` (`primary`) | Main CTA background |
| Primary button text | `#0f172a` (slate-900) | Text on primary CTA |
| Black button | `#0f172a` (slate-900) | Donate Now, Get Started, Register |
| Black button hover | `#1e293b` (slate-800) | Hover state |
| Outline border | `#e2e8f0` (slate-200) light; `#334155` (slate-700) dark |
| Disabled | Reduced opacity (e.g. `opacity-50`), no pointer events |

> **Intent:** Primary blue is soft and approachable; black buttons are for high-commitment actions (donate, register). Outline buttons are secondary.

---

## Typography Scale

Font family: **Lexend** (variable 100–900). Used for both display and body.

| Element | Class / Size | Weight | Notes |
|---------|--------------|--------|--------|
| H1 | `text-5xl`–`text-7xl` (responsive) | `font-black` (900) | Hero titles, page titles |
| H2 | `text-4xl`–`text-5xl` | `font-bold` or `font-black` | Section headings |
| H3 | `text-xl`–`text-2xl` | `font-bold` | Card titles, subsection |
| H4 | `text-lg` | `font-bold` | Small headings |
| Body | `text-base` or `text-lg` | `font-normal` | Default body |
| Body large | `text-xl` | `font-medium` or `font-light` | Hero subtitles |
| Caption | `text-sm` | `font-normal` | Meta, descriptions |
| Tags / pills | `text-xs` | `font-bold` + `uppercase` + `tracking-widest` | Labels, badges |

Line height: `leading-tight` for headings, `leading-relaxed` for body.

---

## Button Variants

| Variant | Background | Border | Text | Use case |
|---------|------------|--------|------|----------|
| **Filled primary** | `primary` (#cde1fe) | none | slate-900 | Join Now, primary CTAs |
| **Filled black** | slate-900 | none | white | Donate, Get Started, Register |
| **Outlined** | transparent or white/80 | 1–2px slate-200 / slate-700 | slate-900 / white | Learn More, View Guide, secondary |
| **Glass / light** | white/50, backdrop-blur | border white/50 or slate | slate-900 | On primary/dark heroes |
| **Disabled** | gray, reduced opacity | — | muted | Disabled state |

Common padding: `px-6`–`px-10` and `py-2`–`py-5`. Border radius: `rounded-full` (pill). Hover: slight scale (`hover:scale-105`) or opacity/background change.

---

## Spacing Scale

Tailwind default scale; key values:

| Token | Value | Typical use |
|-------|--------|-------------|
| Section vertical | `py-20`–`py-32` | Hero and main sections |
| Section vertical (content) | `py-24` | Standard section padding |
| Container horizontal | `px-6` | Page/section sides |
| Max width | `max-w-7xl` (1280px) | Main content; `max-w-4xl` for narrow (e.g. donation) |
| Gap between elements | `gap-4`, `gap-6`, `gap-8`, `gap-12` | Flex/grid |
| Card internal | `p-6`–`p-10` | Card padding |

---

## Border Radius Tokens

| Token | Value | Usage |
|-------|--------|--------|
| `rounded` (DEFAULT) | `1rem` | Cards, inputs, panels |
| `rounded-lg` | `2rem` | Large cards, modals |
| `rounded-xl` | `3rem` | Hero images, feature blocks |
| `rounded-full` | `9999px` | Buttons, pills, avatars |

---

## Shadow Tokens

| Token | Usage |
|-------|--------|
| `shadow-sm` | Subtle cards, bordered panels |
| `shadow-lg` | Primary buttons, elevated cards |
| `shadow-xl` | Overlay cards, modals |
| `shadow-2xl` | Hero images, feature imagery |
| `shadow-primary/20` | Colored glow on primary CTA |

---

## Alternating Section Background Pattern

> **Rule:** Use alternating backgrounds between sections to create clear visual rhythm and hierarchy.

1. **Light start:** First section after nav often uses `primary/30`, `primary`, or `pastel-*` for hero impact.
2. **Alternate:** Follow with a contrasting background (e.g. `background-dark`, `pastel-gray`, `cream`, `light-gray`).
3. **Repeat:** Continue alternating (e.g. white/background-light, then pastel or dark) so no two adjacent sections share the same background.
4. **Footer:** Always `background-dark` with light text.

Example sequence: Hero (primary) → Dark (background-dark) → White/light → Pastel gray → Footer (background-dark).

---

## CSS Variable Names (Reference)

When implementing with CSS custom properties, align with Tailwind theme names:

- `--color-primary`
- `--color-background-light` / `--color-background-dark`
- `--color-pastel-pink`, `--color-pastel-blue`, `--color-pastel-cream`, `--color-pastel-gray`
- `--color-cream`, `--color-donor-gray`
- `--font-display`, `--font-sans` (Lexend)
- `--radius-default`, `--radius-lg`, `--radius-xl`, `--radius-full`

See [components](components/) docs for component-specific tokens.
