![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Career Page

Full section breakdown for the Career (Career Tools) page. See [Design System](../design-system.md), [Cards](../components/cards.md), [Navbar](../components/navbar.md).

---

## Dark Hero (Split Layout)

- **Background:** `primary` (full) so text sits on primary blue; can use dark variant with white text.
- **Layout:** Two columns `grid-cols-1 lg:grid-cols-2`, `gap-12`, `items-center`, `py-20`–`py-32`, `px-6`, `max-w-7xl mx-auto`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H1 | e.g. "Kickstart Your Career"; line break; second line in `text-white` or accent. |
| Subtitle | One line | `text-xl`, `text-slate-800` or white, `max-w-xl`, `font-medium`. |
| CTAs | Two buttons | **Primary:** "Get Started" — filled black (slate-900), white text, `rounded-full`. **Secondary:** "View Guide" — glass/outline (white/30, border white/50). |
| Image | Right column | Aspect 4:3 or 16:9, `rounded-xl`, `shadow-2xl`, single image. |

> **Intent:** Strong CTA focus; black button for main action, glass for secondary.

---

## User Profile Banner (Logged-In State)

- **When shown:** When user is authenticated; optional.
- **Position:** Below hero or below nav; full-width strip or contained in `max-w-7xl`.
- **Background:** Subtle (e.g. `pastel-gray` or `white` with border).

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Avatar | User image | Small circle, left. |
| Greeting / name | Text | e.g. "Welcome back, [Name]" or "Continue your journey". |
| Quick links | Optional | "My Resume", "Saved Jobs", "Applications". |

---

## Explore Our Resources

- **Section background:** e.g. `cream`; `py-24 px-6`.
- **Layout:** Product cards in grid; `grid-cols-1 md:grid-cols-3`, `gap-8`, `max-w-7xl mx-auto`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Explore Our Resources". |
| Product cards | 3 (or more) | [Product card](../components/cards.md#product-card): image or icon, title, short description, price (or "Free"), CTA. Example items: "Resume Builder", "First Job Guide", "Career Paths". |
| Card style | Consistent | `bg-white`, `p-10`, `rounded-xl`, `shadow-sm`, `hover:shadow-xl`, border e.g. `border-amber-50`; icon in cream/amber circle. |

---

## Latest Blogs and News

- **Section background:** Alternate (e.g. white or light-gray).
- **Layout:** Horizontal blog/news cards; grid `md:grid-cols-2` or `md:grid-cols-3`, `gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Latest Blogs and News". |
| Cards | Blog/news cards | [Blog/news card](../components/cards.md#blognews-card): thumbnail, title, subtitle, author/date, optional tags; link to article. |

---

## What Our Users Say

- **Section background:** Contrast (e.g. pastel or dark).
- **Layout:** Testimonial cards; same pattern as [About Us](about-us.md#what-our-clients-say) and [Resources](resources.md#what-students-say).

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "What Our Users Say". |
| Testimonials | Cards | [Testimonial card](../components/cards.md#testimonial-card): avatar, name, stars, quote. |

---

## Page Structure Summary

| Section | Background | Layout |
|---------|------------|--------|
| Hero | primary | 2-col: copy + image |
| User profile banner (if logged in) | pastel-gray / white | Full-width or contained strip |
| Explore Our Resources | cream | 3-col product cards |
| Latest Blogs and News | white / light-gray | Grid of blog cards |
| What Our Users Say | contrast | Testimonial cards |
| Footer | background-dark | Standard footer |

Product cards may show price (e.g. "Free" or amount); ensure [Product card](../components/cards.md#product-card) specs are used for layout and hover.
