# Data Model: Personal Portfolio Content

**Feature**: `001-personal-portfolio`  
**Date**: 2026-06-03

Content is file-based JSON under `src/content/`. TypeScript interfaces in `src/types/content.ts` mirror these shapes.

## Profile (`profile.json`)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Display name |
| `tagline` | string | yes | Short role line (e.g. "Software Engineer") |
| `bio` | string | yes | About paragraph(s); plain text or minimal markdown later |
| `location` | string | no | Optional location label |
| `avatar` | string | no | Path under `public/` e.g. `/images/avatar.jpg` |
| `contact` | ContactLinks | yes | See below |

### ContactLinks

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | no | Used for `mailto:` |
| `github` | string (URL) | no | GitHub profile |
| `linkedin` | string (URL) | no | LinkedIn profile |
| `other` | LinkItem[] | no | Additional labeled links |

### LinkItem

| Field | Type | Required |
|-------|------|----------|
| `label` | string | yes |
| `url` | string | yes |
| `icon` | string | no | Optional icon id for styling |

## Skills (`skills.json`)

**Option A (flat)** — used for v1:

```json
{
  "categories": [
    {
      "name": "Languages",
      "items": ["Java", "React","Python","SQL"]
    }
  ]
}
```

| Field | Type | Required |
|-------|------|----------|
| `categories` | SkillCategory[] | yes |

### SkillCategory

| Field | Type | Required |
|-------|------|----------|
| `name` | string | yes |
| `items` | string[] | yes |

## Projects (`projects.json`)

| Field | Type | Required |
|-------|------|----------|
| `projects` | Project[] | yes |

### Project

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Stable slug for keys |
| `title` | string | yes | Project name |
| `summary` | string | yes | 1–3 sentence description |
| `technologies` | string[] | yes | Tags shown on card |
| `image` | string | no | Path under `public/images/` |
| `repoUrl` | string | no | Source repository |
| `demoUrl` | string | no | Live demo |
| `featured` | boolean | no | Highlight on top; default false |
| `order` | number | no | Sort ascending; default 0 |

## Relationships

```text
profile.json ──► Hero, About, Contact sections
skills.json  ──► About (skills subsection)
projects.json ──► Projects section
```

No cross-file foreign keys. `Project.id` is unique within `projects.json` only.

## Validation rules

- URLs must be absolute `https://` (or `mailto:` for email).
- `technologies` max 8 tags per project (display constraint).
- `summary` max 500 characters.
- Empty `projects` array triggers UI empty state (see spec edge cases).

## Example minimal files

See [contracts/content-schema.json](./contracts/content-schema.json) for JSON Schema draft.
