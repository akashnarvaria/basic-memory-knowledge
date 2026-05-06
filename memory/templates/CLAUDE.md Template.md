---
title: CLAUDE.md Template
type: template
permalink: personal-knowledge/templates/claude-md-template
tags:
- template
- claude-md
- bootstrapping
- setup
---

# CLAUDE.md Template

Universal thin-pointer template for CLAUDE.md files. Copy the content below into your project's CLAUDE.md and fill in the placeholders.

---

## Template

```markdown
# <PROJECT_NAME>

## Knowledge Discovery

> **REQUIRED — Do not respond to any user message until this is complete.**

Run at the start of every session:

```
list_memory_projects()
read_note("MANIFEST", project="personal-knowledge")
```

Then follow the discovery protocol in the MANIFEST: read the Knowledge Base Registry, load the MANIFEST of any knowledge base relevant to this project, and follow its instructions.

**If you have not completed this protocol, stop and complete it before proceeding.**

---

## Project Context

- **Repository**: <REPO_NAME>
- **Language**: <LANGUAGE>
- **Build**: <BUILD_COMMAND>
- **Test**: <TEST_COMMAND>
- **Lint**: <LINT_COMMAND>

## Active Work

<CURRENT_INITIATIVES_OR_KNOWN_ISSUES>

## Project-Specific Notes

<ANYTHING_UNIQUE_TO_THIS_REPO>
```

---

## Guidelines

- **Keep it thin.** All reusable knowledge (coding standards, team conventions, patterns) belongs in knowledge bases, not in CLAUDE.md.
- **Project-specific only.** CLAUDE.md should contain only what is unique to this repository: language, tooling, active work, known issues.
- **The discovery block is universal.** The "Knowledge Discovery" section is identical across all repos. Do not modify it.
- **Active work changes often.** Update the "Active Work" section as initiatives start and complete.
- **If you have a team KB**, add it to the discovery block:
  ```
  read_note("MANIFEST", project="<team-kb-name>")
  ```

## Observations

- [convention] The Knowledge Discovery section is identical across all repos #bootstrapping
- [convention] CLAUDE.md contains only project-specific context, not reusable knowledge #thin-pointer
- [principle] Reusable knowledge belongs in knowledge bases, not in static files #architecture

## Relations

- part_of [[MANIFEST]]
- relates_to [[Knowledge Base Registry]]
- relates_to [[MANIFEST Template]]
