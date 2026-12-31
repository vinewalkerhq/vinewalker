![Vinewalker logo](assets/logo.svg)

# Vinewalker

Vinewalker is a hosted SEO crawler for AI assistants. Ask for an audit of a public website: it visits the pages, runs 51 checks, and returns the problems by priority, each with its pages, what was found there and how to fix it. After a repair, it fetches the live pages again and says what is fixed, what is left and what is new.

It is for freelancers, agencies and in-house teams who already work in Claude Code, Codex or another assistant that accepts remote MCP servers.

**Connect:** add `https://mcp.vinewalker.com/mcp` to your assistant and sign in with your email address. In Claude Code:

```bash
claude mcp add --transport http --scope user vinewalker https://mcp.vinewalker.com/mcp
claude mcp login vinewalker
```

[Ten other clients](#setup) · [Setup guide](https://vinewalker.com/docs/connect) · [The 51 checks](https://vinewalker.com/docs/checks) · [Website](https://vinewalker.com)

**What it can't do:**

- Edit your site. You make the change, or your assistant does with access you gave it separately.
- Reach a private site: no localhost, no staging behind a password.
- Run JavaScript. Content that appears only after scripts run is not seen.
- Go past 10,000 pages per site, or 100 on the free plan.
- Give rankings, traffic or backlinks.

It follows robots.txt. Audit only sites you own or are allowed to audit.

The crawler is a closed-source service that runs on our server. This repository holds the files that connect an assistant to it.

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

Sign in with your email address and the one-time code we send, then select **Allow** on the page that follows. There is no API key.

"Tested" means that on December 31, 2026 we connected that version ourselves, signed in, and found it still connected in a new process. No AI model took part. For opencode, Goose, Cline and Gemini CLI, a small stand-in replaced the model: each app listed the 25 tools and called one. How a real model uses them there is not tested. For Claude Code and Codex, we stopped after the connection.

For the clients marked "not tested", the steps come from their own documentation, read the same day. If one is wrong, tell us at hello@vinewalker.com.

| Client | State | Official page |
| --- | --- | --- |
| [Claude](#claude) | Not tested | [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| [Claude Code](#claude-code) | Tested, 2.1.358 | [MCP](https://code.claude.com/docs/en/mcp) |
| [Codex](#codex) | Tested, CLI 0.180.0 | [MCP](https://learn.chatgpt.com/docs/extend/mcp) |
| [Grok Build](#grok-build-formerly-cursor) | Not tested | [MCP](https://docs.grok.com/build/agents-window/mcp) |
| [VS Code](#vs-code) | Not tested | [MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers) |
| [Antigravity](#antigravity) | Not tested | [MCP](https://antigravity.google/docs/mcp) |
| [Gemini CLI](#gemini-cli) | Tested, 0.74.1 | [MCP servers](https://geminicli.com/docs/tools/mcp-server/) |
| [Cline](#cline) | Tested, CLI 3.0.77 | [MCP](https://docs.cline.bot/mcp/mcp-overview) |
| [opencode](#opencode) | Tested, 1.19.6 | [MCP servers](https://opencode.ai/docs/mcp-servers/) |
| [Goose](#goose) | Tested, 1.64.0 | [Extensions](https://goose-docs.ai/docs/getting-started/using-extensions) |
| [Zed](#zed) | Not tested | [MCP](https://zed.dev/docs/ai/mcp) |

### Claude

On the web or in the desktop app, open [Connectors](https://claude.ai/customize/connectors), a page that may be titled **Plugins**, then **Add** and **Add custom connector**. Paste the address, continue, check that the sign-in method is **OAuth**, add it and sign in. On Team and Enterprise plans, an owner adds it first.

### Claude Code

```bash
claude mcp add --transport http --scope user vinewalker https://mcp.vinewalker.com/mcp
claude mcp login vinewalker
```

The second command starts the sign-in. If no browser opens, open the address it prints. `claude mcp list` then shows the server as `✔ Connected`.

### Codex

```bash
codex mcp add vinewalker --url https://mcp.vinewalker.com/mcp
codex mcp login vinewalker
```

Codex usually starts the sign-in as soon as you add the server. If it did not, run the second command.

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
4. Choose **Global**, then **Copilot Global** if asked. Select **Trust**, then allow the sign-in.

The same thing by hand, in `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "vinewalker": {
      "type": "http",
      "url": "https://mcp.vinewalker.com/mcp",
      "tools": ["*"]
    }
  }
}
```

### Antigravity

Add this to `~/.gemini/config/mcp_config.json`. Then, in the app, open **Plugins**, **Installed**, and select **Authenticate** next to `vinewalker`. In the CLI, use `/mcp`.

```json
{
  "mcpServers": {
    "vinewalker": {
      "serverUrl": "https://mcp.vinewalker.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --scope user --transport http vinewalker https://mcp.vinewalker.com/mcp
```

Then open Gemini CLI and type `/mcp auth vinewalker`. Its permission page asks for more than Vinewalker needs, private metadata included. Untick the metadata and profile boxes: we connected that way.

### Cline

In the CLI, run this, then `cline mcp` and choose **Authorize OAuth**:

```bash
cline mcp add vinewalker https://mcp.vinewalker.com/mcp --transport http --yes
```

In the editor extension, which we have not tested, open **MCP Servers**, **Configure**, **Configure MCP Servers** and add this. Keep the `type` line, because Cline uses an older transport without it.

```json
{
  "mcpServers": {
    "vinewalker": {
      "type": "streamableHttp",
      "url": "https://mcp.vinewalker.com/mcp"
    }
  }
}
```

### opencode

```bash
opencode mcp add vinewalker --url https://mcp.vinewalker.com/mcp
opencode mcp auth vinewalker
```

### Goose

```bash
goose run --with-streamable-http-extension https://mcp.vinewalker.com/mcp -t "List my sites with Vinewalker. Do not start a crawl."
```

The sign-in starts by itself. If no browser opens, open the address Goose prints. For a conversation, its documentation gives `goose session` with the same option.

### Zed

Add this to your settings file. Zed then asks you to sign in.

```json
{
  "context_servers": {
    "vinewalker": {
      "url": "https://mcp.vinewalker.com/mcp"
    }
  }
}
```

If something fails, the [setup guide](https://vinewalker.com/docs/connect) covers the usual causes.

## Three requests to try

**Audit a site**

```text
Crawl yoursite.com with Vinewalker and show me the five problems to fix first. For each, give the pages, what was found on them and what to change. Change nothing yet.
```

Expect a crawl first, then a short list by priority. A broken link in a menu counts as one repair, even when every page shows it.

**Check a repair**

```text
I repaired the broken links on yoursite.com/about and yoursite.com/contact. Recheck both pages with Vinewalker and tell me what is fixed and what is left.
```

Expect both live pages to be fetched again, then for each one what is fixed, what is still there and what is new. Other pages with the same problem stay open until they are rechecked or crawled.

**See what changed**

```text
What changed on yoursite.com since the last crawl? Tell me what is new, what is fixed and what is still there.
```

Expect a comparison built from past crawls and rechecks. A site crawled once has little to compare.

## Price

Free for one site of up to 100 pages, without a card. Free places are limited, and a waiting list opens when they are taken. Paid plans start at $29 a month, plus VAT: [plans and prices](https://vinewalker.com/pricing).

## Privacy

Vinewalker keeps your email address, the sites you audit, what the crawl read on their public pages, and counts of how you use the tools. It receives the requests your assistant sends, without the rest of the conversation. We do not sell this data, use it for advertising or train AI models with it. You can ask your assistant to delete a site or your whole account; cancel a paid plan first. Details: [privacy policy](https://vinewalker.com/privacy) and [terms](https://vinewalker.com/terms).

## What is in this repository

Setup files, one skill that explains the audit steps to an assistant, the logo and a [changelog](CHANGELOG.md). There are no scripts and no hooks. The files name one server, `mcp.vinewalker.com`. Sign-in happens in your browser, on `mcp.`, `clerk.` and `accounts.vinewalker.com`, and no key or password is stored here.

## Support

Write to hello@vinewalker.com with your client, its version and the message you see. Leave out any token. For a security problem, see [SECURITY.md](SECURITY.md).

## License

The files in this repository are under the [MIT license](LICENSE), © 2026 Pierre Dondin. The hosted Vinewalker service and its crawler are closed source and are not covered by it.
