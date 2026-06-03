# ArunKumar

Personal portfolio site, built with **Spec-Driven Development** using [GitHub Spec Kit](https://github.com/github/spec-kit).

## Tech stack (locked)

| Layer | Technology |
|-------|------------|
| Build | Vite 6 + TypeScript 5 |
| UI | HTML5, CSS3 (design tokens, no CSS framework) |
| Content | JSON in `src/content/` |
| Deploy | GitHub Pages → `dist/` |
| Tests | Vitest (unit), Playwright (e2e) |

Architecture and folder layout: [specs/001-personal-portfolio/plan.md](specs/001-personal-portfolio/plan.md).

## Spec-Driven workflow

Specifications live in this repo next to code. Use Cursor Agent skills (installed under `.cursor/skills/`) in this order:

| Step | Skill | Purpose |
|------|--------|---------|
| 1 | `/speckit-constitution` | Project principles (`.specify/memory/constitution.md`) |
| 2 | `/speckit-specify` | Feature requirements → `specs/NNN-feature/spec.md` |
| 3 | `/speckit-clarify` | *(optional)* Resolve ambiguities before planning |
| 4 | `/speckit-plan` | Technical plan → `plan.md` |
| 5 | `/speckit-checklist` | *(optional)* Quality checklist for the spec |
| 6 | `/speckit-tasks` | Actionable tasks → `tasks.md` |
| 7 | `/speckit-analyze` | *(optional)* Consistency check before implement |
| 8 | `/speckit-implement` | Execute tasks and build the feature |

Example first prompt after setup:

```text
/speckit-specify Build a personal portfolio site that describes my background, skills, and projects. Include a home page, about section, project highlights, and a contact section. Mobile-friendly and accessible.
```

## Project layout

```text
.
├── .cursor/
│   ├── rules/              # Cursor rules (spec-kit context)
│   └── skills/             # /speckit-* agent skills
├── .specify/
│   ├── memory/
│   │   └── constitution.md # Governing principles
│   ├── templates/          # spec, plan, tasks templates
│   ├── scripts/bash/       # Feature scaffolding scripts
│   └── workflows/          # Automation workflows
├── specs/
│   └── 001-personal-portfolio/   # Active feature
│       ├── spec.md
│       ├── plan.md               # Architecture (current)
│       ├── data-model.md
│       ├── research.md
│       └── quickstart.md
└── src/                          # Created during /speckit-implement
```

## CLI (optional)

[Specify CLI](https://github.com/github/spec-kit) was used to bootstrap this repo:

```bash
# Install (requires uv)
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.9.2

# Re-init or add another integration (from repo root)
specify init --here --force --integration cursor-agent
```

Helper scripts (from repo root):

```bash
.specify/scripts/bash/create-new-feature.sh   # Scaffold a new feature branch/folder
.specify/scripts/bash/check-prerequisites.sh  # Verify tooling
```

## Constitution

Non-negotiable project rules: [.specify/memory/constitution.md](.specify/memory/constitution.md). Edit via `/speckit-constitution` or directly, then keep specs and plans aligned.

## Learn more

- [Spec Kit documentation](https://github.github.io/spec-kit/)
- [Spec-Driven Development guide](https://github.com/github/spec-kit/blob/main/spec-driven.md)
