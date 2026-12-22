---
name: simplero-account-ops
description: Discover and manage Simplero business accounts (products, courses, contacts, purchases, lists, broadcasts, landing pages, sites, tags) via /api/v2 and personal /api/v2/me/ data (Captures, Simplero Macros, time entries) using Simplero MCP tools.
---

# Simplero Account Operations (`/api/v2`)

Use this workflow whenever a user asks to inspect, create, update, or troubleshoot anything in their Simplero business account or personal `/api/v2/me/` endpoints.

## Standard Discovery-First Workflow

Always inspect the live schema before calling an unfamiliar endpoint — never guess paths or body shapes:

1. **Identify the account** with `api--interface--list_accounts`.
   - Returns each accessible account's `handle`, `name`, and `hosts` (subdomains + custom domains), ordered by most-recent login first.
   - Match pasted URLs (`https://<handle>.simplero.com/...` or custom domains) against `hosts` to pick the right `account_handle`.
   - If the user administers no accounts, skip `account_handle` and use `/api/v2/me/` paths only.
2. **Find the resource** with `api--interface--list_resources` (returns slugs and usage guidance).
3. **Find the endpoint** with `api--interface--list_endpoints` (filter by `resource`, `method`, or substring query).
4. **Inspect parameters and body shape** with `api--interface--describe_endpoint`.
5. **Expand referenced schemas** with `api--interface--describe_ref` for any `$ref` types or enum values you need.
6. **Run the call** with `api--interface--get` (reads), `api--interface--write` (`POST`/`PATCH`/`PUT`), or `api--interface--delete` (`DELETE`), substituting real IDs into `path` (e.g. `/api/v2/courses/42`, never `:id`).

Simplero has built-in skills for building things. Before you build one of these, load the matching skill with `skills--read` and follow it:

- Landing page: `landing-pages:build` (page copy for funnels: `landing-pages:funnel-copy`)
- Page on a membership site: `pages:build`
- Funnel: `funnels:build`
- Automation: `automations:build`
- Bot: one of the `bots:build:*` skills
- Template: `templates:build`

The `skills--read` tool lists every built-in skill. They work through this connection, so never ask the user for an API key.

## Simplero Vocabulary & Conventions

- **Contacts** live under the `customers` resource.
- **Pages vs. Landing Pages:**
  - `landing_page`: standalone page not tied to a site (default when a user says "page" without naming a site). Set `page_type` to `builder_doc` for new landing pages.
  - `page`: belongs to a `site_id` inside a membership site. Set `builder_doc: true` for new site pages.
- **Admin links** (`/admin/...`): resolve via `/api/v2` instead of fetching HTML. For `/admin/builder_docs/:id`, call `GET /api/v2/builder_docs/:id` and follow its `builder_api_path`.
- **Chat ≠ Bots:** Simplero Chat (messages with people/contacts) uses `chats--*` tools, not `chat_bot_*` / `bot_*` resources.

## Keeping Responses Fast & Within Context

- Always pass small pagination values on list calls (e.g. `query: {"per_page": 5}` or `10`), especially for large objects like `courses`, `sites`, `landing_pages`, and `broadcasts`.
- Filter with `q` or specific IDs, and use `exclude` (e.g. `asset.transcript`) to drop heavy fields you do not need.
- Walk pages with `page` only when needed rather than fetching large pages in one call.

## Personal Data (`/api/v2/me/`)

Paths starting with `/api/v2/me/` access the signed-in user's personal data (Captures, Simplero Macros, time entries, Coach data) outside any business account:
- Omit `account_handle`.
- Discover exact paths using `api--interface--list_endpoints`.

## Safe Writes & Confirmation Protocol

Risky writes — sending broadcasts or emails, canceling subscriptions, changing live prices, deleting records, bulk edits, or anything affecting buyers/members right now — require explicit user approval:

1. Pass `confirm: true` with a plain-English `summary` stating exact changes (`old -> new`) and who/how many records are affected.
2. Simplero also automatically intercepts high-risk writes and returns `status: "needs_approval"` without executing them.
3. Show the exact proposed change to the user and ask for confirmation. Never claim a change is done while it is awaiting approval.
4. Only after the user says yes, re-run the exact same `api--interface--write` or `api--interface--delete` call with `confirmed: true`.
5. For newsletters/broadcasts, state a scheduled send time only when `deliver_at` is actually passed in the request.

Charging a card, issuing a refund and sending a payout aren't available through this connection: Simplero refuses those calls, even after approval. Tell the user to do them in Simplero.
