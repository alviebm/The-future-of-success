![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# About Us Page

Full section breakdown for the About Us page. See [Design System](../design-system.md) and [Navbar](../components/navbar.md), [Footer](../components/footer.md).

---

## Hero (Full-Width Image + Dark Overlay)

- **Layout:** Full viewport width, fixed height (e.g. `h-[80vh]`), `flex items-center justify-center`, content centered.
- **Background:** Full-bleed image via `bg-cover` `bg-center`; optional `scale-105` for zoom effect.
- **Overlay:** Dark overlay for readability: `bg-slate-900/40` or similar, `z-10` above image.
- **Content:** Centered text block, `z-20`, `max-w-4xl`, `px-6`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Pill label | Optional | "About Us" — `rounded-full`, `bg-white/20` `backdrop-blur-sm`, `text-white` `text-xs` `font-bold` `uppercase` `tracking-widest`. |
| Heading | H1 | e.g. "Our Mission"; `text-5xl`–`text-7xl`, `font-black`, `text-white`. |
| Subtitle | One line | e.g. "Redefining success through sustainability and personal growth."; `text-xl`, `text-white/90`, `font-light`. |

> **Intent:** High-impact, editorial hero; overlay ensures contrast for accessibility.

---

## Vision / Main Content Section

- **Background:** `bg-white` or `dark:bg-background-dark`.
- **Layout:** Two columns (`md:grid-cols-2`), `gap-20`, `py-24 px-6`, `max-w-7xl mx-auto`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H2 | e.g. "A Vision for the New Paradigm"; accent word in `text-primary`. |
| Body | Paragraph(s) | `text-lg`, `text-slate-600` / `dark:text-slate-400`, `leading-relaxed`. |
| Feature blocks | 2 small cards | e.g. "Innovation", "Sustainability"; icon (Material Symbol), H3, short description. Style: `p-6` `rounded-xl` `border` `bg-slate-50/50` or `dark:bg-slate-900/50`. |
| Image | Right column | Single image, `rounded-xl`, `h-[500px]` or aspect-based, `object-cover`, `shadow-2xl`. |

---

## Latest News

- **Section background:** Alternate (e.g. `pastel-gray` or `light-gray`).
- **Layout:** 2-column cards layout; `grid grid-cols-1 md:grid-cols-2`, `gap-8`, section padding.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Latest News". |
| Cards | 2 cards | Each: [Blog/news card](../components/cards.md#blognews-card) — thumbnail, title, subtitle, date, optional author. Can link to full article. |

> **Layout note:** Cards may be large (e.g. image top or left); keep parity with [cards.md](../components/cards.md) blog/news variant.

---

## Our Blog

- **Section background:** Same or next alternating (e.g. white).
- **Layout:** Social-style post cards in a grid (e.g. `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`), `gap-6`–`gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Our Blog". |
| Post cards | Multiple | [Social post card](../components/cards.md#social-post-card): avatar, name, date, image, caption, tags. Or simplified: image, title, excerpt, date, link. |

---

## What Our Clients Say

- **Section background:** Contrast (e.g. `background-dark` or `pastel-cream`).
- **Layout:** Testimonial strip or grid; 1–3 visible testimonials, optional carousel.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "What Our Clients Say". |
| Testimonial cards | Per quote | [Testimonial card](../components/cards.md#testimonial-card): avatar, name, star rating (e.g. 5), quote text. |

> **Layout note:** Use testimonial card specs; consistent padding and shadow; optional attribution (role, company).

---

## Page Structure Summary

| Section | Background | Layout |
|---------|------------|--------|
| Hero | Image + dark overlay | Full-width, centered text |
| Vision / Main | white / dark | 2-col: copy + feature blocks \| image |
| Latest News | pastel-gray / light-gray | 2-col cards |
| Our Blog | white | Grid of social-style post cards |
| What Our Clients Say | dark or pastel | Testimonial cards |
| Footer | background-dark | Standard footer |

Sections alternate background per [Design System](../design-system.md#alternating-section-background-pattern) alternating section rule.
