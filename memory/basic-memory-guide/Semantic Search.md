---
title: Semantic Search
type: note
permalink: personal-knowledge/basic-memory-guide/semantic-search
tags:
- basic-memory
- semantic-search
- vector-search
- text-search
- hybrid-search
- indexing
---

# Semantic Search

Basic Memory indexes notes two ways: by exact words (text search) and by meaning (vector search). Search updates incrementally as notes change.

## Search Modes

### Text Search

Keyword-based search. Finds notes containing exact words. Supports boolean operators like `AND` and `OR`.

```
search_notes(query="project AND planning", search_type="text", project="<project-name>")
```

Best for: exact terms, names, identifiers, tags.

### Vector Search

Meaning-based search. Compares your query against all indexed content by semantic meaning, not exact words. Searching for "ways to make the frontend faster" finds notes about "React performance optimization" and "bundle size reduction."

```
search_notes(query="ways to make the frontend faster", search_type="vector", project="<project-name>")
```

Best for: conceptual queries when you are not sure what words were used.

### Hybrid Search (Default)

Runs both text and vector search, then combines results. Notes found by both methods rank highest. This is the default mode and covers most cases.

```
search_notes(query="authentication security", project="<project-name>")
```

## Filtering Options

### Tag Search

Search by tag using the `tag:` prefix:

```
search_notes(query="tag:security", project="<project-name>")
search_notes(query="tag:backend AND tag:api", project="<project-name>")
```

### Metadata Filters

Filter by note properties like status, tags, or custom frontmatter fields:

```
search_notes(metadata_filters={"status": "in-progress"}, project="<project-name>")
search_notes(tags=["security"], project="<project-name>")
```

### Note Type Filters

Filter by the `type` field in frontmatter:

```
search_notes(query="authentication", note_types=["spec"], project="<project-name>")
```

### Entity Type Filters

Filter by knowledge graph item type: `entity` (whole notes), `observation`, or `relation`:

```
search_notes(query="JWT tokens", entity_types=["observation"], project="<project-name>")
```

### Date Filters

Filter by date:

```
search_notes(query="api", after_date="2025-01-01", project="<project-name>")
```

### Combining Filters

Text/meaning search and property filters can be combined:

```
search_notes(query="error handling", note_types=["spec"], metadata_filters={"status": "active"}, project="<project-name>")
```

## How Indexing Works

Notes are broken into chunks before indexing, following the note's structure:

- **Headers** create chunk boundaries — each section becomes its own chunk
- **Observations** are indexed individually
- **Relations** are indexed individually
- **Prose paragraphs** are merged into chunks of ~900 characters with ~120 character overlap

This means a search for "water temperature for brewing" can find the specific observation about water temperature rather than the entire note.

## Result Ranking

In hybrid mode, results found by both keyword and meaning match rank highest. The dominant signal (whichever scored higher) is preserved, and the weaker signal adds a 30% bonus.

## Configuration

Key settings (all have sensible defaults):

- `semantic_min_similarity` — Minimum similarity threshold (default: 0.55). Higher = fewer but more relevant results. Lower = more but looser results.
- Default embedding provider: FastEmbed (local, free, no API key needed)
- Alternative: OpenAI embeddings (requires API key, higher dimensions)

## Reindexing

Reindex when switching embedding providers/models, after a database reset, or to troubleshoot:

```bash
bm reindex              # Rebuild both search index and embeddings
bm reindex --embeddings # Rebuild only vector embeddings
bm reindex --search     # Rebuild only full-text search index
bm reindex -p my-project # Reindex a specific project
```

## Observations

- [fact] Basic Memory supports three search modes: text, vector and hybrid (default) #search
- [fact] Hybrid search combines keyword precision with semantic meaning-based recall #search
- [fact] Notes are chunked by headers, observations, relations and prose before indexing #indexing
- [fact] Each observation is indexed individually enabling fact-level search precision #indexing
- [fact] Default embedding provider is FastEmbed which runs locally with no API key #configuration
- [fact] The minimum similarity threshold defaults to 0.55 and can be tuned #configuration
- [technique] Use text search for exact terms and identifiers #search-strategy
- [technique] Use vector search for conceptual queries when exact words are unknown #search-strategy
- [technique] Use hybrid search (default) for most queries — it covers both cases #search-strategy
- [technique] Combine query text with filters (tags, note_types, metadata, dates) for precise results #filtering
- [technique] Use entity_types=["observation"] to search at the fact level rather than note level #filtering
- [technique] Lower min_similarity to 0.3 for broader exploratory results #tuning

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[Observations and Relations]]
- relates_to [[MCP Tools for AI Agents]]
