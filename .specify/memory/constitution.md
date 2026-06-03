# ArunKumar Constitution

## Core Principles

### I. Spec-First

Every feature starts in `specs/NNN-feature-name/` with `spec.md` (what/why) before implementation. Plans and tasks must trace back to user stories and acceptance criteria in the spec.

### II. Simplicity (YAGNI)

Prefer the smallest stack that meets requirements. Avoid frameworks and dependencies unless the spec or plan justifies them. Personal portfolio content should stay easy to edit (Markdown or structured data over heavy CMS unless specified).

### III. Quality & Accessibility

- Semantic HTML and accessible defaults (labels, contrast, keyboard navigation, focus states).
- Responsive layout for mobile and desktop.
- Performance: optimize images, minimize blocking scripts, target fast first paint for a public profile site.

### IV. Test Where It Matters

- Unit tests for non-trivial logic (parsing, utilities, build scripts).
- Integration or smoke tests for critical user journeys (home loads, contact/navigation works) when a test runner is introduced.
- No tests required for purely static copy changes unless behavior changes.

### V. Version Control & Documentation

- Specs, plans, and tasks live in-repo and update in the same PR as code when scope changes.
- README and `quickstart.md` (when present) stay accurate for how to run and deploy the project.

## Technology Constraints

- Default target: static or lightweight site (HTML/CSS/JS, or a minimal framework chosen in `plan.md`).
- Secrets never committed (API keys, tokens, `.env` with credentials).
- License and attribution preserved for third-party assets.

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

**Version**: 1.0.0 | **Ratified**: 2026-06-03 | **Last Amended**: 2026-06-03
