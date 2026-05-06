---
title: Basic Memory Guide Index
type: note
permalink: personal-knowledge/basic-memory-guide/basic-memory-guide-index
tags:
- basic-memory
- index
- getting-started
- documentation
---

# Basic Memory Guide Index

Entry point for understanding and using Basic Memory — a knowledge base system that stores information as plain markdown files and builds a semantic knowledge graph from them. Basic Memory is self-hosted locally.

## What is Basic Memory

Basic Memory is a shared knowledge base between humans and AI assistants. Everything is stored as plain markdown files on the local machine. Files can be opened in any text editor, tracked with git, browsed in Obsidian, or backed up however you like. You own your data completely.

The system works through the Model Context Protocol (MCP), giving AI assistants (Claude, Claude Code, Cursor, etc.) direct read/write access to a persistent knowledge graph that survives across sessions.

## How to Discover Information

When starting a new conversation with access to Basic Memory tools, follow this sequence:

1. Call `list_memory_projects()` to see all available projects
2. Call `read_note("MANIFEST", project="<project-name>")` to load the entry point for each relevant project
3. Call `list_directory(project="<project-name>", depth=2)` to see the folder structure and note titles
4. Use `search_notes(query="topic", project="<project-name>")` for semantic/keyword search
5. Use `read_note(identifier="Note Title", project="<project-name>")` to read specific notes
6. Use `build_context(url="memory://folder/note", project="<project-name>")` to follow the knowledge graph and find related notes

## Key Concepts

The knowledge base is built on three pillars: a standard markdown format with YAML frontmatter, structured observations (categorized facts), and relations (typed links between notes using `[[wiki-link]]` syntax). Together these create a searchable, connected knowledge graph.

## Guide Index

| Guide | What It Covers |
|-------|---------------|
| [[Knowledge Format]] | Note structure, frontmatter, observations syntax, relations syntax |
| [[Observations and Relations]] | Deep dive into observation categories and relation types |
| [[MCP Tools for AI Agents]] | Complete tool reference: write, read, edit, search, build_context |
| [[Semantic Search]] | Text, vector, and hybrid search modes; filtering options |
| [[Memory URLs]] | `memory://` addressing scheme for referencing notes |
| [[Best Practices for AI Agents]] | Guidelines for high-quality, discoverable knowledge graphs |

## Observations

- [fact] Basic Memory stores all knowledge as plain markdown files on the local filesystem #architecture
- [fact] The system uses MCP (Model Context Protocol) for AI assistant integration #integration
- [fact] Knowledge persists across sessions enabling conversation continuity #persistence
- [fact] The knowledge graph is built from observations and relations inside notes #knowledge-graph
- [technique] Always call list_memory_projects() at the start of a conversation to discover available projects #discovery
- [technique] Read the MANIFEST note in each relevant project for navigation instructions #discovery
- [technique] Use list_directory with depth=2 to get an overview of a project's structure #discovery
- [technique] Use search_notes for semantic search across the knowledge base #search
- [technique] Use build_context with memory:// URLs to traverse the knowledge graph #navigation
- [technique] Always pass the project parameter to every tool call #api-usage
- [principle] Search before creating to avoid duplicate notes #best-practice
- [principle] Every note should have observations and relations for maximum discoverability #best-practice

## Relations

- part_of [[MANIFEST]]
- part_of [[Knowledge Format]]
- part_of [[Observations and Relations]]
- part_of [[Memory URLs]]
- part_of [[Semantic Search]]
- part_of [[MCP Tools for AI Agents]]
- part_of [[Best Practices for AI Agents]]
