---
title: Observations and Relations
type: note
permalink: personal-knowledge/basic-memory-guide/observations-and-relations
tags:
- basic-memory
- observations
- relations
- knowledge-graph
- syntax
---

# Observations and Relations

Observations and relations are the structured markup that turns plain markdown notes into a searchable, connected knowledge graph.

## Observations

Observations are categorized facts captured as list items with a category in brackets.

### Syntax

```
- [category] Content of the observation #optional-tag1 #optional-tag2
```

### Common Categories

- `[fact]` — Objective information
- `[decision]` — Choices made and their rationale
- `[technique]` — Methods, approaches, patterns
- `[requirement]` — Needs and constraints
- `[insight]` — Key realizations or learnings
- `[problem]` — Issues identified
- `[solution]` — Resolutions to problems
- `[idea]` — Thoughts and concepts to explore
- `[status]` — Current state of something
- `[gotcha]` — Pitfalls and things to watch out for
- `[principle]` — Guiding rules or philosophy
- `[approach]` — High-level strategy
- `[constraint]` — Limitations to work within
- `[preference]` — User preferences or choices
- `[question]` — Open questions to answer
- `[todo]` — Action items
- `[risk]` — Identified risks
- `[convention]` — Team agreements on how to do things
- `[lesson]` — Something learned from experience
- `[pattern]` — Recurring approach or proven solution

Categories are freeform. Use whatever makes sense for your domain.

### Why Observations Matter

Each observation is indexed individually in the knowledge graph. This means semantic search can surface the specific fact you need rather than returning an entire document. A search for "JWT token expiry" can find the exact observation `[constraint] Tokens expire after 15 minutes` inside a larger note about authentication.

### Inline Tags

Add `#tag` after observation content for additional categorization. These tags are searchable:
```
search_notes(query="tag:security", project="<project-name>")
```

## Relations

Relations are typed, directional links between notes that form the edges of the knowledge graph.

### Syntax

```
- relation_type [[Target Note Title]]
```

### Common Relation Types

- `relates_to` — General connection (avoid overusing; be specific)
- `implements` — This note implements the target
- `depends_on` / `requires` — Dependency relationship
- `extends` — Enhancement or extension of the target
- `part_of` — Hierarchical membership (this is part of target)
- `contrasts_with` — Alternative or competing approach
- `leads_to` — Sequential or causal flow
- `caused_by` — Causal relationship (reverse of leads_to)
- `blocks` — This blocks the target
- `inspired_by` — Inspiration source
- `supersedes` — Replaces or obsoletes the target

### Inline Relations

Relations can also appear inline anywhere in the document body as wiki-links:

```markdown
This builds on the patterns established in [[Core Architecture]] and
addresses the concerns raised in [[Security Review Q4]].
```

### Forward References

You can link to notes that do not exist yet. When the target note is eventually created, the relation resolves automatically. This means you can create a well-connected graph incrementally.

## The Knowledge Graph

Every note becomes a node. Every relation becomes an edge. Together they form a knowledge graph. When the AI uses `build_context`, it follows connections across notes to assemble relevant information — not just the note you asked about, but related notes at configurable depth.

## Observations

- [fact] Observations use `- [category] content #tag` syntax and are individually indexed #syntax #search
- [fact] Relations use `- relation_type [[Target]]` syntax and create edges in the knowledge graph #syntax #graph
- [fact] Categories and relation types are freeform — use whatever describes the content best #flexibility
- [fact] Forward references resolve automatically when target notes are created #forward-references
- [technique] Use specific relation types instead of generic `relates_to` for richer graph traversal #best-practice
- [technique] Add inline `[[wiki-links]]` anywhere in the note body for additional relations #linking
- [technique] Use inline `#tags` on observations for fine-grained filtering #tagging
- [principle] Observations enable fact-level search precision rather than document-level results #search
- [principle] Relations enable the AI to traverse the knowledge graph and build rich context #navigation

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[Knowledge Format]]
- relates_to [[Semantic Search]]
- relates_to [[MCP Tools for AI Agents]]
