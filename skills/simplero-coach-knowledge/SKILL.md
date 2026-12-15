---
name: simplero-coach-knowledge
description: Search, read, and update the user's Simplero.Coach knowledge base (sources, wiki memory, Inbox), search past Coach conversations, and read Simplero Chat messages on simplero.chat.
---

# Simplero.Coach Knowledge, Inbox & Chat

Use this workflow when a user asks to recall notes, documents, saved links, wiki memory, past Coach chats, or Simplero Chat messages — or asks to save new knowledge into Simplero.Coach.

## Choose the Right Tool Family

| Surface | Tools | Access | When to use |
| :--- | :--- | :--- | :--- |
| **Coach Sources** | `sources--search`, `sources--read`, `sources--create`, `sources--update` | Read / Write | Documents, uploaded files, notes, and pages saved in the user's personal knowledge base. |
| **Coach Wiki Memory** | `wiki--index`, `wiki--search`, `wiki--read`, `wiki--write` | Read / Write | Synthesized evergreen knowledge organized by slug and category (`frameworks`, `customers`, `patterns`, `sessions`, `people`, `competitors`, `metrics`, `contradictions`). |
| **Coach Inbox** | `inbox--search`, `inbox--save` | Read / Write | Quick captures, links, voice memos, to-dos, and `interesting` items saved from Capture app, share sheet, or chat. |
| **Past Coach Chats** | `conversations--list`, `conversations--search`, `conversations--read` | Read-only | Prior AI conversations with Simplero.Coach. |
| **Simplero Chat** | `chats--list`, `chats--search`, `chats--read` | Read-only | Messages with real people (DMs, group chats, customer chats) on `simplero.chat`. |

## Research & Recall Workflow

1. **Start broad with wiki + sources:**
   - Call `wiki--index` (optionally filtered by `path` or `category`) to map existing memory, then `wiki--search` or `wiki--read` by `slug`. Follow `see_also` and `backlinks` for connected context.
   - Call `sources--search` (semantic vector search) to locate relevant documents, then `sources--read` with `source_id` when full text is needed.
2. **Check the Coach Inbox:**
   - Use `inbox--search` for exact keyword matching or listing a queue (`list`: `inbox`, `todo`, `done`, `archived`, or a label like `interesting`).
   - If keyword search misses, fall back to `sources--search` with `scope: "inbox"` for semantic matching, then `sources--read` for full content.
3. **Check past conversations & human chats separately:**
   - For prior AI discussions: `conversations--search` (semantic) or `conversations--list` (supports `since_count` + `since_unit` word like `"day"`/`"week"`, `starred`, `archived`), followed by `conversations--read`. When citing a found conversation, link it inline using its returned `url` field (never invent URLs).
   - For human messages on `simplero.chat`: `chats--list` (supports `unread`, `archived`, `before` pagination), `chats--search` (exact text match), and `chats--read` (never marks messages as read).

## Writing Rules (Strict)

- **Only write on explicit request** for `sources--create` and `inbox--save` — never create sources or add Inbox items unprompted.
- **Read before updating a source:** `sources--update` replaces the full `text` (and/or `title`), so always call `sources--read` first and submit the complete updated markdown/HTML.
- **Inbox lists:** Use `list: "inbox"` (default) for items the user should review/act on, and `list: "interesting"` for reference items to keep without action. Saving a bare URL automatically fetches and stores that page.
- **Wiki writes (`wiki--write`):** Save durable insights, frameworks, or syntheses worth reusing in future sessions; use lowercase hyphenated slugs (folder paths like `projects/acme` are supported) and a valid `category`.
- **Never claim a save succeeded** unless the write tool returned `success: true`.
