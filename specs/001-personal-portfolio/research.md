# Research: Personal Portfolio Stack

**Feature**: `001-personal-portfolio`  
**Date**: 2026-06-03

## Decisions

### 1. Vite + TypeScript (not Next.js, not Astro)

**Decision**: Vite 6 multi-page app with a single `index.html` entry and TypeScript modules.

**Rationale**: Constitution requires minimal dependencies and no React/Vue. Vite gives fast dev, tree-shaking, and static `dist/` for GitHub Pages. Next.js adds SSR/RSC complexity unnecessary for a static portfolio.

**Alternatives considered**:

| Option | Rejected because |
|--------|------------------|
| Plain HTML only | No type safety for content loaders; harder to scale project cards |
| Next.js | Heavier toolchain, server concepts unused |
| Astro | Good fit but extra framework layer; Vite + TS is sufficient |
| Tailwind | Extra build plugin; native CSS tokens match “no CSS framework” rule |

### 2. Single-page vs multi-page

**Decision**: Single-page application (one HTML file, section anchors).

**Rationale**: Portfolio sections are shallow; anchor nav + one bundle is simpler than multiple HTML entries. Fits GitHub Pages with one `index.html`.

### 3. JSON content (not Markdown pipeline)

**Decision**: `src/content/*.json` loaded at build time via `import`.

**Rationale**: Structured data for projects/skills; easy validation with TypeScript interfaces. Markdown can be added later for long-form blog posts (out of v1 scope).

### 4. Theme: system preference + manual toggle

**Decision**: CSS `light-dark()` / `prefers-color-scheme` with optional `data-theme` override stored in `localStorage`.

**Rationale**: Accessibility and modern UX without a CSS framework.

### 5. Deployment: GitHub Pages

**Decision**: `base: '/ArunKumar/'` in Vite config (repo name); deploy `dist/` via GitHub Actions or `gh-pages` branch.

**Rationale**: Repository already on GitHub; zero hosting cost.

### 6. Testing strategy (deferred to implementation phase)

**Decision**: Vitest for pure functions; Playwright for smoke (page load, nav anchors, one external link).

**Rationale**: Matches constitution; not required before first static MVP.

## Resolved Clarifications

All technical context items from the plan template are resolved; no `NEEDS CLARIFICATION` remains for v1.
