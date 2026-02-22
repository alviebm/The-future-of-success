![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Donation Page

Full section breakdown for the Donation page. See [Design System](../design-system.md), [Forms](../components/forms.md#donation-form), [Footer](../components/footer.md#join-our-community-signup-block).

---

## Hero CTA

- **Background:** `primary`; `py-20`–`py-32`, `px-6`.
- **Layout:** Centered, single column; `max-w-4xl mx-auto text-center`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H1 | e.g. "Make a Difference Today"; `text-4xl`–`text-6xl`, `font-black`, `text-slate-900`. |
| Subtitle | One line | e.g. "Your contribution fuels the future of success for our entire community."; `text-lg`–`text-xl`, `text-slate-800`, `opacity-80`, `max-w-2xl mx-auto`. |
| CTAs | Two buttons | **Primary:** "Donate Now" — scroll to form or open form; filled black, `shadow-xl`. **Secondary:** "View Impact" — outline or ghost. |

---

## Featured Person Banner

- **Section background:** `white` or light; optional section between hero and form.
- **Layout:** Full-width or contained strip; image + short quote or name + role.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Image | Optional | Featured beneficiary or founder; small or medium. |
| Quote / name | Text | One-line quote or "Your donation supports [Name/Program]." |
| CTA | Optional | "Read their story" link. |

---

## Donation Form

- **Section background:** `bg-white`; `py-20 px-6`.
- **Layout:** Centered container; `max-w-3xl mx-auto`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H2 | e.g. "Choose Your Donation Amount". |
| Subtitle | One line | e.g. "Every dollar goes directly to supporting our community initiatives."; `text-slate-500`. |
| Amount toggles | Pills | [Donation form](../components/forms.md#donation-form): preset amounts (e.g. $10, $25, $50) + "Custom"; radio or pill buttons, `rounded-full`, selected state `border-primary` `bg-primary/10`. |
| Payment fields | Inputs | Card number, MM/YY, CVV; optional name and email; secure payment note (lock icon + "Secure Payment"). Container: `bg-donor-gray` `rounded-xl` `p-8`. |
| Actions | Buttons | "Complete Donation" — full-width, primary fill, bold. Optional "Cancel" or back link. |

> **Design note:** Use [Forms — Donation form](../components/forms.md#donation-form) for input styles, validation, and button behavior.

---

## What Our Donors Say

- **Section background:** Contrast (e.g. pastel-gray or cream).
- **Layout:** Social-style post cards; grid `md:grid-cols-2` or 3, `gap-8`.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Section heading | H2 | "What Our Donors Say". |
| Cards | Donor quotes | [Social post card](../components/cards.md#social-post-card) or simplified: avatar, name, short quote, optional amount or program. |

---

## Join Our Community Signup

- **Section background:** Same or next; before footer.
- **Layout:** Centered block; [Join Our Community signup block](../components/footer.md#join-our-community-signup-block): heading, short copy, email (and optional password) signup form, submit.

### Content and Props

| Element | Description | Props / content |
|---------|-------------|------------------|
| Heading | H2 | "Join Our Community". |
| Copy | One line | e.g. "Stay updated with impact stories and events." |
| Form | [Community signup form](../components/forms.md#community-signup-form) | Email, optional password, "Sign up" button. |

---

## Page Structure Summary

| Section | Background | Layout |
|---------|------------|--------|
| Hero | primary | Centered CTA |
| Featured person banner | white | Full-width or contained |
| Donation form | white | Centered, amount pills + payment |
| What Our Donors Say | pastel / cream | Social post cards |
| Join Our Community | contrast | Signup block |
| Footer | background-dark | Standard footer |

Payment section must clearly indicate secure handling (lock icon, "Secure Payment" label) and use appropriate focus and validation styles from [Forms](../components/forms.md).
