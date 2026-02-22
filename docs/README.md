![Status](https://img.shields.io/badge/status-draft-yellow)

**Last Updated:** 2026-02-22

# The Future of Success — Documentation

## Project Overview

**The Future of Success** is a multi-page web platform for career development and community. It serves students and early job seekers with expert guidance, resources, events, and donation pathways. The platform combines marketing pages, resource libraries, career tools, conference registration, and community signup flows.

## Platform Purpose

- **Career development:** Resume builders, first-job guides, career path exploration, and skill trackers
- **Resources:** Curated assets, AI workspace tools, CV and cover letter samples, and essential tips
- **Community:** About the founder, testimonials, donor stories, and "Join Our Community" signup
- **Events:** Conference branding, featured speakers, schedule, and registration
- **Donations:** Amount selection, secure payment form, and impact visibility

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| UI / Logic | React 18 |
| Routing | React Router 6 (MemoryRouter) |
| Styling | Tailwind CSS (CDN, with forms + container-queries plugins) |
| Fonts | Google Fonts — Lexend (variable weight) |
| Icons | Material Symbols Outlined |
| Runtime | In-browser (Babel standalone for JSX) |

## Folder Structure

```
project-root/
  code.html              # Single-file app (React + Tailwind)
  docs/
    README.md            # This file
    design-system.md     # Colors, typography, components tokens
    pages/
      home.md
      about-us.md
      resources.md
      career.md
      events.md
      donation.md
    components/
      navbar.md
      footer.md
      cards.md
      forms.md
```

## How to Run Locally

1. **No build step:** The app runs from a single HTML file. Open `code.html` in a browser, or serve the project folder with any static server.
2. **Local server (recommended):** From the project root, run for example:
   - `npx serve .`
   - `python -m http.server 8000`
   - Or use the Live Server extension in VS Code / Cursor.
3. **Routing:** The app uses `MemoryRouter`. All navigation is client-side; direct URL refresh may reset to the initial route depending on how the app is served.

## Documentation Index

### Pages

- [Home](pages/home.md) — Hero, Explore Opportunities, Career Advice, Helpful Resources
- [About Us](pages/about-us.md) — Hero, Latest News, Our Blog, Testimonials
- [Resources](pages/resources.md) — Sidebar, hero with filters, career resources, CV samples, tips, testimonials
- [Career](pages/career.md) — Dark hero, profile banner, product cards, blogs, testimonials
- [Events](pages/events.md) — Event Conference 2026: hero, speakers, schedule, registration
- [Donation](pages/donation.md) — Hero CTA, featured person, donation form, donor quotes, community signup

### Design and Components

- [Design System](design-system.md) — Color palette, typography, buttons, spacing, radius, shadows, section pattern
- [Navbar](components/navbar.md) — Main site nav and Events nav variants
- [Footer](components/footer.md) — Standard and social footer, community signup block
- [Cards](components/cards.md) — Resource, blog, social post, testimonial, speaker, product cards
- [Forms](components/forms.md) — Donation, registration, community signup
