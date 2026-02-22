![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Navbar

Documentation for both navbar variants used across The Future of Success. See [Design System](../design-system.md).

---

## Main Site Nav

Used on Home, About Us, Resources, Career, Donation (and optionally other main platform pages).

### Branding

- **Logo area:** Icon (e.g. `auto_awesome` in Material Symbols) inside a `primary` background, `p-2`, `rounded-lg`; plus text "The Future of Success", `text-xl font-bold tracking-tight`.
- **Link:** Wraps to `/` (home).

### Navigation Links (6 links)

| Order | Label | Route / target |
|-------|--------|-----------------|
| 1 | Resources | `/resources` |
| 2 | Career Tools | `/career-tools` |
| 3 | Conference | `/conference` |
| 4 | About | `/about` |
| (Donate as CTA, see below) | | |
| (Sign Up / Log In, see below) | | |

> **Note:** Exact count may be 4–6 links depending on product; "Donate" can be a link or a separate CTA button.

### Right-Action Buttons

- **Donate:** Link to `/donate`; style: `px-6 py-2`, `text-sm font-bold`, `bg-pastel-gray` (or outline), `rounded-full`, hover state.
- **Sign Up:** Primary CTA; `bg-primary`, `text-slate-900`, `rounded-full`, `font-bold`.
- **Log In:** Optional; text link or outline button. If only two actions: "Donate" + "Sign Up" (Sign Up can double as primary and Log In may be in dropdown).

### Props (conceptual)

| Prop | Type | Description |
|------|------|-------------|
| `variant` | `"main"` | Main site nav. |
| `activePath` | string | Current route for active state. |
| `showDonate` | boolean | Show Donate button (default true). |
| `showSignUp` | boolean | Show Sign Up (default true). |

### Responsive Behavior

- **Desktop:** Full horizontal layout; logo left, links center or left-of-actions, actions right.
- **Mobile:** Links hidden (`hidden md:flex`); optional hamburger menu; actions remain visible (Donate, Sign Up) or collapse into menu.
- **Height:** Fixed height e.g. `h-20`; sticky `sticky top-0 z-50`.

### Active State Rules

- **Active link:** Current route matches link href; apply distinct style: e.g. `font-semibold`, `text-primary`, or underline.
- **Inactive:** `text-sm font-medium`, hover `hover:text-primary transition-colors`.
- **Focus:** Visible focus ring for accessibility (e.g. `focus:ring-2 focus:ring-primary`).

### Container and Style

- **Background:** `bg-white/80` light, `dark:bg-background-dark/80` dark; `backdrop-blur-md`; `border-b border-slate-200` (dark: `border-slate-800`).
- **Container:** `max-w-7xl mx-auto px-6`, flex, `items-center justify-between`.

---

## Events Nav

Used on the Event Conference 2026 page ([Events](../pages/events.md)); separate branding and link set.

### Branding

- **Logo / title:** "Event Conference 2026" (or event name) as main label; optional small icon or event logo.
- **Link:** Can point to `/conference` or event landing.

### Navigation Links (4 links)

| Order | Label | Purpose |
|-------|--------|---------|
| 1 | Schedule | Anchor or route to schedule section |
| 2 | Speakers | Anchor or route to speakers section |
| 3 | Register | Anchor or route to registration form |
| 4 | About | Event about or main About |

### Search

- **Control:** Search input or icon button; placeholder e.g. "Search sessions" or "Search".
- **Position:** Right side, before or after main links; optional collapse on mobile.

### Right-Action Buttons

- Optional "Register" as primary CTA (if not in nav links).
- No "Donate" or "Sign Up" unless event page intentionally reuses main CTAs.

### Props (conceptual)

| Prop | Type | Description |
|------|------|-------------|
| `variant` | `"events"` | Events nav. |
| `eventName` | string | e.g. "Event Conference 2026". |
| `searchPlaceholder` | string | Placeholder for search input. |

### Responsive Behavior

- Same as main nav: links can collapse to hamburger on small screens; search may become icon-only.
- Styling can match main nav (sticky, blur, border) for consistency or use event-specific accent.

### Active State Rules

- Same pattern as main nav: active route/section gets highlighted (e.g. `text-primary` or `font-bold`).
