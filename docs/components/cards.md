![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Cards

Documentation for all card types used across The Future of Success. See [Design System](../design-system.md) for colors, radius, and shadows.

---

## Resource Card

Used for Explore Opportunities, tool listings, and document previews.

### Structure

- **Image:** Top; full-width, aspect ratio e.g. 16:9 or 4:3; `rounded-t-xl` or image container rounded.
- **Body:** Below image; padding `p-6` or `p-8`.
- **Label:** Optional pill or small text above title; `text-xs` `font-bold` `uppercase` or tag style.
- **Title:** Bold (H3 or `font-bold`); one line preferred.
- **Description:** 1–3 lines; `text-slate-500` / `dark:text-slate-400`, `leading-relaxed`.
- **CTA:** Optional "Learn more", "Try Now", or link at bottom.

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-6`–`p-8` |
| Border radius | `rounded-xl` (card); image can match top corners |
| Shadow | `shadow-sm` default; `hover:shadow-lg` or `hover:shadow-xl` |
| Border | Optional `border border-slate-100` `dark:border-slate-700` |
| Background | `bg-white` `dark:bg-slate-800` |

### Hover State

- Slight shadow increase; optional scale or border color change; CTA may change color (e.g. `text-primary` to `text-blue-600`).

---

## Blog/News Card

Used for Latest News, Our Blog, Latest Blogs and News (thumbnail-left layout).

### Structure

- **Thumbnail:** Left side; fixed width or aspect ratio (e.g. square or 4:3); `rounded-l-xl` or rounded container.
- **Body:** Right of thumbnail; padding `p-6`.
- **Title:** H3 or bold; 1–2 lines.
- **Subtitle:** Short excerpt or summary; `text-sm` or `text-base`, muted.
- **Meta:** Author, date; `text-xs` or `text-sm`, `text-slate-500`.
- **Tags:** Optional pills at bottom; `rounded-full`, `text-xs`.

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-6` |
| Shadow | `shadow-sm`; hover `shadow-md` or `shadow-lg` |
| Border radius | `rounded-xl` |
| Overall | Horizontal flex or grid; thumbnail + content side by side |

### Hover State

- Shadow increase; optional whole-card link with underline on title.

---

## Social Post Card

Used for "Our Blog" posts, "What Our Donors Say", and social-style feeds.

### Structure

- **Header:** Avatar (small circle), name, date; left-aligned row.
- **Image:** Full-width below header; aspect ratio e.g. 16:9 or 4:3; `rounded-xl` or `rounded-b-xl`.
- **Caption:** Body text below image; 1–4 lines.
- **Tags:** Pills at bottom; same as blog tags.

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-6` (body); image full width within card |
| Shadow | `shadow-sm`; hover `shadow-lg` |
| Border radius | `rounded-xl` |
| Avatar | e.g. `w-10 h-10` `rounded-full` `object-cover` |

### Hover State

- Shadow increase; optional border or scale.

---

## Testimonial Card

Used for "What Our Clients Say", "What Students Say", "What Our Users Say".

### Structure

- **Avatar:** Top or left; circle; optional border.
- **Name:** Bold; below or beside avatar.
- **Star rating:** 5 stars (or N/A); small icons or text.
- **Quote:** Main content; `text-lg` or `text-base`, optional italic or quote marks.

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-8` or `p-10` |
| Shadow | `shadow-sm`; optional `shadow-lg` on hover |
| Border radius | `rounded-xl` |
| Background | `bg-white` or `dark:bg-slate-800`; optional border |

### Hover State

- Subtle shadow or border change; no strong motion to keep focus on quote.

---

## Speaker Card

Used for Event Conference — Featured Speakers.

### Structure

- **Photo:** Large circle (e.g. `w-48 h-48`); center or top; `rounded-full`, optional `border-8 border-primary/20`.
- **Name:** H3; centered or left.
- **Title / role:** Accent color (e.g. "Keynote Speaker", "Industry Expert"); `font-semibold`.
- **Description:** Short bio; 1–3 lines; muted.
- **Role badge:** Optional pill or label (e.g. "Keynote", "Panelist").

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-8` |
| Shadow | `shadow-sm`; `border border-slate-100` |
| Border radius | `rounded-xl` |
| Photo size | `w-48 h-48` `rounded-full` `overflow-hidden` |

### Hover State

- Optional shadow increase; card remains readable and professional.

---

## Product Card

Used for Career page — "Explore Our Resources" (Resume Builder, First Job Guide, Career Paths).

### Structure

- **Image or icon:** Top or left; icon in colored circle (e.g. cream/amber) or product image.
- **Title:** H3; e.g. "Resume Builder", "First Job Guide".
- **Description:** 1–2 lines; muted.
- **Price:** Display "Free" or amount; bold or accent.
- **CTA:** "Get Building", "Read Guide", "Explore Paths" with arrow icon.

### Layout Specs

| Token | Value |
|-------|--------|
| Padding | `p-10` |
| Shadow | `shadow-sm`; `hover:shadow-xl` `transition-all duration-300` |
| Border | `border border-amber-50` (or neutral) |
| Border radius | `rounded-xl` |
| Icon container | `size-16` or similar, `rounded-full`, e.g. `bg-cream`, icon `text-amber-600` |

### Hover State

- `hover:shadow-xl`; icon scale `group-hover:scale-110`; CTA arrow or gap animation (`group-hover:gap-2`).

---

## Summary Table

| Card type | Primary use | Key layout |
|-----------|-------------|------------|
| Resource | Opportunities, tools, docs | Image top, label, title, description |
| Blog/News | News, blog lists | Thumbnail left, title, subtitle, author, tags |
| Social post | Blog feed, donor quotes | Avatar, name, date, image, caption, tags |
| Testimonial | Clients, students, users | Avatar, name, stars, quote |
| Speaker | Events — speakers | Photo, name, title, description, badge |
| Product | Career resources | Image/icon, title, description, price, CTA |

All cards use design tokens from [Design System](../design-system.md) (radius `rounded-xl`, shadows, spacing). Use semantic HTML (e.g. article, heading levels) and ensure clickable cards or CTAs have clear focus states.
