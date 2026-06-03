# Quickstart: Personal Portfolio

**Feature**: `001-personal-portfolio`

## Prerequisites

- Node.js 22 LTS
- npm 10+

## Development (after implementation)

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # output → dist/
npm run preview  # preview production build locally
```

## Edit content

Update JSON only (no code change for copy):

- `src/content/profile.json` — name, bio, contact
- `src/content/skills.json` — skill categories
- `src/content/projects.json` — project cards

## Manual test checklist

1. Open home → hero shows name and tagline.
2. Click each nav item → correct section scrolls into view.
3. Resize to mobile width → menu works, no horizontal scroll.
4. Projects section → cards match JSON; external links open new tab.
5. Contact → email/link works.
6. Toggle theme → persists on reload.
7. Tab through page → focus visible, logical order.
8. `npm run build` → no errors; `dist/index.html` exists.

## Deploy (GitHub Pages)

1. Enable Pages: repo **Settings → Pages → GitHub Actions**.
2. Push to `main`; workflow builds with `base: '/ArunKumar/'`.
3. Site URL: `https://<user>.github.io/ArunKumar/`

## Spec references

- Requirements: [spec.md](./spec.md)
- Architecture: [plan.md](./plan.md)
- Data shapes: [data-model.md](./data-model.md)
