---
title: Ingestion Guide
type: guide
permalink: personal-knowledge/guides/ingestion-guide
tags:
- ingestion
- workflow
- git
- confluence
- web
- guide
---

# Ingestion Guide

How to ingest content from external sources (git repositories, Confluence pages, web pages, etc.) into a Basic Memory knowledge base. These instructions apply to any knowledge base.

## Principles

- **Incremental ingestion** — Always check the relevant ingestion registry before ingesting. Compare the recorded state (commit SHA, page version) against the current state and only process what changed.
- **Track every source** — Record the source, version/commit, date, and affected notes for every ingestion. This enables future incremental runs.
- **One registry per source type** — Each knowledge base should maintain a Git Repository Ingestion Registry and/or a Confluence Ingestion Registry as needed.

## Source Tracking in Notes

Every note created or updated from an external source **must** record where the information came from, so users can navigate to the original.

### Required elements

1. **`source:` frontmatter field** — the canonical source URL (single string). Enables programmatic search via `metadata_filters`.
2. **`## Sources` section** — placed before `## Observations`. Contains clickable markdown links. Required for all ingested notes.
3. **Source-type tag** — add one of: `confluence-source`, `git-source`, `web-source`.

### Frontmatter example

```yaml
tags:
- architecture
- git-source
source: https://github.com/<org>/<repo>/blob/<commit>/path/to/file.md
```

### Sources section example (single source)

```markdown
## Sources

- [Component Overview — GitHub](https://github.com/<org>/<repo>/blob/<commit>/docs/overview.md)
```

### Sources section example (merged from multiple sources)

When a note is created by merging content from multiple pages or files, set `source:` to the primary URL and list all sources:

```markdown
## Sources

- [Auth Design v1 — Confluence](https://your-org.atlassian.net/wiki/spaces/ENG/pages/12345) — primary
- [Auth Design v2 — Confluence](https://your-org.atlassian.net/wiki/spaces/ENG/pages/12346) — merged
```

### URL patterns by source type

| Source type | URL pattern | When to use |
|------------|-------------|-------------|
| GitHub file | `https://github.com/{org}/{repo}/blob/{commit}/{path}` | Note derived from specific file(s) |
| GitHub directory | `https://github.com/{org}/{repo}/tree/{commit}/{dir}` | Note derived from multiple files in one directory |
| GitHub repo | `https://github.com/{org}/{repo}/tree/{commit}` | Note is a high-level repo overview only |
| Confluence | `https://{site}/wiki/spaces/{space}/pages/{pageId}` | Confluence page source |
| Web page | Full URL as-is | External documentation or reference |

When a note is derived from specific source files, **always link to those files**, not the repo root.

## Git Repository Ingestion

### First-time ingestion

1. Clone or access the repository
2. Read the relevant files and create/update knowledge base notes
3. For each note, add `source:` frontmatter, `## Sources` section, and `git-source` tag
4. Record the ingestion in the Git Repository Ingestion Registry:
   - Repository name
   - Remote URL
   - Branch
   - Full commit SHA at time of ingestion
   - Ingestion date
   - List of notes affected

### Incremental ingestion

1. Look up the repository in the Git Repository Ingestion Registry
2. Run `git log <recorded_commit>..HEAD --oneline` to see what changed since last ingestion
3. Run `git diff <recorded_commit>..HEAD --stat` to identify changed files
4. Focus ingestion on changed/added files only
5. Update affected knowledge base notes (update `source:` URL to new commit if needed)
6. Update the registry row with the new commit SHA and date

### Registry table format

| Repository | Remote | Branch | Commit at Ingestion | Ingestion Date | Notes Affected |
|-----------|--------|--------|---------------------|----------------|----------------|
| example-repo | github.com/org/example-repo | main | `abc123...` | 2025-01-15 | Note A, Note B |

## Confluence Ingestion

### First-time ingestion

1. Identify the Confluence space and root page
2. Traverse the page tree (use `getConfluencePageDescendants` or equivalent MCP tool)
3. Read each page and create/update knowledge base notes
4. For each note, add `source:` frontmatter, `## Sources` section, and `confluence-source` tag
5. Record each page in the Confluence Ingestion Registry:
   - Page ID
   - Title
   - Last modified date
   - Ingestion status and target note

### Incremental ingestion

1. Look up the page tree in the Confluence Ingestion Registry
2. Compare last modified dates against the registry to find updated pages
3. Check for new pages not yet in the registry
4. Focus ingestion on changed/added pages only
5. Update affected knowledge base notes (preserve existing `source:` and `## Sources`)
6. Update the registry entries with new dates

### Registry table format

| Page ID | Title | Last Modified | Ingested |
|---------|-------|--------------|----------|
| 1234567 | Example Page | 2025-01-15 | Yes (new: Example Note) |

### What to skip

- Whiteboard-type pages
- Empty container pages with no content
- Pages marked as draft (unless explicitly requested)

## Web Page Ingestion

For ingesting content from external web pages or documentation sites:

1. Fetch the page content
2. Extract the meaningful content (ignore nav, headers, footers)
3. Create a note with `source:` set to the full URL and `web-source` tag
4. Record in a Web Sources registry if you plan to re-check for updates

## Naming Conventions During Ingestion

- Update outdated product or team names to current names during ingestion
- Each knowledge base should document its own naming conventions

## Observations

- [requirement] Always check the ingestion registry before ingesting to enable incremental updates #incremental
- [requirement] Record every ingestion with source, version, date, and affected notes #tracking
- [pattern] Incremental git ingestion: diff against last recorded commit SHA to find changes #git
- [pattern] Incremental Confluence ingestion: compare last modified dates against registry #confluence
- [convention] One ingestion registry per source type per knowledge base #organization
- [convention] Skip whiteboards, empty containers, and drafts during Confluence ingestion #filtering
- [convention] Update outdated product/team names to current names during ingestion #naming
- [requirement] Every ingested note must have a source: frontmatter field and ## Sources section with clickable link(s) #source-tracking
- [convention] Tag ingested notes with source type: confluence-source, git-source, or web-source #source-tracking
- [convention] When presenting KB information to users, include the source URL for verification #source-tracking

## Relations

- part_of [[MANIFEST]]
- relates_to [[Auto-Capture Protocol]]
- relates_to [[Knowledge Format]]
- relates_to [[Best Practices for AI Agents]]
