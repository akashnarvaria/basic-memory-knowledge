---
title: Memory URLs
type: note
permalink: personal-knowledge/basic-memory-guide/memory-urls
tags:
- basic-memory
- memory-urls
- addressing
- navigation
---

# Memory URLs

Memory URLs (`memory://`) are the addressing scheme for referencing notes in Basic Memory. They are used in tool calls like `build_context` and `read_note`.

## URL Formats

### By Title or Permalink

```
memory://authentication-design
memory://my-note-title
```

Underscores are automatically converted to hyphens: `memory://my_note` finds `my-note`.

### By Folder and Title

```
memory://specs/authentication-system
memory://decisions/database-choice
```

### By File Path

```
memory://project/authentication.md
```

### Wildcard Patterns

```
memory://auth*               # All notes starting with "auth"
memory://specs/*             # All notes in the specs folder
memory://architecture/*      # All notes in architecture folder
```

## Usage in Tools

### build_context

The primary consumer of memory URLs. Traverses the knowledge graph starting from the referenced note.

```
build_context(url="memory://specs/auth", project="<project-name>", depth=2)
```

- `depth=1` — Immediate connections only (default)
- `depth=2` — Two levels of relations
- `depth=3+` — Comprehensive but may be slow for large graphs

### read_note

Also accepts memory URLs as the identifier parameter:

```
read_note(identifier="memory://specs/auth", project="<project-name>")
```

## Valid Characters

Memory URLs support: letters, numbers, hyphens, underscores, forward slashes.

Avoid: double slashes (//), angle brackets (<>), quotes, pipes (|).

## Observations

- [fact] Memory URLs use the `memory://` scheme to address notes #addressing
- [fact] Notes can be referenced by title, permalink, folder/title, or file path #flexibility
- [fact] Wildcards (`*`) match multiple notes in a folder or by prefix #patterns
- [fact] Underscores are auto-converted to hyphens when resolving URLs #normalization
- [technique] Use `memory://folder/*` with build_context to load all notes in a folder #bulk-loading
- [technique] Use `memory://note-title` for quick access to a specific note #navigation
- [gotcha] Avoid double slashes, angle brackets, quotes and pipes in URLs #validation

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[MCP Tools for AI Agents]]
- relates_to [[Knowledge Format]]
