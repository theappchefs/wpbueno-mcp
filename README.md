<p align="center">
  <img src="assets/bueno.png" alt="Bueno, the WPBueno assistant" width="96" height="96">
</p>

# WPBueno for AI assistants

[WPBueno](https://wpbueno.com) looks after WordPress and WooCommerce sites: scans, uptime, security
and SEO checks, and an assistant that makes changes for you. This repository connects the AI
assistant you already use (Claude, Claude Code, Antigravity, Gemini CLI, Codex, ChatGPT) to the hosted WPBueno
MCP server.

Once connected, your assistant can:

- **Look at your sites:** scans, uptime, alerts, integrity findings, reports and change history.
- **Edit text and images:** page and post text, headings, button labels, and swapping or adding
  images with alt text.
- **Add new posts and pages** built from your site's existing templates.
- **Show you a live preview** of every change it drafts.

New templates and layout changes come later.

**Nothing goes live until you click Apply in WPBueno.** The assistant can draft and revise changes,
but it cannot apply or revert them, run a scan, or see passwords and API keys.

There is no code to run here. Everything points at `https://app.wpbueno.com/mcp` (Streamable HTTP,
OAuth). The first time you use it, you sign in to WPBueno and approve access. You can revoke it any
time in WPBueno, under Assistants.

Full guide, tool list and limits: <https://app.wpbueno.com/mcp/docs>

## Install

| Assistant | One line |
|---|---|
| Claude Code | `/plugin marketplace add theappchefs/wpbueno-mcp` then `/plugin install wpbueno@wpbueno` |
| Antigravity (personal Google accounts) | `agy mcp add wpbueno https://app.wpbueno.com/mcp` |
| Gemini CLI (API key or Workspace) | `gemini extensions install https://github.com/theappchefs/wpbueno-mcp` |
| Codex | `codex mcp add wpbueno --url https://app.wpbueno.com/mcp` |
| Claude (web, Desktop, mobile) | [Add WPBueno to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WPBueno&connectorUrl=https%3A%2F%2Fapp.wpbueno.com%2Fmcp) |
| ChatGPT | Add a custom MCP server with the URL `https://app.wpbueno.com/mcp` (details below) |

### Claude Code

As a plugin, inside Claude Code:

```text
/plugin marketplace add theappchefs/wpbueno-mcp
/plugin install wpbueno@wpbueno
```

Or add the server directly from your terminal:

```bash
claude mcp add --transport http --scope user wpbueno https://app.wpbueno.com/mcp
```

Then run `/mcp`, choose `wpbueno`, and sign in.

### Antigravity (personal Google accounts)

Google replaced Gemini CLI with Antigravity for free-tier and Google One accounts on 18 June 2026.

From the Antigravity CLI:

```bash
agy mcp add wpbueno https://app.wpbueno.com/mcp
```

Then type `/mcp`, select `wpbueno` and choose **Authenticate**. Or install this repository as an
Antigravity plugin:

```bash
git clone https://github.com/theappchefs/wpbueno-mcp
agy plugin install ./wpbueno-mcp/plugins/wpbueno
```

In the Antigravity App: Plugins, Installed, MCP Servers, **+**, **Custom**, paste the URL, leave OAuth
client on **Automatic**, Add, then Authenticate. If you used the Gemini CLI extension before,
`agy plugin import gemini` converts it.

### Gemini CLI (API key, Workspace and paid accounts)

Gemini CLI still works with a Gemini API key from Google AI Studio (`GEMINI_API_KEY`), or with a
company, school or Workspace account that has a Google Cloud project set (`GOOGLE_CLOUD_PROJECT`).

As an extension:

```bash
gemini extensions install https://github.com/theappchefs/wpbueno-mcp
```

Or add the server directly:

```bash
gemini mcp add --transport http --scope user wpbueno https://app.wpbueno.com/mcp
```

Then run `/mcp auth wpbueno` inside Gemini CLI to sign in.

### OpenAI Codex

```bash
codex mcp add wpbueno --url https://app.wpbueno.com/mcp
codex mcp login wpbueno
```

### Claude (claude.ai, Desktop, mobile)

[Add WPBueno to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WPBueno&connectorUrl=https%3A%2F%2Fapp.wpbueno.com%2Fmcp),
then click Connect. Or open Customize, Connectors, Add custom connector, and paste
`https://app.wpbueno.com/mcp`.

### ChatGPT

On ChatGPT Business, Enterprise and Edu workspaces, an admin opens Plugins, clicks **+**, adds a
custom MCP server named WPBueno with the URL `https://app.wpbueno.com/mcp`, and chooses OAuth. Other
ChatGPT plans cannot add custom servers yet.

### Any other MCP client

Server URL `https://app.wpbueno.com/mcp`, Streamable HTTP transport, OAuth 2.1 with PKCE. Dynamic
client registration and client ID metadata documents are both supported.

## How changes work

1. Ask for a change in plain words, for example "Change the homepage headline to 'Fresh plants,
   delivered'" or "Add a new blog post about winter watering using our usual post layout".
2. The assistant drafts it and gives you two links: a **live preview** of the page with the change
   applied, and the **change list** in WPBueno.
3. Ask for revisions until you are happy.
4. Open the change list in WPBueno and click **Apply**. Only then does your live site change, and
   WPBueno keeps the change in your history so you can undo it.

Changing text and images and adding posts and pages need a site connected to WPBueno with WP-Admin
access. Styling and layout changes are not available through assistants yet; you can make those in
the WPBueno app.

## Tools

Call `list_sites` first, then pass a `site_id` to the others.

| Tool | Purpose |
|---|---|
| `list_sites` | Sites on the account with tier and connection status |
| `get_site_overview` | Scan scores, SEO grade, open malware/integrity findings, uptime |
| `get_uptime` | Uptime status, incidents and daily history |
| `get_external_scan` | Latest SEO, page speed, front-end and tech-detection scan |
| `get_internal_scan` | Latest WP-Admin scan (plugins, theme, content, security, settings) |
| `get_plugins` | Plugin inventory and theme info |
| `get_seo_audit` | Latest SEO audit with category scores and top issues |
| `get_integrity_findings` | Open malware and integrity findings |
| `list_reports` / `get_report` | Handoff reports for a site |
| `get_recent_activity` | Recent alerts and activity |
| `list_changes` | History of changes WPBueno made or proposed, with status |
| `ask_buenobot` | Ask BuenoBot about a site. On a WP-Admin site it can also draft changes and returns the preview link. Uses one chat credit |
| `create_change` | Draft a change from a plain request; returns a preview link and a review link. Uses one chat credit |
| `revise_change` | Revise a drafted change in plain words. Uses one chat credit |
| `remove_change_item` | Remove one item from a drafted change list |
| `get_change_preview` | Status, items and links of a drafted change list |

## Links

- WPBueno: <https://wpbueno.com>
- Setup guide: <https://app.wpbueno.com/mcp/docs>
- Privacy notice: <https://wpbueno.com/privacy>
- Terms: <https://wpbueno.com/terms>
- Support: <https://wpbueno.com/support> or hello@wpbueno.com

## License

MIT. Covers the files in this repository only. The WPBueno service is covered by its own
[terms](https://wpbueno.com/terms).
