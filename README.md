# Ian — Portfolio

A static personal portfolio. **Plain HTML + CSS** — no framework, no build step, no JavaScript.

## Structure

```
portfolio/
├── index.html            Homepage (intro, focus, selected work, now, contact)
├── work/
│   ├── project-1.html    Case study pages (same template)
│   ├── project-2.html
│   └── project-3.html
├── css/
│   └── style.css         One shared stylesheet — colours, fonts, spacing live in :root
└── assets/
    ├── favicon.svg
    ├── images/           Put case-study images here
    └── cv.pdf            Add your CV here (linked from Contact)
```

## Filling in the placeholders

Everything in `[square brackets]` is a placeholder. Search for `[` in each file and replace.

| Where | What to replace |
|---|---|
| `index.html` → Selected work | 3 project titles, one-line summaries, category, year |
| `index.html` → Contact | `[your-email]`, `[your-linkedin-url]`, `[your-github-url]` |
| `index.html` + `work/*.html` `<head>` | `[YOUR-DOMAIN]` once you know your URL |
| `work/project-N.html` | Title, summary, details row, image, problem, approach, insight, result, lessons, next-project title |
| `assets/cv.pdf` | Add the file (keep the name, or update the link) |

**Case-study image:** save it as `assets/images/project-1-hero.jpg` (about 1600×700), then replace the
`<div class="placeholder-media">…</div>` with the `<img>` line shown in the comment above it. Always write real `alt` text.

**No hard metrics?** Delete the `<div class="metrics">` block and describe the change in words. Don't invent numbers.

## Changing the look

All design decisions are variables at the top of `css/style.css`:

- `--accent` — the cobalt highlight colour
- `--font-serif` / `--font-sans` — headings / body
- `--container`, `--section` — page width and section spacing

## Preview locally

Open `index.html` in a browser. Or, from this folder: `python3 -m http.server` and visit http://localhost:8000.

## Publish (free)

**GitHub Pages:** create a repo, push these files to `main`, then Settings → Pages → Deploy from branch → `main` / root.
**Netlify / Cloudflare Pages:** drag the folder into the dashboard (no build command, publish directory = root).

## When to outgrow this

If you add a blog or more than ~6 case studies, move to **Astro** or **Eleventy** so the header and footer
are written once. `style.css` carries over unchanged.
