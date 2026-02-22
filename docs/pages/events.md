![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Events Page (Event Conference 2026)

Full breakdown of the Event Conference 2026 page, including separate branding and nav. See [Design System](../design-system.md), [Navbar](../components/navbar.md#events-nav), [Cards](../components/cards.md), [Forms](../components/forms.md#registration-form).

---

## Separate Branding and Nav

- **Branding:** This page can use event-specific branding: "Event Conference 2026" or "The Future of Success — Conference" in nav and hero.
- **Nav:** [Events nav variant](../components/navbar.md#events-nav): event name as logo/label, 4 links (e.g. Schedule, Speakers, Register, About), plus search. Different from main site nav (6 links, Get Started, Log In).

---

## Hero

- **Background:** `primary`; `py-20`–`py-32`, `px-6`.
- **Layout:** Two columns `lg:grid-cols-2`, `gap-16`, `items-center`, `max-w-7xl mx-auto`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H1 | e.g. "Welcome to the Event Conference" or "Event Conference 2026". |
| Subtitle | One line | e.g. "Join us for 'The Future of Success' where industry leaders share insights on innovation."; `text-xl`, `text-slate-800/80`. |
| CTAs | Two buttons | **Primary:** "Register Now" — filled black, icon arrow. **Secondary:** "View Schedule" — outlined (border-2 border-slate-900). |
| Image | Right column | Aspect video or 16:9, `rounded-xl`, `shadow-2xl`, optional border; conference imagery. |

---

## Featured Speakers

- **Section background:** `light-gray` or white; `py-24 px-6`.
- **Layout:** 2-column cards; `grid md:grid-cols-2`, `gap-12`, `max-w-4xl mx-auto` (or full width with more speakers).

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Featured Speakers"; centered, `mb-16`. |
| Speaker cards | 2 (or more) | [Speaker card](../components/cards.md#speaker-card): photo (round, large), name (H3), title/role (accent e.g. "Keynote Speaker", "Industry Expert"), short description. Optional role badge. |

> **Layout note:** Photo `w-48 h-48` rounded-full, border e.g. `border-8 border-primary/20`; card `bg-white` `p-8` `rounded-xl` `shadow-sm`.

---

## Conference Schedule

- **Section background:** Alternate (e.g. white or pastel-gray).
- **Layout:** 3-column time cards or single column with time blocks; `grid-cols-1 md:grid-cols-3`, `gap-6`–`gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Conference Schedule" or "Schedule". |
| Time cards | Per slot | Time (e.g. "9:00 AM"), session title, speaker or track, optional location; card style: `rounded-xl`, `border`, `p-6`. |
| Columns | Optional | "Day 1", "Day 2", "Day 3" or "Morning", "Afternoon", "Evening". |

---

## Registration Form Section

- **Section background:** Contrast (e.g. pastel or light-gray); `py-24 px-6`.
- **Layout:** Centered form container; `max-w-xl` or `max-w-2xl` mx-auto.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "Register" or "Register for Event Conference 2026". |
| Form | [Registration form](../components/forms.md#registration-form) | Name, email, conference type toggle (e.g. Full pass / Day pass), submit button. Optional: consent checkbox, dietary/access needs. |

> **Intent:** Clear, minimal fields; type toggle (pills or radio) for pass type; submit uses primary or black button.

---

## Page Structure Summary

| Section | Background | Layout |
|---------|------------|--------|
| Nav | Events variant | Event branding, 4 links, search |
| Hero | primary | 2-col: copy + image |
| Featured Speakers | light-gray | 2-col speaker cards |
| Conference Schedule | white / pastel | 3-col time cards |
| Registration form | contrast | Centered form |
| Footer | background-dark | Standard or event footer |

Use [Forms — Registration form](../components/forms.md#registration-form) for field specs and validation states.
