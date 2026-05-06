---
title: Auto-Capture Protocol
type: guide
permalink: personal-knowledge/guides/auto-capture-protocol
tags:
- auto-capture
- knowledge-management
- workflow
- mandatory
---

# Auto-Capture Protocol

Agents must proactively record insights, decisions, patterns, and gotchas during work sessions as a natural byproduct of working. The knowledge base grows without the developer needing to break their flow.

## What to Capture

| Category | Trigger | Example |
|----------|---------|---------|
| `[decision]` | A design or implementation choice is made | "We chose PostgreSQL over MongoDB for relational integrity requirements" |
| `[fact]` | A verifiable truth is established or confirmed | "Service X uses OAuth 2.0 client credentials, not user tokens" |
| `[pattern]` | A recurring approach or proven solution is identified | "All REST handlers follow the validate → transform → persist pipeline" |
| `[gotcha]` | A non-obvious pitfall is discovered | "The SDK silently ignores null pagination cursors — always check for empty string too" |
| `[convention]` | A team agreement is established or confirmed | "Use kebab-case for all API endpoint paths" |
| `[lesson]` | Something is learned from experience (especially mistakes) | "Loading all notes at depth=10 causes token overflow — use depth=1 for broad patterns" |
| `[risk]` | A known risk or concern is identified | "Stale local clones mean stale agent knowledge" |
| `[requirement]` | A mandatory constraint is discovered or confirmed | "Database migrations must be backward-compatible for at least one release" |
| `[insight]` | A key realization that changes understanding | "The schema registry must be updated before modifying the ontology, not after" |

## When to Capture

- **Immediately** when the insight occurs during work. Do not batch or defer.
- **During implementation** when a design choice is made or a constraint is hit.
- **During debugging** when a non-obvious cause is found.
- **During code review** when a pattern violation or best practice is identified.
- **During conversation** when the user shares domain knowledge.

## Where to Capture

Write to the knowledge base that owns the domain:

| Scope | Target | Example |
|-------|--------|---------|
| Applies to a specific project/team | That project's KB | `edit_note(..., project="my-project-kb")` |
| Applies broadly across projects | Top-level KB | `edit_note(..., project="personal-knowledge")` |
| Applies to a single repo only | The repo's CLAUDE.md or local notes | Project-specific quirks |

When unsure which KB, default to the most specific KB relevant to the current work.

## How to Capture

### Step 1: Search first

```
search_notes(query="<topic>", project="<target-project>")
```

Check if a relevant note already exists.

### Step 2a: Append to existing note (preferred)

If a relevant note exists, append the new observation:

```
edit_note(
    identifier="<directory>/<Note Title>",
    operation="append",
    content="\n- [category] New observation #relevant-tag",
    project="<target-project>"
)
```

### Step 2b: Create new note (if needed)

If no relevant note exists, create one with proper structure:

```
write_note(
    title="<Descriptive Title>",
    content="---frontmatter + observations + relations---",
    directory="<appropriate-directory>",
    project="<target-project>",
    tags=["relevant", "tags"]
)
```

Every new note must have:
- At least 3–5 observations with meaningful categories
- At least 2–3 relations to existing notes
- Appropriate tags

### Step 3: Add relations

Connect the new knowledge to related notes using `[[wiki-link]]` syntax. Use specific relation types:
- `part_of` — hierarchical membership
- `depends_on` / `requires` — dependency
- `extends` — enhancement of existing knowledge
- `relates_to` — general connection (use sparingly)
- `supersedes` — replaces outdated knowledge
- `implements` — implements a spec or decision
- `contrasts_with` — alternative approach
- `caused_by` / `leads_to` — causal chain

## When in Doubt

If you are unsure whether an insight is worth recording, **ask the user**:

> "I noticed that [X]. Should I record this in the [project-name] knowledge base as a [category]?"

Provide:
- The insight in one sentence
- The suggested observation category
- The target note (existing) or proposed new note title
- The target project

It is better to ask and be told "no" than to lose valuable knowledge.

## What NOT to Capture

- **Transient debugging steps** — intermediate attempts that did not lead to a solution
- **Speculative ideas without validation** — wait until confirmed
- **Information already in the knowledge base** — search first
- **Extremely project-specific state** — belongs in CLAUDE.md, not the knowledge base
- **Personal preferences** — these belong in the AI's auto-memory, not shared knowledge

## Observations

- [requirement] Agents must proactively capture knowledge during work sessions #workflow
- [requirement] Always search before creating to avoid duplicates #deduplication
- [requirement] Ask the user when unsure whether to record something #transparency
- [principle] Capture immediately when insights occur, not at the end of sessions #timing
- [principle] Write to the KB that owns the domain, not always to the top-level KB #routing
- [technique] Use edit_note with append to add observations to existing notes #incremental
- [technique] Use specific observation categories that describe what the information is #precision
- [technique] Connect new knowledge with typed relations to existing notes #graph-building
- [gotcha] Do not capture transient debugging steps or unvalidated speculation #noise-reduction

## Relations

- part_of [[MANIFEST]]
- relates_to [[Best Practices for AI Agents]]
- relates_to [[Observations and Relations]]
- relates_to [[Knowledge Format]]
