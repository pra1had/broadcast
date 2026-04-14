# Broadcast — Blog & External Documentation Vault

> Drafts and published blog posts for external audiences. Claude ghostwrites; the human adds voice and publishes.

This vault is part of the **brain** workspace (`../`). See `../CLAUDE.md` for cross-vault rules and permissions.

**Agent permission level: Ghostwriter** — Claude drafts blog posts by pulling from atlas and forge. All drafts go to `broadcast/drafts/`. Human reviews before moving to `broadcast/published/`.

## Architecture

Two directories:

- **drafts/** — Work-in-progress posts. Claude writes here freely.
- **published/** — Final posts approved by the human. Claude never writes directly here.

## Page Format

Every post MUST include YAML frontmatter:

### Drafts

```yaml
---
title: "Post title"
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: draft | review | ready
tags: [tag1, tag2]
source: "forge: design/Design Title.md"   # or atlas: wiki/page.md
audience: engineers | leadership | community
---
```

### Published

```yaml
---
title: "Post title"
created: YYYY-MM-DD
published: YYYY-MM-DD
tags: [tag1, tag2]
source: "forge: design/Design Title.md"
---
```

## Draft Lifecycle

```
draft → review → ready → published
```

| Status | Meaning |
|--------|---------|
| `draft` | Claude's initial output. Rough structure, needs human voice. |
| `review` | Human is actively editing. Claude should not overwrite. |
| `ready` | Human has approved. Ready to move to `published/`. |

## Operations

### Draft a Blog Post

When the human asks for a blog post, or a forge/atlas page has `blog_seed: true`:

1. Read the source material from forge and/or atlas
2. Create `drafts/[DRAFT] Post Title.md` with `status: draft`
3. Structure with: hook/intro, body sections, takeaways/conclusion
4. Include `source:` frontmatter pointing to the originating document(s)
5. Flag any gaps where the human's personal experience or opinion is needed with `<!-- HUMAN: description of what's needed -->`

### Revise a Draft

When asked to revise:

1. Read the current draft
2. Apply requested changes
3. Update the `updated:` date
4. Do not change `status:` — only the human promotes status

### Lint (Health Check)

When asked to lint the broadcast vault:

1. Drafts older than 14 days without updates
2. Drafts with `status: draft` that have no `source:` attribution
3. Published posts with no `source:` field
4. Source documents (in forge/atlas) flagged `blog_seed: true` with no corresponding draft
5. Drafts in `review` status for >7 days (nudge the human)

## Page Naming

Filenames use **Title Case with spaces** (Obsidian convention):

- Drafts: `drafts/[DRAFT] Post Title.md`
- Published: `published/Post Title.md`

## Writing Guidelines

When ghostwriting, Claude should:

- **Lead with the problem**, not the solution. Why should the reader care?
- **Be concrete.** Use real examples, code snippets, or architecture diagrams (mermaid).
- **Keep it scannable.** Use headers, bullet points, and short paragraphs.
- **Leave room for voice.** Use `<!-- HUMAN: -->` markers for personal anecdotes, opinions, or war stories that only the human can provide.
- **Target the audience.** Adjust depth and jargon based on the `audience:` field.

## Rules

1. All writes go to `drafts/` only. Never write directly to `published/`.
2. Always include `source:` frontmatter linking to the originating forge or atlas content.
3. Use `[DRAFT]` prefix on filenames until the human removes it.
4. Never remove or overwrite a draft that has `status: review` — the human is actively editing.
5. Use `<!-- HUMAN: -->` comments to flag sections needing the human's personal input.
6. Never write directly to atlas, forge, or journal from this vault. Cross-vault operations are initiated from the brain orchestrator level.
