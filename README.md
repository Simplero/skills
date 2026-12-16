# Simplero AI Plugin, MCP Connector & Skills

Connect your AI assistant directly to your **[Simplero](https://simplero.com)** business and personal knowledge base using Simplero's hosted Model Context Protocol (MCP) server (`https://mcp.simplero.com/mcp`) and curated workflow skills.

Works with **Perplexity Computer**, **Claude** (claude.ai, Cowork, Claude Desktop, Claude Code), **ChatGPT**, **Grok**, **Cursor**, **Gemini CLI**, and **Codex**.

## What You Can Do

- **Run your Simplero business (`/api/v2`)** — Discover and manage products, courses, modules, lessons, contacts (`customers`), purchases, lists, broadcasts, landing pages, membership sites, tags, and more across every account you administer.
- **Work with your personal Simplero data (`/api/v2/me/`)** — Access your Captures, Simplero Macros, time entries, and Coach data even if you do not administer a business account.
- **Search and grow your Simplero.Coach knowledge base** — Read, search, create, and update Coach sources and wiki articles; save to and search your Coach Inbox; search and read past Coach conversations.
- **Read Simplero Chat (`simplero.chat`)** — List, search, and read your direct messages, group chats, and customer chats (read-only).
- **Collaborate in Company Brains** — Browse folder trees, catch up on recent changes, search articles and sources, read and write wiki pages with version safety, and ingest raw URLs or notes.

## Available Skills

| Skill | Folder | Description |
|-------|--------|-------------|
| `simplero-account-ops` | [`skills/simplero-account-ops/SKILL.md`](skills/simplero-account-ops/SKILL.md) | Discover and run `/api/v2` account operations (products, courses, contacts, purchases, lists, broadcasts, sites) and `/api/v2/me/` personal endpoints safely |
| `simplero-coach-knowledge` | [`skills/simplero-coach-knowledge/SKILL.md`](skills/simplero-coach-knowledge/SKILL.md) | Search, read, and update Simplero.Coach sources, wiki memory, Inbox items, past Coach conversations, and Simplero Chat history |
| `simplero-brain` | [`skills/simplero-brain/SKILL.md`](skills/simplero-brain/SKILL.md) | Navigate, search, read, edit (with optimistic versioning), and ingest sources into Personal, Project, and Account Brains |

The MCP connector also brings Simplero's built-in skills for building landing pages, site pages, funnels, automations, bots, and templates. Your AI loads them with the `skills--read` tool, so they need no install and stay up to date.

### Extras (API key)

The `simplero-extras` plugin in [`extras/`](extras/) has two skills that call the Simplero API with an account API key instead of the MCP connector. They are not part of the directory listings. Install them only if you work with an API key, for example in a script or a headless agent.

| Skill | Folder | Description |
|-------|--------|-------------|
| `simplero-page` | [`extras/skills/simplero-page/SKILL.md`](extras/skills/simplero-page/SKILL.md) | Build and manage landing pages on Simplero via the API |
| `import-course` | [`extras/skills/import-course/SKILL.md`](extras/skills/import-course/SKILL.md) | Import courses from any platform (Kajabi, Skool, Teachable, etc.) into Simplero |

```bash
/plugin install simplero-extras --marketplace Simplero/skills
```

## Installation

### Perplexity (Perplexity Computer)

1. Open **Plugins** in Perplexity (`https://www.perplexity.ai/plugins`).
2. Click **Add custom** → **Import plugin from GitHub** and paste `https://github.com/Simplero/skills` (or upload a ZIP of this repository).
3. Approve the Simplero OAuth sign-in when prompted.

*Alternative (MCP connector only):* Open **Plugins** → **Add custom** → **Add MCP connector** → **Remote**, enter `https://mcp.simplero.com/mcp`, choose **OAuth**, and sign in.

### Claude (claude.ai, Claude Desktop & Cowork)

1. Open **Settings → Connectors** in Claude.
2. Select **Simplero** from the Connectors directory, or click **Add custom connector** and enter:
   - **Name:** `Simplero`
   - **Remote MCP server URL:** `https://mcp.simplero.com/mcp`
3. Complete the Simplero OAuth sign-in flow.

### Claude Code

Install the plugin bundle (loads `.mcp.json` and all skills automatically):

```bash
/plugin install simplero --marketplace Simplero/skills
```

On older Claude Code versions, add the marketplace first:

```bash
claude plugin marketplace add simplero/skills
claude plugin install simplero
```

Or add the remote MCP server directly:

```bash
claude mcp add --transport http simplero https://mcp.simplero.com/mcp
```

### ChatGPT

1. Open **Settings → Apps & Connectors** (or **Plugins**) in ChatGPT.
2. Select **Simplero** from the directory, or add a custom remote MCP connector pointing to `https://mcp.simplero.com/mcp` with **OAuth**.
3. Sign in with your Simplero ID to authorize access.

### Grok

1. Open the **Grok Marketplace** (`https://grok.com/marketplace`) and install **Simplero**, or configure a custom remote MCP server at `https://mcp.simplero.com/mcp` using OAuth.
2. Complete the Simplero sign-in prompt.

### Cursor

Add Simplero to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "simplero": {
      "url": "https://mcp.simplero.com/mcp"
    }
  }
}
```

Then click **Connect** in Cursor's MCP settings to complete OAuth sign-in.

### Gemini CLI

Add Simplero to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "simplero": {
      "httpUrl": "https://mcp.simplero.com/mcp"
    }
  }
}
```

### Codex & Other AI Agents

Clone this repository and point your agent at the `skills/` directory:

```bash
git clone https://github.com/Simplero/skills.git ~/.simplero-skills
```

Each skill lives in its own directory under `skills/<skill-name>/SKILL.md` with YAML frontmatter and instructions.

### Connecting to a Single Company Brain (Optional)

To pin any MCP client to one specific Brain (exposing only `brain--*` tools plus that Brain's custom instructions), replace the server URL with:

```text
https://mcp.simplero.com/mcp/brains/<handle>
```

Examples: `personal`, `myaccount/company`, or `project:12`.

## Authentication & Security

- **OAuth 2.1 with PKCE (`S256`)** via `https://secure.simplero.com` (`mcp` scope).
- Supports **RFC 9728** Protected Resource Metadata (`https://mcp.simplero.com/.well-known/oauth-protected-resource`), **RFC 8414** Authorization Server Metadata (`https://secure.simplero.com/.well-known/oauth-authorization-server`), and **RFC 7591** Dynamic Client Registration (`https://secure.simplero.com/oauth/register`).
- Enforces every Simplero account permission, admin role boundary, and two-factor authentication (2FA) policy.
- Risky writes (sending emails or broadcasts, refunds, cancellations, live price edits, deletes) pause with `needs_approval` until you explicitly confirm.

## Repository Structure

```text
.mcp.json                 # Remote MCP server config (https://mcp.simplero.com/mcp)
plugin.json               # Root plugin manifest (Perplexity Computer & cross-client)
server.json               # Official MCP Registry manifest (com.simplero/mcp)
.claude-plugin/
├── plugin.json           # Claude plugin manifest
└── marketplace.json      # Claude Code marketplace catalog
skills/
└── <skill-name>/
    └── SKILL.md          # Skill definition with frontmatter + instructions
extras/                   # simplero-extras plugin: API-key skills, not in the directory listings
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── <skill-name>/SKILL.md
```

## Contributing

To add a new skill:

1. Create a new directory under `skills/` with your skill name (kebab-case)
2. Add a `SKILL.md` with frontmatter and instructions
3. Add it to `plugin.json` and the table above. A skill that needs an API key or other credentials goes in `extras/skills/` instead
4. Open a pull request

## Links & Support

- **Website:** [simplero.com](https://simplero.com)
- **Help Center:** [help.simplero.com](https://help.simplero.com)
- **Privacy Policy:** [simplero.com/privacy-policy](https://simplero.com/privacy-policy)
- **Terms of Service:** [simplero.com/terms-of-service](https://simplero.com/terms-of-service)
- **Support:** support@simplero.com

## License

MIT
