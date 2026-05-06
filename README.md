# personal-knowledge

A generic, plug-and-play knowledge base template for any developer, team, or organization using [Basic Memory](https://github.com/basicmachines-co/basic-memory) with Claude Code (or any MCP-compatible AI assistant).

## What Is This?

This repository is a **starter template** for a Basic Memory knowledge base. Fork it, customize it, and use it as your own persistent AI memory across any project or organization.

Basic Memory stores knowledge as plain markdown files, builds a semantic knowledge graph from observations and relations, and exposes it to AI assistants via MCP (Model Context Protocol). Knowledge persists across sessions — your AI assistant remembers everything you teach it.

## Structure

```
personal-knowledge/
├── README.md                  ← This file
├── CLAUDE.md                  ← AI session bootstrap (copy into any project)
├── memory/                    ← All knowledge lives here
│   ├── MANIFEST.md            ← Entry point — agents load this first
│   ├── basic-memory-guide/    ← How to use Basic Memory (format, tools, search)
│   │   ├── Basic Memory Guide Index.md
│   │   ├── Knowledge Format.md
│   │   ├── Observations and Relations.md
│   │   ├── MCP Tools for AI Agents.md
│   │   ├── Semantic Search.md
│   │   ├── Memory URLs.md
│   │   └── Best Practices for AI Agents.md
│   ├── guides/                ← Operational guides
│   │   ├── Auto-Capture Protocol.md
│   │   └── Ingestion Guide.md
│   ├── reference/             ← Glossary and terminology for your domain
│   │   └── Glossary.md
│   ├── registry/              ← Registry of all your knowledge bases
│   │   └── Knowledge Base Registry.md
│   └── templates/             ← Reusable templates
│       ├── CLAUDE.md Template.md
│       └── MANIFEST Template.md
```

## Quick Start

### 1. Clone or fork this repo

```bash
git clone https://github.com/<your-username>/personal-knowledge.git ~/git/personal-knowledge
```

### 2. Install Basic Memory

```bash
pip install basic-memory
```

See the [Basic Memory documentation](https://github.com/basicmachines-co/basic-memory) for full installation options.

### 3. Configure Basic Memory as an MCP server

Add the following to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "mcpServers": {
    "basic-memory": {
      "command": "uvx",
      "args": ["basic-memory", "mcp"]
    }
  }
}
```

### 4. Register this repo as a Basic Memory project

In your Claude Code session, run:

```
create_memory_project("personal-knowledge", "/Users/<your-username>/git/personal-knowledge/memory")
```

Or via the Basic Memory CLI:

```bash
bm project add personal-knowledge /Users/<your-username>/git/personal-knowledge/memory
```

### 5. Bootstrap any project

Copy `CLAUDE.md` from this repo into any project repository. The Knowledge Discovery block instructs the AI to load this knowledge base at the start of every session.

## How AI Agents Use This

At the start of every session, a properly configured AI agent will:

1. Call `list_memory_projects()` to discover available knowledge bases
2. Read `MANIFEST` from this project for top-level instructions
3. Load any other registered knowledge bases relevant to the current work
4. Follow the Auto-Capture Protocol to record new insights during the session

## Creating Additional Knowledge Bases

This repo is your **top-level** knowledge base. For project-specific or team-specific knowledge, create additional Basic Memory projects using the same structure (a `memory/` folder with a `MANIFEST.md`). Register each one in `memory/registry/Knowledge Base Registry.md`.

## Customizing

| What to change | Where |
|----------------|-------|
| Entry point instructions for agents | `memory/MANIFEST.md` |
| Your domain glossary | `memory/reference/Glossary.md` |
| Registry of other KBs | `memory/registry/Knowledge Base Registry.md` |
| Template for new projects | `memory/templates/CLAUDE.md Template.md` |
| Template for new team KBs | `memory/templates/MANIFEST Template.md` |

## Why This Approach?

- **Plain markdown** — No lock-in. Edit in any text editor, Obsidian, or IDE.
- **Git-backed** — Full version history. Branch, review, and collaborate like code.
- **Self-hosted** — All data stays on your machine. No cloud required.
- **Semantic search** — Find knowledge by meaning, not just keywords.
- **Graph-connected** — Notes link to each other; the AI navigates the graph.
- **Session-persistent** — Knowledge survives conversation resets.
