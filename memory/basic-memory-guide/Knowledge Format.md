---
title: Knowledge Format
type: note
permalink: personal-knowledge/basic-memory-guide/knowledge-format
tags:
- basic-memory
- knowledge-format
- markdown
- frontmatter
- syntax
---

# Knowledge Format

Basic Memory stores knowledge as plain markdown files with simple patterns that create a searchable, connected knowledge graph.

## Note Structure

Every note follows this structure:

```markdown
---
title: Note Title
type: note
tags: [tag1, tag2]
permalink: note-title
---

# Note Title

## Observations
- [category] Content of the observation #optional-tag

## Relations
- relation_type [[Target Note Title]]
```

## Frontmatter

The YAML block at the top of each file holds metadata:

- **title** — The name of the note. Used for linking and display.
- **type** — What kind of note this is (e.g. `note`, `meeting`, `decision`, `spec`, `person`). You can use any type.
- **tags** — For organization and filtering.
- **permalink** — A stable identifier for this note. Auto-generated from title if not set. Stays the same even if the file is moved.

You can add any custom fields to frontmatter: `status`, `priority`, `author`, `due_date`, etc. The AI can set these automatically, and you can search by them later with metadata filters.

## Observations Section

Observations are individual facts, decisions, or details captured as list items with a category in brackets.

Syntax: `- [category] content #optional-tags`

Categories can be anything that makes sense: `[decision]`, `[fact]`, `[preference]`, `[question]`, `[todo]`, `[risk]`, `[idea]`, `[technique]`, `[requirement]`, `[insight]`, `[problem]`, `[solution]`, `[status]`, `[gotcha]`, `[principle]`, `[approach]`, `[constraint]`, `[convention]`, `[lesson]`, `[pattern]`.

Each observation is indexed individually. When searching, Basic Memory can surface the specific fact you need rather than pointing at a whole document.

## Relations Section

Relations link notes together using `[[wiki-link]]` syntax. The word before the link becomes the relationship type.

Syntax: `- relation_type [[Target Note Title]]`

Common relation types: `relates_to`, `implements`, `depends_on`, `extends`, `part_of`, `contrasts_with`, `leads_to`, `caused_by`, `requires`, `inspired_by`, `blocks`, `supersedes`.

You can also use inline wiki-links anywhere in the document body to create relations.

Relations can link to notes that do not exist yet (forward references). When those notes are created later, the connections resolve automatically.

## File Organization

Organize files however you want — flat folders, nested hierarchies, topic-based groupings. The knowledge graph is built from the content of notes (observations and relations), not from where they sit on disk.

## Entity Types

Each note is an entity in the knowledge graph. Common entity types set via the `type` frontmatter field: `note` (default), `person`, `project`, `meeting`, `decision`, `spec`.

## Observations

- [fact] Notes are plain markdown files with YAML frontmatter #format
- [fact] Frontmatter supports title, type, tags, permalink and custom fields #frontmatter
- [fact] Observations use bracket syntax: `- [category] content #tag` #syntax
- [fact] Relations use wiki-link syntax: `- relation_type [[Target]]` #syntax
- [fact] Each observation is individually indexed for precise search results #search
- [fact] Permalinks are auto-generated from titles and remain stable even if files move #permalinks
- [fact] Forward references resolve automatically when the target note is created later #relations
- [technique] Use any category name that makes sense for what you are capturing #flexibility
- [technique] Use any relation type that describes the connection #flexibility
- [technique] Add inline wiki-links anywhere in the document body for additional relations #relations
- [principle] The knowledge graph is built from content, not folder structure #architecture

## Relations

- part_of [[Basic Memory Guide Index]]
- relates_to [[Observations and Relations]]
- relates_to [[Memory URLs]]
