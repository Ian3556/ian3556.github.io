# Ian — Portfolio

**Live site → [ian3556.github.io](https://ian3556.github.io)**

Personal portfolio of Ian, a Computer Science student at Sunway University, Malaysia, focused on
business analysis, FinTech and AI-assisted automation.

## What's inside

| Case study | What it is | Live project |
|---|---|---|
| **SkillMAP** | Explainable career-matching prototype for students, employers and universities — built solo for TALENTBANK Hackathon 2026 | [skillmap-yeeny.vercel.app](https://skillmap-yeeny.vercel.app) |
| **QuantOS** | AI-assisted trading research platform built around risk controls, not returns — in progress since September 2026 | — (personal platform, no public site) |
| **Yeeny Fashion** | Luxury fashion e-commerce demo with full test-mode checkout — my first project built with AI | [yeeny-v2.vercel.app](https://yeeny-v2.vercel.app) |
| **Food Monitoring System** | High-fidelity dashboard prototype for monitoring storage conditions, expiry dates and inspections in perishable-food warehouses | — |

Each case study follows the same structure: **problem → approach → key insight → result → what I learned**.

## Built with

- **HTML + CSS** — no framework and no build step. Pages are served exactly as written.
- **A few lines of JavaScript** — only for the copy-to-clipboard button in the email card.
- **Native HTML popover** — the email card opens and closes without JavaScript.
- **Fonts:** [Fraunces](https://fonts.google.com/specimen/Fraunces) (headings) and [Inter](https://fonts.google.com/specimen/Inter) (body), via Google Fonts.
- **Icons:** [Ionicons](https://ionic.io/ionicons).
- **Hosting:** GitHub Pages.

Plain HTML and CSS was a deliberate choice: the site is small and content-led, so a framework would add
setup and maintenance without adding value. It loads fast and has nothing to update or break.

## Design

- Editorial layout with serif headings and generous white space.
- Black-and-white palette with a single cobalt accent (`#1F3FD1`), used only for numbers, key words and links.
- Hairline dividers instead of boxes or shadows.
- Responsive down to 375px wide, keyboard-accessible, with a skip link, visible focus states and WCAG AA text contrast.

All colours, fonts and spacing are defined as CSS variables at the top of `css/style.css`.

## Structure

```
├── index.html          Homepage — intro, focus, selected work, now, contact
├── work/               Case study pages (one shared template)
├── css/style.css       Single stylesheet with design tokens in :root
└── assets/             Favicon, images and CV
```

## Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Use a local server (not a double-clicked file) to test the copy-email button — browsers only allow
clipboard access on `localhost` or `https://`.

## Contact

Use the email link on the [live site](https://ian3556.github.io/#contact), or reach me on
[GitHub](https://github.com/Ian3556).

---

© 2026 Ian. The code may be used as a reference; the written content, case studies and images may not be
reused without permission. Fraunces and Inter are licensed under the SIL Open Font License; Ionicons under MIT.