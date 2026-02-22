![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Forms

Documentation for all form patterns used across The Future of Success. See [Design System](../design-system.md) for colors and [Cards](cards.md) for surrounding layout.

---

## Donation Form

Used on the [Donation](../pages/donation.md) page.

### Fields

| Field | Type | Placeholder / label | Notes |
|-------|------|----------------------|--------|
| Amount | Radio / pill toggles | Preset: $10, $25, $50, Custom | Required; selected state: `border-primary` `bg-primary/10` |
| Card number | Text (masked) | "Card Number" | Required; full width |
| Expiry | Text | "MM/YY" | Required; half width in grid |
| CVV | Text (masked) | "CVV" | Required; half width in grid |
| Name / Email | Optional | Per product | If present, use standard input style |

### Amount Toggle Pills

- **Layout:** `grid grid-cols-2 md:grid-cols-4 gap-4`; each option is a label wrapping a hidden radio and a visible div.
- **Style:** `py-4` `text-center` `rounded-full` `border-2` `border-slate-100`; `peer-checked:border-primary` `peer-checked:bg-primary/10`; hover `group-hover:border-primary/50`.
- **Custom:** One pill is "Custom"; when selected, optional number input can appear.

### Payment Block

- **Container:** `p-8` `bg-donor-gray` `rounded-xl`; optional "Secure Payment" label with lock icon (`text-xs font-bold uppercase tracking-widest text-slate-500`).
- **Inputs:** `w-full` `px-6` `py-4` `rounded-full` `border-slate-200` `focus:ring-primary` `focus:border-primary` `bg-white`.
- **Grid:** Card number full width; MM/YY and CVV in `grid-cols-2 gap-4`.

### Buttons

- **Primary:** "Complete Donation" — full width, `bg-primary` `text-slate-900` `py-5` `rounded-full` `font-black` `text-xl`, `hover:opacity-90`, `shadow-lg`.
- **Cancel:** Optional "Cancel" or back link; secondary or text style.

### Validation States

- **Error:** Red border or ring; error message below field; do not rely on color alone (icon or text).
- **Focus:** `focus:ring-primary` `focus:border-primary`.
- **Disabled:** Reduce opacity; `pointer-events-none` on submit until valid.

---

## Registration Form

Used on the [Events](../pages/events.md) page for conference registration.

### Fields

| Field | Type | Placeholder / label | Notes |
|-------|------|----------------------|--------|
| Name | Text | "Full Name" or "Name" | Required |
| Email | Email | "Email" | Required |
| Conference type | Toggle / radio | e.g. "Full pass", "Day pass" | Required; pills or radio group |
| Submit | Button | "Register" or "Submit" | Primary or black |

### Input Styles

- Same as donation: `px-6` `py-4` `rounded-full` (or `rounded-xl`) `border-slate-200` `focus:ring-primary` `focus:border-primary` `bg-white`.
- Labels above or placeholder; ensure visible labels for accessibility.

### Conference Type Toggle

- Pills or radio buttons; selected state matches amount toggles (primary border and light background).
- Layout: horizontal `flex` or small grid.

### Button

- Single submit: "Register Now" or "Submit"; `bg-slate-900` `text-white` or `bg-primary` `text-slate-900`; `rounded-full` `font-bold`; full width on mobile optional.

### Validation States

- Same pattern as donation: error state, focus state, optional disabled submit until valid.

---

## Community Signup Form

Used in the [Join Our Community](footer.md#join-our-community-signup-block) block (e.g. on Donation page or above footer).

### Fields

| Field | Type | Placeholder / label | Notes |
|-------|------|----------------------|--------|
| Email | Email | "Email" | Required |
| Password | Password | "Password" | Optional (if account creation); can be optional for "newsletter only" |
| Submit | Button | "Sign up" or "Join" | Primary |

### Input Styles

- Consistent with other forms: rounded (full or xl), border, focus ring primary, white background.
- Inline layout: email + (optional) password + button in one row on desktop; stack on mobile.

### Button Behavior

- **Primary:** "Sign up"; `bg-primary` or filled black; `rounded-full`; loading state optional (disable + spinner).
- **Validation:** Inline or below-field errors; focus and disabled states as above.

---

## Shared Input Conventions

| Token | Value |
|-------|--------|
| Height (typical) | `py-4` (or py-3 for compact) |
| Horizontal padding | `px-6` |
| Border radius | `rounded-full` (pill) or `rounded-xl` |
| Border | `border` `border-slate-200`; focus `focus:border-primary` `focus:ring-2` `focus:ring-primary` |
| Background | `bg-white` (dark: `bg-slate-800`) |
| Error border | `border-red-500` or `ring-2 ring-red-500` |

> **Intent:** Forms are high-trust (donation, registration, signup); clear focus and error states and secure payment messaging support confidence and accessibility.
