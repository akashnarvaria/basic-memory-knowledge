---
title: MCP Tools for AI Agents
type: note
permalink: personal-knowledge/basic-memory-guide/mcp-tools-for-ai-agents
tags:
- basic-memory
- mcp-tools
- api-reference
- ai-agent
- discovery
---

# MCP Tools for AI Agents

Complete reference of Basic Memory MCP tools available to AI assistants (Claude, Claude Code, Cursor, etc.). All tools require an explicit `project` parameter unless default_project_mode is enabled.

## Discovery Workflow

When starting a new conversation, follow this sequence to orient yourself:

1. **List projects**: `list_memory_projects()` — shows all available projects
2. **Read MANIFEST**: `read_note("MANIFEST", project="<project-name>")` — load the entry point for each relevant project
3. **Browse structure**: `list_directory(project="<project-name>", depth=2)` — see folders and note titles
4. **Search for topics**: `search_notes(query="topic", project="<project-name>")` — semantic search across all content
5. **Read specific notes**: `read_note(identifier="Note Title", project="<project-name>")` — full note with observations and relations
6. **Traverse the graph**: `build_context(url="memory://folder/note", project="<project-name>", depth=2)` — follow relations to related notes

## Content Management Tools

### write_note

Create a new note. If the note already exists, pass `overwrite=True` to replace it.

Parameters:
- `title` (required) — Note title
- `content` (required) — Markdown content including observations and relations sections
- `directory` (required) — Destination folder
- `project` (required) — Target project
- `tags` (optional) — List of tags
- `note_type` (optional) — Entity type (default: "note")
- `overwrite` (optional) — Replace existing note if True

### read_note

Read a note with its knowledge graph context (observations, relations, metadata).

Parameters:
- `identifier` (required) — Note title, folder/title, permalink, or memory:// URL
- `project` (required) — Target project
- `page` / `page_size` (optional) — Pagination for large notes

### edit_note

Edit an existing note incrementally without rewriting the whole thing.

Operations:
- `append` — Add content to the end
- `prepend` — Add content to the beginning
- `find_replace` — Replace specific text (use `expected_replacements` to verify match count)
- `replace_section` — Replace a markdown section by heading

### move_note

Move a note to a new folder. Relations are preserved, folders are created automatically.

### delete_note

Delete a note from the knowledge base. Always confirm with the user before calling this.

### view_note

View a note as a formatted artifact for display purposes.

### read_content

Read raw file content by path or permalink.

## Search and Discovery Tools

### search_notes

Search across the entire knowledge base with multiple modes and filters.

Key parameters:
- `query` (optional) — Search text (semantic by default)
- `search_type` (optional) — "text", "vector", or hybrid (default)
- `project` (optional) — Target project. Omit for cross-project search.
- `tags` (optional) — Filter by tags
- `note_types` (optional) — Filter by frontmatter `type` field (e.g., "note", "spec", "decision")
- `entity_types` (optional) — Filter by graph item type: "entity", "observation", or "relation"
- `metadata_filters` (optional) — Filter by custom frontmatter fields
- `after_date` (optional) — Date filter
- `page` / `page_size` (optional) — Pagination (default page_size=10)

### build_context

Navigate the knowledge graph starting from a memory:// URL. Returns the note plus related notes at configurable depth.

Parameters:
- `url` (required) — memory:// URL (e.g., "memory://folder/note", "memory://note-title", "memory://folder/*")
- `project` (required) — Target project
- `depth` (optional) — Graph traversal depth (default: 1). Use 2 for broader context.
- `timeframe` (optional) — Time window (e.g., "7d", "1 week", "2 days ago")
- `max_related` (optional) — Maximum related notes to return (default: 10)

### recent_activity

Get recent changes across one or all projects.

Parameters:
- `timeframe` (optional) — e.g., "7d", "24h", "last week"
- `project` (optional) — Specific project or omit for all projects

### list_directory

Browse folder contents with depth control.

Parameters:
- `dir_name` (optional) — Directory path (default: "/")
- `depth` (optional) — Depth of listing (default: 1)
- `project` (optional) — Target project
- `file_name_glob` (optional) — Filter by file name pattern

## Project Management Tools

### list_memory_projects

List all available projects with their metadata. No project parameter needed.

### create_memory_project

Create a new project.

Parameters:
- `project_name` (required) — Unique project name
- `project_path` (required) — Filesystem path

### delete_project

Remove a project from configuration. Does NOT delete files on disk.

## Project Parameter Rules

Most tools require an explicit `project` parameter. Cross-project tools (no project needed): `list_memory_projects`, `recent_activity` (when checking all projects).

## Observations

- [requirement] All content management tools require an explicit project parameter #api-usage
- [technique] Start every session with list_memory_projects() then read the MANIFEST for orientation #discovery
- [technique] Use search_notes for finding information by topic or concept #search
- [technique] Use build_context to follow the knowledge graph from a starting note #navigation
- [technique] Use edit_note with append/prepend for incremental updates instead of rewriting #editing
- [technique] Use read_note with memory:// URLs, titles, or folder/title paths #reading
- [fact] write_note requires overwrite=True to replace an existing note #api-behavior
- [fact] delete_note and move_note are destructive — always confirm with the user first #safety
- [fact] Forward references in relations resolve automatically when target notes are created #relations
- [fact] build_context depth=1 gets immediate connections; depth=2 gets two levels #graph-traversal
- [fact] search_notes supports text, vector and hybrid (default) search modes #search
- [fact] Cross-project tools: list_memory_projects, recent_activity (without project param) #api-scope
- [principle] Always search before creating to avoid duplicate notes #best-practice
- [principle] Always confirm destructive actions (delete, move) with the user #safety

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[Memory URLs]]
- relates_to [[Semantic Search]]
- relates_to [[Best Practices for AI Agents]]
- relates_to [[Knowledge Format]]
