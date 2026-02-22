![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Resources Page

Full section breakdown for the Resources page, including logged-in state with sidebar. See [Design System](../design-system.md), [Cards](../components/cards.md), [Forms](../components/forms.md).

---

## Left Sidebar Navigation (Logged-In State)

- **When shown:** When user is authenticated; optional collapse on small screens.
- **Position:** Fixed or sticky left; width e.g. `w-64` or `w-72`; background `bg-white` or `dark:bg-slate-800`, border right `border-slate-200`.
- **Content:** Vertical list of links (e.g. "Career Exploration", "CV Samples", "Tips", "My Saved"); optional icons; active state with `primary` or bold + border-left.

| Prop | Description |
|------|-------------|
| `loggedIn` | Boolean; when true, render sidebar and optionally adjust main content margin. |
| `activeSection` | String; id or key of current section for highlight. |
| Links | Array of `{ label, href, icon? }`. |

> **Responsive:** Sidebar hidden or drawer on mobile; main content full width when sidebar absent.

---

## Hero (With Filter Pills)

- **Background:** `pastel-pink` or `dark:bg-pink-950/20`; section `py-24 px-6`.
- **Layout:** Centered content, `max-w-7xl mx-auto`; optional full-width.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Pill label | Optional | e.g. "New Resources Added Daily"; icon + text, `rounded-full`, `bg-white/50` or `dark:bg-white/10`, `text-pink-600`. |
| Heading | H1 | e.g. "Empower Your Journey"; accent word (e.g. "Journey") in `text-pink-500`. |
| Subtitle | One line | `text-lg`–`text-xl`, `max-w-2xl`, centered. |
| Filter pills | Buttons or toggles | e.g. "All", "Career", "CV", "Tips"; `rounded-full`, toggle active state (filled vs outline). |
| CTAs | Optional | "Explore Directory", "View Roadmap"; primary filled + secondary outline. |

---

## Career Exploration Resources

- **Section background:** e.g. `pastel-gray` or `dark:bg-slate-900/40`.
- **Layout:** 2x2 feature list or card grid; `grid grid-cols-1 md:grid-cols-2`, `gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Career Exploration Resources". |
| Items | 4 feature cards | Icon (e.g. terminal, analytics, psychology), title (H3), description, "Try Now" or link. Style: `bg-white` `dark:bg-slate-800` `p-8` `rounded-xl` `shadow-sm` `border`; icon in colored circle. |

> **Layout note:** Same pattern as existing resource tool cards (AI Workspace Pro, SkillTracker, FocusFlow); see [Design System](../design-system.md).

---

## Cover Letter and CV Samples

- **Section background:** Alternate (e.g. white or cream).
- **Layout:** Document preview cards; grid of cards with thumbnail/preview, title, optional "Download" or "View".

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Cover Letter & CV Samples". |
| Cards | Document cards | Preview image or icon, title (e.g. "Software Engineer CV"), short label, CTA. Can use [Resource card](../components/cards.md#resource-card) with document-specific styling. |

---

## Essential Tips Section

- **Section background:** Contrast again (e.g. pastel or light-gray).
- **Layout:** List or accordion; single column or 2-col; `max-w-4xl` or full.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Essential Tips". |
| Tips | List items or cards | Numbered or titled tips; short paragraphs; optional expand/collapse. |

---

## What Students Say

- **Section background:** Dark or pastel for contrast.
- **Layout:** Testimonial cards; same as [About Us — What Our Clients Say](about-us.md#what-our-clients-say).

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "What Students Say". |
| Testimonials | Cards | [Testimonial card](../components/cards.md#testimonial-card): avatar, name, star rating, quote. |

---

## Page Structure Summary

| Section | Background | Layout |
|---------|------------|--------|
| Sidebar (if logged in) | white / slate-800 | Fixed/sticky left, nav links |
| Hero | pastel-pink | Centered, filter pills + CTAs |
| Career Exploration Resources | pastel-gray | 2x2 or 3-col feature cards |
| Cover Letter & CV Samples | white / cream | Grid of document previews |
| Essential Tips | pastel / light-gray | List or 2-col |
| What Students Say | dark / pastel | Testimonial cards |
| Footer | background-dark | Standard footer |

Main content area uses `pl-0` or `pl-64` (or equivalent) when sidebar is present; responsive breakpoint to collapse sidebar.
