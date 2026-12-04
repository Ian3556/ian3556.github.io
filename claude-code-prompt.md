# Prompt for Claude Code — Ian's portfolio

Paste everything below the line into Claude Code, run from the portfolio folder.

---

You are building and maintaining my personal portfolio website. Work in the current folder.

## Context
- I'm Ian, a Computer Science student at Sunway University, Malaysia (graduating 2027).
- Focus: business analysis, FinTech and financial systems, product and AI-assisted automation.
- Audience: a mixed personal brand — recruiters, collaborators, and anyone who wants to know who I am and what I do.
- Style: simple and elegant. Editorial layout, serif headings, black-and-white palette with one cobalt accent.

## Tech stack — strict
- Plain **HTML + CSS only**. No frameworks, no build tools, no npm, no JavaScript.
- One shared stylesheet: `css/style.css`. All colours, fonts and spacing come from CSS variables in `:root`.
- Google Fonts: **Fraunces** (300, 400) for headings and numerals; **Inter** (400, 500, 600) for body text.
- Must work by opening `index.html` directly and when hosted on GitHub Pages. Use relative links only.

## If the files already exist
Read `README.md`, `index.html`, `css/style.css` and `work/project-1.html` first. Keep the existing
structure, class names and design tokens. Make only the change I ask for. Do not restyle or rename things.

## File structure
```
index.html
work/project-1.html, project-2.html, project-3.html
css/style.css
assets/favicon.svg, assets/images/, assets/cv.pdf
README.md
```

## Design tokens
| Token | Value | Use |
|---|---|---|
| `--paper` | #FFFFFF | background |
| `--ink` | #0A0A0A | headings, primary rules, primary button |
| `--body` | #333333 | long-form text |
| `--muted` | #555555 | labels, meta |
| `--rule` | #D4D4D4 | hairline dividers |
| `--surface` | #F2F2F2 | image placeholders |
| `--accent` | #1F3FD1 | numerals, one key word in the headline, email link, hover states |

Rules: hairlines, not boxes or shadows. Square corners. No gradients, no emoji. The accent is used sparingly,
never as a large fill except the primary button's hover. Max content width 1120px; 96px between major sections.

Type scale: display headline Fraunces 300, clamp(40px, 6vw, 76px), line-height 1.06, −0.02em.
Section titles Fraunces 300, 44px. Card/project titles Fraunces 400, 26–28px. Lead text Inter 19px.
Body Inter 16px / 1.6. Labels Inter 500, 13px, uppercase, 0.14em tracking, muted colour.

## Homepage (`index.html`) — sections in order
1. **Header** — "Ian" (serif, links home) left; nav right: About, Work, Now, Contact (anchor links). Hairline below.
2. **Intro** (`#about`) — label "Portfolio · 2026"; headline "Where finance, systems and people <accent>meet.</accent>";
   lead paragraph; two buttons: "See selected work" (black, primary) and "Get in touch" (outline).
3. **Focus** — three columns with serif accent numerals I. / II. / III.: Business analysis; FinTech & financial
   systems; Product & automation — each with one short sentence. Black rule above, hairline below.
4. **Selected work** (`#work`) — title + "Each opens into a short case study". An ordered list of 3 rows; each row is
   one link to `work/project-N.html` with: accent numeral (01–03), serif title, one-line summary, "[Category] · [Year]".
   Title turns accent on hover.
5. **Now** (`#now`) — "Now" title left; three items right: Studying / Learning / Outside work.
6. **Contact** (`#contact`) — large serif "Let's talk.", one line on what I'm open to, then underlined links:
   email (accent), LinkedIn, GitHub, CV (PDF).
7. **Footer** — "© 2026 Ian" and "Based in Malaysia".

## Case study template (`work/project-N.html`) — identical structure for every project
1. Header — "Ian" left, "← All work" right (links to `../index.html#work`).
2. Label "Case study 0N · [Category]"; outcome-phrased serif title; two-sentence lead.
3. Details row as a `<dl>`: Role · Timeline · Tools · Outcome (4 columns, 2 on mobile).
4. Full-width figure (placeholder box 16:7 until a real image is added).
5. "The problem" — heading left, text right.
6. "My approach" — numbered steps: Understand → Decide → Deliver.
7. Pull quote with a 2px accent left border — the key insight.
8. "The result" — up to 2 large serif metrics (first in accent) + a sentence; if no real numbers, prose only.
9. "What I learned".
10. "Next case study" link to the following project (3 loops to 1).

## Content rules
- Placeholders use `[square brackets]`. Never invent projects, metrics, employers or testimonials.
- Keep copy short and plain. Outcome first, then method.

## Quality bar
- Responsive: everything stacks cleanly at 375px wide; no horizontal scroll.
- Accessible: semantic landmarks (`header`, `nav`, `main`, `footer`), skip link, visible `:focus-visible` outline,
  text contrast ≥ 4.5:1, touch targets ≥ 44px, real `alt` text on images.
- SEO: unique `<title>` and `meta description` per page; Open Graph title/description/url.
- No console errors, no broken relative links.

## When you finish
List the files you changed and any placeholders still left to fill.
