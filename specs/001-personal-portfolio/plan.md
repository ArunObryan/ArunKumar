# Implementation Plan: Personal Portfolio

**Branch**: `001-personal-portfolio` | **Date**: 2026-06-03 | **Spec**: [spec.md](./spec.md)

## Summary

Build a static, single-page portfolio for Arun Kumar using **Vite 6 + TypeScript + vanilla HTML/CSS**. Content lives in JSON files; TypeScript modules hydrate the DOM for projects and skills. Deploy to **GitHub Pages** from `dist/`.

## Technical Context

**Language/Version**: TypeScript 5.x (strict), Node 22 LTS

**Primary Dependencies**: Vite 6, Vitest, Playwright (dev), ESLint, Prettier

**Storage**: JSON files in `src/content/` (no database)

**Testing**: Vitest (unit), Playwright (e2e smoke)

**Target Platform**: Modern browsers; static hosting (GitHub Pages)

**Project Type**: Static web application (single-page)

**Performance Goals**: Fast first paint; minimal JS; images lazy-loaded where used

**Constraints**: No backend, no SPA framework, no CSS framework per constitution v1.1.0

**Scale/Scope**: 4 sections, ~5–15 projects, single maintainer

## Constitution Check

| Gate | Status |
|------|--------|
| Spec-first (`spec.md` exists) | Pass |
| Minimal stack (Vite + TS + CSS only) | Pass |
| Accessibility (semantic HTML, focus, contrast) | Planned in components |
| Content editable without CMS | Pass (JSON) |
| No secrets in repo | Pass |
| Tests when logic exists | Planned (Vitest + Playwright) |

No constitution violations requiring complexity tracking.

## Architecture

### High-level view

```mermaid
flowchart TB
  subgraph build [Build time]
    JSON[src/content/*.json]
    Vite[Vite bundler]
    JSON --> Vite
    Vite --> Dist[dist/ static assets]
  end

  subgraph runtime [Browser]
    HTML[index.html shell]
    Main[main.ts bootstrap]
    Render[Section renderers]
    HTML --> Main --> Render
    JSON2[Bundled JSON imports] --> Render
    Render --> DOM[DOM sections]
  end

  Dist --> HTML
```

### Rendering model

1. **`index.html`** — Semantic shell: `<header>`, `<main>` with `<section id="...">` placeholders, `<footer>`.
2. **`main.ts`** — Bootstraps: theme, mobile nav, smooth scroll, calls renderers.
3. **Renderers** — Pure functions / small modules that map content DTOs → DOM (projects grid, skills list). Hero/About mostly static in HTML with data injected for variable fields.
4. **Styles** — Layered CSS: tokens → base → layout → components. No runtime CSS-in-JS.

### Navigation & routing

- In-page anchors: `#home`, `#about`, `#projects`, `#contact`.
- Header links update `aria-current` on scroll (Intersection Observer) or click.
- Skip link: `<a href="#main">Skip to content</a>`.

### Theme system

- `src/styles/tokens.css` — Colors, spacing, typography for light/dark.
- `prefers-color-scheme` default; toggle sets `data-theme` on `<html>` and persists to `localStorage`.

## Project Structure

### Documentation (this feature)

```text
specs/001-personal-portfolio/
├── spec.md
├── plan.md              # This file
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    └── content-schema.json
```

### Source Code (repository root)

```text
.
├── public/
│   ├── favicon.svg
│   └── images/              # Optional project screenshots
├── src/
│   ├── index.html           # App shell + section landmarks
│   ├── main.ts              # Entry: theme, nav, render orchestration
│   ├── content/
│   │   ├── profile.json     # Name, tagline, bio, contact links
│   │   ├── skills.json      # Skill groups or flat list
│   │   └── projects.json    # Project cards
│   ├── types/
│   │   └── content.ts       # TypeScript interfaces for JSON
│   ├── scripts/
│   │   ├── theme.ts         # Theme toggle + persistence
│   │   ├── navigation.ts    # Mobile menu, scroll spy, smooth scroll
│   │   ├── render-profile.ts
│   │   ├── render-skills.ts
│   │   └── render-projects.ts
│   └── styles/
│       ├── tokens.css
│       ├── base.css
│       ├── layout.css
│       └── components/
│           ├── header.css
│           ├── hero.css
│           ├── about.css
│           ├── projects.css
│           ├── contact.css
│           └── footer.css
├── tests/
│   ├── unit/                # Vitest: render helpers, parsers
│   └── e2e/                 # Playwright: smoke flows
├── index.html               # (optional) Vite may use src/index.html only
├── vite.config.ts
├── tsconfig.json
├── package.json
└── .github/workflows/
    └── deploy.yml           # Build + publish to GitHub Pages
```

**Structure Decision**: Single `src/` tree (Option 1 from template). No `frontend/`/`backend/` split. Tests colocated under `tests/`.

## Component responsibilities

| Module | Responsibility |
|--------|----------------|
| `main.ts` | DOM ready → init theme, nav, render all dynamic sections |
| `theme.ts` | Read/set theme; listen to system preference changes |
| `navigation.ts` | Mobile menu toggle; active section highlight; smooth scroll |
| `render-profile.ts` | Inject name, tagline, bio, contact links into Hero/About/Contact |
| `render-skills.ts` | Build skills list/grid from `skills.json` |
| `render-projects.ts` | Build project cards; handle empty state |
| `content.ts` | Shared types; optional runtime validation helpers |

## Data flow

1. Vite resolves `import profile from './content/profile.json'` at build time.
2. Renderers receive typed objects, create elements with `document.createElement`, attach to section roots.
3. No fetch() for content in v1 (simpler deploy, no CORS).

## Deployment architecture

```text
git push main → GitHub Actions
  → npm ci && npm run build
  → upload dist/ to GitHub Pages (actions/upload-pages-artifact)
```

- **Vite `base`**: `/ArunKumar/` (match GitHub repo name for project pages URL).
- **Custom domain** (future): override `base` to `/` and configure DNS separately.

## Security & privacy

- Static assets only; no forms posting to servers in v1.
- External links: `rel="noopener noreferrer"`.
- No third-party trackers in v1.

## Phased delivery (maps to future tasks)

| Phase | Deliverable |
|-------|-------------|
| **M1** | Vite scaffold, HTML shell, tokens CSS, profile JSON, hero + about static |
| **M2** | Projects + skills renderers, contact section, responsive nav |
| **M3** | Theme toggle, a11y pass, lazy images |
| **M4** | Vitest unit tests, Playwright smoke, GitHub Actions deploy |

## Complexity Tracking

None — design aligns with constitution v1.1.0.
