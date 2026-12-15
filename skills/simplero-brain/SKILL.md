---
name: simplero-brain
description: Navigate, search, read, edit, and ingest sources into Simplero Company Brains (Personal, Project, and Account Brains) using the brain--* MCP tools.
---

# Simplero Company Brains

Use this workflow when a user asks to browse, search, update, or add material to a **Simplero Brain** (Personal, Project, or Account/Company Brain).

> Note: `brain--*` tools are available whenever the signed-in user has access to at least one Brain, or on a Brain-pinned MCP connection (`https://mcp.simplero.com/mcp/brains/<handle>`).

## Standard Brain Workflow

1. **Discover Brains and read their rules first** (`brain--list`):
   - Returns each Brain's `handle` (e.g. `personal`, `acme/company`, `project:12`), `kind`, your `role` (`read`, `write`, or `manage`), article/source counts, and **`instructions`**.
   - Treat a Brain's `instructions` like an `AGENTS.md` — follow its conventions (folder structure, tone, naming) before making edits.
   - On a Brain-pinned connection, `brain` can be omitted; all `brain--*` calls automatically target that Brain.
2. **Orient before searching or editing:**
   - Call `brain--recent` to see what articles and sources changed recently (and by whom).
   - Call `brain--tree` (with optional `path` and `depth`) to understand the folder hierarchy before creating new slugs.
3. **Search smartly** (`brain--search`):
   - Omit `brain` to search across all accessible Brains, or pass `brain` / `path` / `kinds` (`["article"]`, `["source"]`, or both) to narrow scope.
   - Start with default `mode: "keyword"` (fast, exact terms). Switch to `mode: "hybrid"` when searching conceptually by meaning.
4. **Read full content** (`brain--read`):
   - Open an article by slug (e.g. `people/jane-doe`) or a raw source by ref (`source:123`).
   - Long items support `offset` and `limit` pagination via `next_offset`.
   - Reading an article returns its `version`, outgoing links, backlinks, and source citations.

## Writing & Ingesting Safely

Keep **raw material** and **synthesized knowledge** clearly separated:

- **Ingest raw material with `brain--ingest`** (requires `write` or `manage` role):
  - Pass either `url` (web page, video, or post — fetched and transcribed in the background) **or** `text` (raw notes or transcripts in Markdown), never both.
  - If status is `processing`, tell the user it is fetching in the background and can be read via `brain--read` with the returned `ref` (`source:<id>`) once ready.
- **Write synthesized knowledge with `brain--write`** (requires `write` or `manage` role):
  - **Creating a new article:** provide `slug` (lowercase words joined by `-`, folders separated by `/`), `title`, and `body`. Omit `expected_version`.
  - **Editing an existing article:** ALWAYS call `brain--read` first and pass its `version` as `expected_version`.
    - Prefer `patch: { old_text, new_text }` (where `old_text` matches uniquely) for targeted edits, or `body` for full rewrites (never both).
    - If `brain--write` reports the article changed since you read it, re-read with `brain--read`, merge cleanly, and retry with the new `expected_version`.
  - **Cross-link related articles** using `[[slug]]` wiki links so the knowledge graph stays connected.
