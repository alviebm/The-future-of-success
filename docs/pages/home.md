![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Home Page

Section-by-section breakdown of the Home page for The Future of Success. See [Design System](../design-system.md) for tokens.

---

## Hero Section

- **Background:** `primary/30` (light); `primary/10` (dark mode).
- **Layout:** Two-column grid on large screens (`lg:grid-cols-2`), stacked on small; `max-w-7xl`, `gap-12`, vertical padding `py-20`–`py-32`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | Main hero headline | H1, e.g. "Unlock Your Future Potential" with line break; accent phrase (e.g. "Future Potential") in `text-blue-600` or `text-primary`. |
| Subtitle | Supporting line | Single paragraph, `text-lg`–`text-xl`, `text-slate-700` / `dark:text-slate-300`, `max-w-xl`. |
| CTAs | Primary + secondary | **Primary:** "Join Now" — filled primary button, icon (arrow_forward), pill. **Secondary:** "Learn More" — outlined, link to About. |
| Pill tags | Optional labels | Small pills above or below CTAs (e.g. "For students", "Free to start"); `rounded-full`, `text-xs` `font-bold` `uppercase`. |
| Image | Hero visual | Aspect square or 4:3, `rounded-xl`, `shadow-2xl`; single image or illustration. |
| Stat card | Overlay card | Optional: e.g. "10k+ Students / Successfully placed in 2024"; absolute position, white/dark panel, icon (e.g. trending_up), `rounded-xl`, `shadow-xl`. |

> **Intent:** Hero establishes trust and action; primary CTA drives signup, secondary drives discovery.

---

## Explore Opportunities

- **Section background:** Contrast with hero (e.g. white or `background-light`).
- **Layout:** 3-column card grid (`grid-cols-1 md:grid-cols-3`), `gap-8`, section padding `py-24 px-6`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | e.g. "Explore Opportunities"; centered or left-aligned. |
| Cards | 3 cards | Each: [Resource card](../components/cards.md#resource-card) — image on top, label, bold title, short description, optional CTA link. |
| Card content | Per card | Label (pill or text), title (H3), body copy (1–2 lines), "Learn more" or similar link. |

> **Layout note:** Equal-height cards; image aspect ratio consistent (e.g. 16:9 or 4:3). Use resource card specs from [cards.md](../components/cards.md).

---

## Career Advice

- **Section background:** Alternate again (e.g. `pastel-gray` or `cream`).
- **Layout:** 2x2 card grid (`grid-cols-1 md:grid-cols-2`), `gap-8`, same section padding.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | e.g. "Career Advice" or "Guided Career Advice". |
| Cards | 4 cards (2x2) | Blog or advice cards: thumbnail left, title, subtitle, optional author/date, tags. See [Blog/news card](../components/cards.md#blognews-card). |
| Card content | Per card | Thumbnail, title, short excerpt, meta (author, date), optional tag pills. |

> **Layout note:** Cards can be horizontal (thumbnail left) for readability; ensure touch/click target for whole card or explicit CTA.

---

## Helpful Resources

- **Section background:** Contrast (e.g. `background-dark` with light text, or light with dark text).
- **Layout:** Icon grid — multiple items with icon + title + short description; grid `grid-cols-2 md:grid-cols-3` or similar, `gap-6`–`gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | e.g. "Helpful Resources"; light text if on dark background. |
| Items | Icon + text | Each: icon (Material Symbol or custom), title (H3 or strong), 1-line description. Optional link. |
| Icons | Themed | e.g. terminal, analytics, psychology; use colored circles (`bg-blue-50`, `bg-purple-50`, etc.) per [Design System](../design-system.md). |

> **Layout note:** Icon grid is scannable; keep descriptions to one line. Optional "View all resources" link to [Resources](resources.md) page.

---

## Founder / About Teaser (Optional)

If present on Home:

- **Background:** `background-dark`, text white/slate-300.
- **Layout:** Two columns: image (e.g. 4:5 aspect) and copy block; optional decorative blob (`pastel-pink`).
- **Content:** Pill label "Meet the Founder", name (H2), role (accent color), short bio, CTA "Follow [Name]'s Journey".

---

## Page Structure Summary

| Section | Background (example) | Layout |
|---------|----------------------|--------|
| Hero | primary/30 | 2-col: copy + image |
| Explore Opportunities | white / background-light | 3-col cards |
| Career Advice | pastel-gray / cream | 2x2 cards |
| Helpful Resources | dark or light | Icon grid |
| Founder teaser (optional) | background-dark | 2-col image + copy |
| Footer | background-dark | Standard [Footer](../components/footer.md) |

All sections use consistent vertical rhythm (`py-20`–`py-24`) and horizontal container `px-6` with `max-w-7xl` where applicable.
