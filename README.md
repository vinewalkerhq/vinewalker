![Vinewalker logo](assets/logo.svg)

# Vinewalker

Vinewalker is a hosted SEO crawler for AI assistants. Ask for an audit of a public website: it visits the pages, runs 51 checks, and returns the problems by priority, each with its pages, what was found there and how to fix it.

It never edits a site. You make the change, or your assistant does with access you gave it separately. Vinewalker then fetches the live pages again and says what is fixed, what is left and what is new. It can also watch a site and email you when a new error or warning appears.

[Website](https://vinewalker.com) · [Setup guide](https://vinewalker.com/docs/connect) · [The 51 checks](https://vinewalker.com/docs/checks)

## A real answer

We invented a small newspaper, The Larkmoor Times, hid 20 faults in its 44 pages and crawled it on December 30, 2026. One fault was in the menu: it linked to `/events`, a page that had moved. All 44 pages had the broken link, and Vinewalker reported one thing to repair:

```json
{
  "id": "broken-links:sitewide:https://www.larkmoortimes.test/events",
  "sitewide": true,
  "pages_affected": 44,
  "fix_kind": "template",
  "risk": "medium",
  "evidence": {
    "target": "https://www.larkmoortimes.test/events",
    "target_status": 404,
    "anchor": "Events"
  },
  "verify": { "tool": "recheck_urls", "urls": ["https://www.larkmoortimes.test/"] }
}
```

This is one item of a `get_issue` answer, without its list of example pages and one empty field.

Of the 20 faults, Vinewalker found 14, half saw 2 and missed 4. [The test page](https://vinewalker.com/test) lists every one, with the reason for each miss.

## Setup

Every client uses the same address:

```text
https://mcp.vinewalker.com/mcp
```

Sign in with your email address and the one-time code we send, then select **Allow** on the page that follows. There is no API key and nothing to install.

We connected Claude Code and the Codex CLI ourselves on December 31, 2026. For Claude, Grok Build and VS Code, the steps follow each app's own documentation: [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), [Grok Build](https://docs.grok.com/build/agents-window/mcp), [VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

### Claude

On the web or in the desktop app, open [Connectors](https://claude.ai/customize/connectors), then **+ Add** and **Add custom connector**. Paste the address, continue, check that the sign-in method is **OAuth**, add it and sign in. On Team and Enterprise plans, an owner adds it first.

In Claude Code:

```bash
claude mcp add --transport http --scope user vinewalker https://mcp.vinewalker.com/mcp
claude mcp login vinewalker
```

The second command starts the sign-in. If no browser opens, open the address it prints. `claude mcp list` then shows the server as `✔ Connected`.

### Grok Build (formerly Cursor)

Add this to `~/.cursor/mcp.json`, then open **Customize** and sign in:

```json
{
  "mcpServers": {
    "vinewalker": {
      "url": "https://mcp.vinewalker.com/mcp"
    }
  }
}
```

### VS Code

1. In a chat session, choose **Copilot** in the **Session Target** menu. Run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
2. Select **Add Server** (**+**) in the **User** group, then **HTTP (HTTP or Server-Sent Events)**.
3. Paste the address and give it the ID `vinewalker`.
4. Choose **Global**, then **Copilot Global**, and accept the trust and sign-in requests.

### Codex

```bash
codex mcp add vinewalker --url https://mcp.vinewalker.com/mcp
codex mcp login vinewalker
```

Codex usually starts the sign-in as soon as you add the server. If it did not, run the second command.

### First request

```text
Crawl yoursite.com with Vinewalker and show me the five problems to fix first. For each, give the pages, what was found on them and what to change. Change nothing yet.
```

If something fails, the [setup guide](https://vinewalker.com/docs/connect) covers the usual causes.

## Limits

- Public sites only: no localhost, no private staging site.
- No JavaScript rendering. Content that appears only after scripts run is not seen.
- 10,000 pages per site at most, 100 on the free plan.
- No ranking, traffic or backlink data.
- It follows robots.txt.

Audit only sites you own or are allowed to audit.

## Price

Free for one site of up to 100 pages, without a card. Free places are limited, and a waiting list opens when they are taken. Paid plans start at $29 a month, plus VAT: [plans and prices](https://vinewalker.com/pricing).

## Privacy

Vinewalker keeps your email address, the sites you audit and what the crawl read on their public pages. It receives the requests your assistant sends, without the rest of the conversation. We do not sell this data, use it for advertising or train AI models with it. You can ask your assistant to delete a site or your whole account. Details: [privacy policy](https://vinewalker.com/privacy) and [terms](https://vinewalker.com/terms).

## What is in this repository

Setup files, one skill that explains the audit steps to an assistant, and the logo. There are no scripts and no hooks. The files name one server, `mcp.vinewalker.com`. Sign-in happens in your browser, on `mcp.`, `clerk.` and `accounts.vinewalker.com`, and no key or password is stored here.

## Support

Write to hello@vinewalker.com with your client, its version and the message you see. Leave out any token. For a security problem, see [SECURITY.md](SECURITY.md).

## License

The files in this repository are under the [MIT license](LICENSE), © 2026 Pierre Dondin. The hosted Vinewalker service and its crawler are closed source and are not covered by it.
