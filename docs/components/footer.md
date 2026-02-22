![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# Footer

Documentation for footer variants and the "Join Our Community" signup block. See [Design System](../design-system.md), [Forms](forms.md#community-signup-form).

---

## Standard Footer

Used across most pages (Home, About, Resources, Career, Donation).

### Structure

- **Background:** `bg-background-dark` (#0f1723); text `text-slate-300`.
- **Layout:** Top block — 4 columns (or 1 column on mobile); bottom block — single row for copyright and tagline.
- **Container:** `max-w-7xl mx-auto`, `py-16 px-6`.

### Column 1: Brand and About

- Logo: same icon + "The Future of Success" as [Navbar](navbar.md), in `text-white`.
- Short tagline: e.g. "Empowering the next generation of leaders through expert coaching and actionable career resources."
- Social icons: 3 (e.g. global, share, mail) in circular buttons `w-10 h-10 rounded-full bg-slate-800`, hover `hover:bg-primary hover:text-slate-900`.

### Column 2: Platform

- Heading: "Platform", `text-white font-bold mb-6`.
- Links: Career Pathways, Expert Coaching, Resources Library, Conferences (or similar). Each `Link` or `<a>`, hover `hover:text-primary`.

### Column 3: Company

- Heading: "Company".
- Links: About Us, Our Team, Success Stories, Contact.

### Column 4: Support

- Heading: "Support".
- Links: Help Center, **Privacy Policy**, **Terms of Service** (or Terms of Use), optional **Contact Us**, **FAQ**.

### Bottom Bar

- **Border:** `border-b border-slate-800` above bottom bar; `pb-12 mb-12` on main block.
- **Content:** Two parts — left: "© 2024 The Future of Success. All Rights Reserved."; right: "Designed for the ambitious and the brave." (or similar).
- **Style:** `text-xs font-medium text-slate-500 uppercase tracking-widest`; flex `justify-between` (stack on mobile).

### Props (conceptual)

| Prop | Type | Description |
|------|------|-------------|
| `variant` | `"standard"` | No social heading. |
| `platformLinks` | array | Links for Platform column. |
| `companyLinks` | array | Links for Company column. |
| `supportLinks` | array | Links for Support (Privacy, Terms, Contact, FAQ). |

---

## Social Footer

Extends the standard footer with a "Follow Us on Social Media" block.

### Additions

- **Placement:** Extra row or column (e.g. in first column or as a fifth column) with heading "Follow Us on Social Media".
- **Content:** Same social icon set (or more) with visible labels (e.g. Twitter, LinkedIn, Instagram) if desired.
- **Styling:** Same as standard footer; social icons already present in standard variant can be moved or duplicated under this heading.

### Props (conceptual)

| Prop | Type | Description |
|------|------|-------------|
| `variant` | `"social"` | Show "Follow Us on Social Media" block. |
| `socialLinks` | array | Optional: `{ icon, label, href }`. |

---

## Join Our Community Signup Block

Appears **above** the footer on selected pages (e.g. Donation, or site-wide above footer).

### Layout

- Full-width or contained section; background can match previous section or use subtle contrast (e.g. `pastel-gray` or `background-dark` with form in light card).
- Centered or two-column (copy left, form right).

### Content

| Element | Description |
|---------|-------------|
| Heading | H2, e.g. "Join Our Community". |
| Copy | One short paragraph: stay updated, get tips, etc. |
| Form | [Community signup form](forms.md#community-signup-form): email, optional password, "Sign up" button. |

### Placement Note

> When this block is used, it sits between the last content section and the footer; the footer itself does not include the form, so the signup block is a separate component or section that can be composed above the footer.

---

## Cross-References

- **Privacy Policy, Terms of Service, Contact Us, FAQ:** Linked from Support column; ensure routes or anchors exist.
- **Design:** Footer always uses dark background and light text per [Design System](../design-system.md#color-palette).
