---
title: Knowledge Base Registry
type: registry
permalink: personal-knowledge/registry/knowledge-base-registry
tags:
- registry
- knowledge-bases
- discovery
- setup
---

# Knowledge Base Registry

All available knowledge bases. Use this to discover which knowledge is available and how to access it.

## Available Knowledge Bases

| Project Name | Scope | When to Use |
|-------------|-------|-------------|
| `personal-knowledge` | Top-level: Basic Memory guides, auto-capture protocol, KB registry, templates | Always — read MANIFEST at the start of every session |

> Add your team or project knowledge bases here as you create them. See "Adding a New Knowledge Base" below.

## Setup Instructions

### personal-knowledge (this knowledge base)

```bash
git clone https://github.com/<your-username>/personal-knowledge.git ~/git/personal-knowledge
```

Register with Basic Memory:
```
create_memory_project("personal-knowledge", "/Users/<username>/git/personal-knowledge/memory")
```

Or via CLI:
```bash
bm project add personal-knowledge /Users/<username>/git/personal-knowledge/memory
```

### Example: Adding a Team Knowledge Base

If your team has a separate knowledge base for a product or platform:

```bash
git clone https://github.com/<your-org>/<team>-knowledge.git ~/git/<team>-knowledge
```

Register with Basic Memory:
```
create_memory_project("<team>", "/Users/<username>/git/<team>-knowledge/memory")
```

Entry point: `read_note("MANIFEST", project="<team>")`

## Keeping Knowledge Bases Fresh

Knowledge bases are Git repositories. Pull regularly to stay current:

```bash
cd ~/git/personal-knowledge && git pull
# Repeat for each registered KB
```

Automate this via cron, IDE startup hooks, or agent startup hooks.

## Auto-Provisioning Missing Knowledge Bases

If an agent discovers that a knowledge base listed here is not yet registered locally:
1. Inform the user that the KB is available but not set up
2. Offer to clone and register it using the commands above
3. After registration, read the MANIFEST and proceed

## Adding a New Knowledge Base

When you create a new knowledge base for a project or team:
1. Create a Git repo with a `memory/` directory
2. Add a `MANIFEST.md` in `memory/` using the template:
   ```
   read_note("templates/MANIFEST Template", project="personal-knowledge")
   ```
3. Register as a Basic Memory project
4. Add an entry to this registry

## Observations

- [fact] personal-knowledge is the top-level knowledge base — always load its MANIFEST first #inventory
- [convention] Every knowledge base has a MANIFEST note as its entry point #discovery
- [convention] Knowledge bases are Git repositories with notes in a memory/ subdirectory #structure
- [technique] Use list_memory_projects() to check which KBs are already registered locally #discovery
- [technique] Auto-provision missing KBs by cloning and registering when needed #setup

## Relations

- part_of [[MANIFEST]]
- relates_to [[MANIFEST Template]]
- relates_to [[CLAUDE.md Template]]
