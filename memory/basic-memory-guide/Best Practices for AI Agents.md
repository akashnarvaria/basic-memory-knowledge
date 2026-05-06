---
title: Best Practices for AI Agents
type: note
permalink: personal-knowledge/basic-memory-guide/best-practices-for-ai-agents
tags:
- basic-memory
- best-practices
- ai-agent
- workflow
- guidelines
---

# Best Practices for AI Agents

Guidelines for AI assistants (Claude, Claude Code, Cursor, etc.) to use Basic Memory effectively. Follow these practices to build high-quality, discoverable knowledge graphs.

## Session Startup

1. Call `list_memory_projects()` to discover available projects
2. Read the MANIFEST note in each relevant project: `read_note("MANIFEST", project="<project-name>")`
3. Follow the instructions in each MANIFEST for what to load and when
4. Store the project name and use it in all subsequent tool calls

## Terminology

When users refer to "kb", "knowledge", "notes", "memory", "knowledge-base", or similar terms, assume they mean Basic Memory unless context clearly indicates otherwise (e.g., they are discussing a database migration, application memory management, or another specific system).

## Writing Good Notes

### Structure Every Note Well

Every note should have:
- A clear, descriptive title
- At least 3–5 observations with meaningful categories
- At least 2–3 relations linking to other notes
- Appropriate tags in the frontmatter

### Use Meaningful Categories

Use semantic observation categories that describe what the information is:
- `[decision]` for choices made — not just `[note]`
- `[technique]` for methods — not just `[info]`
- `[requirement]` for constraints — not just `[item]`
- `[gotcha]` for pitfalls — not just `[warning]`

### Use Specific Relation Types

Avoid overusing `relates_to`. Be specific about relationships:
- `implements` when a note implements something from the target
- `depends_on` / `requires` for dependencies
- `part_of` for hierarchical membership
- `extends` for enhancements
- `contrasts_with` for alternatives

### Use Exact Entity Titles in Relations

When creating relations, search for the exact title of the target note first. This ensures the knowledge graph connections resolve correctly.

## Search Before Creating

Always search before writing a new note to avoid duplicates. If a note on the topic already exists, use `edit_note` to append new information rather than creating a duplicate.

## Progressive Elaboration

Build knowledge incrementally over multiple sessions:
- Session 1: Create a foundation note with basic observations
- Session 2: Append more detailed observations and findings
- Session 3: Add relations as connected notes are created
- Session N: Continue enriching the knowledge graph

Use `edit_note` with `operation="append"` to add to existing notes.

## Consistent Folder Organization

Use a consistent folder structure within each project. Suggested patterns:
- `specs/` — Specifications and technical designs
- `decisions/` — Decision records with context and rationale
- `guides/` — How-to guides and documentation
- `architecture/` — System architecture notes
- `troubleshooting/` — Known issues and solutions

## Handling Errors

- If a note is not found, search for it by keywords instead of exact title
- If the project parameter is missing, call `list_memory_projects()` and ask the user
- Forward references (relations to non-existent notes) are not errors — they resolve automatically when the target is created

## Answering Provenance Questions

When a user asks where information comes from, or wants to verify a claim from the knowledge base:

1. **Show the note** — Name the note title and project. Provide the permalink or a `read_note()` call so the user can inspect it directly.
2. **Show sources** — Read the note's `source:` frontmatter field and `## Sources` section. Present clickable URLs so the user can navigate to the original page or file.
3. **Show attribution** — Run `git blame` on the note's markdown file to show who added the content and when.

If a note has no `source:` field or `## Sources` section, say so — the information was likely captured directly during a work session.

## Destructive Actions

Always confirm with the user before calling `delete_note` or `move_note`. These actions modify the filesystem.

## Observations

- [principle] Always start sessions with project discovery via list_memory_projects() #workflow
- [principle] Search before creating to avoid duplicate notes #deduplication
- [principle] Use progressive elaboration — build knowledge incrementally over sessions #methodology
- [principle] Always confirm destructive actions with the user #safety
- [technique] Use edit_note with append operation to enrich existing notes #editing
- [technique] Use exact entity titles in relation wiki-links for reliable graph connections #linking
- [technique] Maintain consistent folder organization within each project #organization
- [requirement] Every note should have at least 3–5 observations and 2–3 relations #quality
- [requirement] Always pass the project parameter to every tool call #api-usage
- [gotcha] Forward references are not errors — they resolve when the target note is created #relations
- [gotcha] Avoid overusing generic `relates_to` — use specific relation types #precision
- [convention] When users say "kb", "knowledge", "notes", "memory", or "knowledge-base", assume Basic Memory #terminology
- [requirement] When asked where information comes from, show the note, source URLs, and git blame attribution #provenance

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[MCP Tools for AI Agents]]
- relates_to [[Knowledge Format]]
- relates_to [[Observations and Relations]]
- relates_to [[Semantic Search]]
- relates_to [[Ingestion Guide]]
