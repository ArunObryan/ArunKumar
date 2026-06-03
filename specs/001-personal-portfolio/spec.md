# Feature Specification: Personal Portfolio

**Feature Branch**: `001-personal-portfolio`

**Created**: 2026-06-03

**Status**: Approved (baseline)

**Input**: Personal site describing background, skills, and projects with home, about, projects, and contact. Mobile-friendly and accessible.

## User Scenarios & Testing

### User Story 1 - Discover who I am (Priority: P1)

A visitor lands on the site and immediately understands who Arun Kumar is, what they do, and how to learn more.

**Why this priority**: First impression drives engagement on a portfolio.

**Independent Test**: Load `/` (or `index.html`); hero shows name, role/tagline, and primary CTA to projects or contact.

**Acceptance Scenarios**:

1. **Given** a first-time visitor, **When** they open the home page, **Then** they see name, professional summary, and visible navigation to About, Projects, and Contact.
2. **Given** a mobile viewport (≤768px), **When** the page loads, **Then** content is readable without horizontal scroll and navigation remains usable.

---

### User Story 2 - Review background and skills (Priority: P2)

A visitor reads the About section to understand experience, skills, and strengths.

**Why this priority**: Supports hiring and collaboration decisions.

**Independent Test**: Scroll or navigate to About; bio and skill list render from content files.

**Acceptance Scenarios**:

1. **Given** profile content in `src/content/profile.json`, **When** About is viewed, **Then** bio text and skills display without layout breakage.
2. **Given** keyboard-only navigation, **When** the user tabs through About, **Then** focus order is logical and visible.

---

### User Story 3 - Browse project highlights (Priority: P2)

A visitor explores featured projects with title, description, tech tags, and optional links.

**Why this priority**: Projects are the primary proof of ability.

**Independent Test**: Projects section lists all entries from `projects.json`; external links open in new tab with `rel="noopener noreferrer"`.

**Acceptance Scenarios**:

1. **Given** at least one project in content, **When** Projects is viewed, **Then** each card shows title, summary, and technologies.
2. **Given** a project with a demo/repo URL, **When** the user activates the link, **Then** the correct URL opens in a new tab.

---

### User Story 4 - Get in touch (Priority: P3)

A visitor finds contact options (email, LinkedIn, GitHub, etc.).

**Why this priority**: Conversion goal for a portfolio.

**Independent Test**: Contact section shows links from profile content; `mailto:` works where email is provided.

**Acceptance Scenarios**:

1. **Given** contact links in profile content, **When** Contact is viewed, **Then** each link is labeled and keyboard-accessible.
2. **Given** an email link, **When** activated, **Then** the user's mail client or web mail opens with the correct address.

---

### Edge Cases

- Empty `projects.json` array → show friendly “projects coming soon” message.
- Missing optional project URL → hide link button, do not show broken control.
- Very long bio → text wraps; no overflow clipping.
- Reduced motion preference → respect `prefers-reduced-motion` for animations.

## Requirements

### Functional

- **FR-001**: Single-page layout with sections: Hero (home), About, Projects, Contact.
- **FR-002**: Sticky or fixed header navigation with skip-to-content link.
- **FR-003**: Content driven from JSON files under `src/content/` (no hard-coded copy in TS except fallbacks).
- **FR-004**: Responsive layout from 320px to large desktop.
- **FR-005**: Dark/light theme OR single accessible theme (decided in plan: system-aware theme toggle).

### Non-Functional

- **NFR-001**: Lighthouse performance target ≥90 on mobile for production build (best effort).
- **NFR-002**: WCAG 2.1 Level AA for text contrast and keyboard access.
- **NFR-003**: No secrets in repository; contact uses public links only.

## Success Criteria

- All P1–P3 acceptance scenarios pass manually on Chrome and Safari.
- `npm run build` produces deployable static assets.
- Content updates require only JSON edits, no TypeScript changes for copy-only updates.
