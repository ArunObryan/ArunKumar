# ArunKumar Constitution

## Core Principles

### I. Spec-First

Every feature starts in `specs/NNN-feature-name/` with `spec.md` (what/why) before implementation. Plans and tasks must trace back to user stories and acceptance criteria in the spec.

### II. Simplicity (YAGNI)

Prefer the smallest stack that meets requirements. Avoid frameworks and dependencies unless the spec or plan justifies them. Personal portfolio content should stay easy to edit (JSON content files over a CMS).

### III. Quality & Accessibility

- Semantic HTML and accessible defaults (labels, contrast, keyboard navigation, focus states).
- Responsive layout for mobile and desktop.
- Performance: optimize images, minimize blocking scripts, target fast first paint for a public profile site.

### IV. Test Where It Matters

- Unit tests for non-trivial logic (content loaders, utilities).
- E2E smoke tests for critical journeys (page loads, navigation, contact link) via Playwright.
- No tests required for purely static copy changes unless behavior changes.

### V. Version Control & Documentation

- Specs, plans, and tasks live in-repo and update in the same PR as code when scope changes.
- README and `quickstart.md` stay accurate for how to run and deploy the project.

## Technology Stack (Fixed)

These choices apply to all features unless a future constitution amendment explicitly changes them.

| Layer | Choice | Notes |
|-------|--------|-------|
| **Language** | TypeScript 5.x (strict) | No `any` without justification |
| **Runtime** | None (static site) | No server, no database in v1 |
| **Build** | Vite 6 | Dev server, production bundle, asset hashing |
| **UI** | HTML5 + CSS3 | Native CSS with design tokens; no React/Vue/Angular |
| **Styling** | CSS custom properties + modular CSS files | No Tailwind/CSS-in-JS unless plan amends |
| **Content** | JSON in `src/content/` | Profile, skills, projects; edited by hand |
| **Package manager** | npm | Lockfile committed (`package-lock.json`) |
| **Node** | 22 LTS | Documented in `.nvmrc` or `engines` in `package.json` |
| **Unit tests** | Vitest | When logic exists |
| **E2E tests** | Playwright | Smoke tests for deploy confidence |
| **Lint / format** | ESLint + Prettier | TypeScript-aware rules |
| **Deploy** | GitHub Pages | Static output from `npm run build` → `dist/` |

**Explicitly out of scope for v1**: backend API, auth, CMS, analytics SDKs, CSS frameworks, SPA routers.

## Development Workflow

1. `/speckit-constitution` — amend principles when stack or standards change.
2. `/speckit-specify` — new feature under `specs/`.
3. `/speckit-clarify` (optional) — resolve ambiguity before planning.
4. `/speckit-plan` — technical design for the feature.
5. `/speckit-tasks` — ordered implementation checklist.
6. `/speckit-implement` — build against tasks; update specs if scope shifts.

Feature branches: `NNN-short-feature-name` aligned with `specs/NNN-short-feature-name/`.

## Governance

This constitution overrides ad-hoc choices in specs and plans when they conflict. Amendments require updating this file with version/date below and syncing dependent templates if principles change materially.

**Version**: 1.1.0 | **Ratified**: 2026-06-03 | **Last Amended**: 2026-06-03
