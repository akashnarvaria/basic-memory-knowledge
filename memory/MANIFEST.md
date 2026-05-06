---
title: MANIFEST
type: manifest
permalink: personal-knowledge/manifest
tags:
- manifest
- entry-point
- personal-knowledge
---

# Personal Knowledge Base

Top-level knowledge base for any developer, team, or organization. Contains Basic Memory usage guides, auto-capture protocols, and a registry of all available knowledge bases.

This is the first knowledge base every agent should read. It teaches you how to use the knowledge system and how to discover project-specific knowledge.

## Discovery Protocol

Follow these steps at the start of every session:

1. You have already found this MANIFEST via `list_memory_projects()` and `read_note("MANIFEST", project="personal-knowledge")`. Good.
2. Read the Knowledge Base Registry to discover other available knowledge bases:
   ```
   read_note("registry/Knowledge Base Registry", project="personal-knowledge")
   ```
3. For each knowledge base relevant to your current work, read its MANIFEST:
   ```
   read_note("MANIFEST", project="<project-name>")
   ```
4. Follow the instructions in each MANIFEST for what to load and when.

## CLAUDE.md Migration Check

After completing the discovery protocol, check whether the current repo's CLAUDE.md includes the Knowledge Discovery bootstrapping block. Look for `list_memory_projects()` or `read_note("MANIFEST", project="personal-knowledge")` in the file.

**If the bootstrapping block is missing:**

1. Inform the user that this repo's CLAUDE.md does not yet use the layered knowledge system
2. Suggest adding the Knowledge Discovery block from the template:
   ```
   read_note("templates/CLAUDE.md Template", project="personal-knowledge")
   ```
3. Offer to update the CLAUDE.md — merge the bootstrapping block with any existing project-specific content (do not discard existing instructions)
4. Ask the user: "Should the domain knowledge in this repo be captured in an existing knowledge base? If so, which one?" — then check the Knowledge Base Registry for a match. If none fits, suggest creating a new knowledge base using the MANIFEST template.

## Auto-Capture: Record Knowledge as You Work

Proactively capture decisions, facts, patterns, gotchas, and conventions as they occur during work sessions. Read the full protocol:

```
read_note("guides/Auto-Capture Protocol", project="personal-knowledge")
```

Key rules:
- Capture immediately when an insight occurs, not at the end of the session
- Write to the most relevant knowledge base for the domain
- When unsure whether something is worth recording, ask the user
- Always search before creating to avoid duplicates
- Use structured observations: `[decision]`, `[fact]`, `[pattern]`, `[gotcha]`, `[convention]`, `[lesson]`

## Directory Overview

| Directory | Content |
|-----------|---------|
| `basic-memory-guide/` | How to use Basic Memory: note format, observations, relations, search, MCP tools, best practices |
| `guides/` | Operational guides: auto-capture protocol, ingestion guide |
| `registry/` | Knowledge base registry: all available KBs with scope and setup instructions |
| `reference/` | Glossary of abbreviations and terms for your domain |
| `templates/` | Templates for CLAUDE.md and MANIFEST notes in new projects |

## When You Need to Learn Basic Memory

If you are unfamiliar with Basic Memory tools or need a refresher on note format, observation syntax, relation types, or search capabilities:

```
read_note("basic-memory-guide/Basic Memory Guide Index", project="personal-knowledge")
```

## Observations

- [requirement] Every agent session must start by reading this MANIFEST #workflow
- [requirement] Agents must follow the Auto-Capture Protocol to record knowledge during work #auto-capture
- [principle] Knowledge bases are layered: top-level (this) → team → project (CLAUDE.md) #architecture
- [principle] More specific layers override broader ones when instructions conflict #override
- [convention] Each knowledge base has its own MANIFEST as an entry point #discovery
- [convention] Write captured knowledge to the most relevant KB, not to this top-level KB #routing
- [requirement] Check if the current repo's CLAUDE.md has the bootstrapping block and offer to migrate if missing #migration

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[Auto-Capture Protocol]]
- relates_to [[Knowledge Base Registry]]
- relates_to [[CLAUDE.md Template]]
- relates_to [[MANIFEST Template]]
