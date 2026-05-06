---
title: MANIFEST Template
type: template
permalink: personal-knowledge/templates/manifest-template
tags:
- template
- manifest
- knowledge-base
- setup
---

# MANIFEST Template

Template for creating MANIFEST notes in new knowledge bases. Copy the structure below and fill in the placeholders.

---

## Template

```markdown
---
title: MANIFEST
type: manifest
permalink: <project-name>/manifest
tags:
- manifest
- entry-point
- <team-or-project-name>
---

# <Knowledge Base Name>

<One paragraph describing what this knowledge base covers and who maintains it.>

## Scope

This knowledge base covers:
- <Domain area 1>
- <Domain area 2>
- <Domain area 3>

It does NOT cover:
- <Out-of-scope area> (see <other KB> instead)

## When to Use

- When <condition 1>
- When <condition 2>
- When <condition 3>

## How to Navigate

- **Browse**: `list_directory("/", project="<project-name>", depth=2)`
- **Search**: `search_notes("<topic>", project="<project-name>")`
- **Traverse**: `build_context(url="memory://<dir>/<note>", project="<project-name>", depth=2)`

## Key Directories

| Directory | Content |
|-----------|---------|
| `<dir>/` | <description> |

## Important Notes

- `<path>` — <why it matters>

## Contributing

- Follow the Auto-Capture Protocol: `read_note("guides/Auto-Capture Protocol", project="personal-knowledge")`
- Search before creating to avoid duplicates
- Use observation categories: [decision], [fact], [pattern], [gotcha], [convention], [lesson], [risk]
- Add relations to connect notes using [[wiki-links]]
- Always specify `project="<project-name>"` in all tool calls

## Observations

- [fact] <key fact about this knowledge base>

## Relations

- relates_to [[Knowledge Base Registry]]
```

---

## Guidelines

- **Scope definition is critical.** The agent uses the scope section to decide which KB to query or write to. Be explicit about what is and is not covered.
- **Keep it concise.** MANIFEST is loaded on every session start. Avoid lengthy content — link to detailed notes instead.
- **Contributing section.** Always reference the Auto-Capture Protocol from personal-knowledge.
- **Register it.** After creating a new KB's MANIFEST, add an entry to `registry/Knowledge Base Registry.md` in personal-knowledge.

## Observations

- [convention] Every knowledge base must have a MANIFEST note at its root #requirement
- [convention] MANIFEST defines scope so agents can route queries and captured knowledge correctly #routing
- [principle] MANIFEST should be concise — link to detailed notes rather than embedding content #context-efficiency

## Relations

- part_of [[MANIFEST]]
- relates_to [[Knowledge Base Registry]]
- relates_to [[CLAUDE.md Template]]
