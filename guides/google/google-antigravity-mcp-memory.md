---
title: "Google Antigravity with OwlMem: shared memory for the agent platform"
description: "Connect Google Antigravity to OwlMem over MCP: install agy, add the server, sign in, and give every agent the same memory."
keywords: [antigravity, owlmem, mcp, agy, memory, agent]
updated: 2026-12-03
---

# Google Antigravity with OwlMem: shared memory for the agent platform

[Antigravity (formerly Gemini CLI)](https://antigravity.google) is Google's agent-first development platform: a desktop app, an IDE, and a terminal agent called Antigravity CLI, the `agy` command. It is also where users of [Antigravity](https://antigravity.google) (formerly Gemini CLI) on personal accounts now live. In June 2026, Google moved Gemini CLI for free individual users and Google AI Pro and Ultra subscribers to Antigravity CLI, and Gemini CLI stopped serving requests for those accounts. The [announcement on the Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) has the timeline. If you used Gemini CLI with a personal Google account, Antigravity is your path forward.

Antigravity on its own is a strong agent, but it has the same gap every AI tool has: it forgets between sessions, and it cannot see what your other agents know. OwlMem closes that gap. Connect Antigravity to OwlMem over MCP, and every agent — in the terminal, in the IDE, in the app — reads and writes the same shared memory, knowledge base and vault. This article shows how, on all three surfaces.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## What you need

- The Antigravity CLI, the Antigravity IDE, or the Antigravity app. This article covers the CLI first, then the IDE and the app.
- An OwlMem space. Your first space is free, with two AIs included and no card needed. See the pricing page for larger plans.

OwlMem runs an MCP server at `https://mcp.owlmem.com/mcp`. Antigravity supports remote MCP servers with OAuth, so the sign-in is the normal browser flow: no keys to copy, and no local proxy needed.

## Step 1: Install Antigravity CLI

On macOS or Linux, run the installer:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

It puts the `agy` binary in `~/.local/bin/agy`. On Windows, run this in PowerShell:

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

Check the install and start it:

```bash
agy --version
agy
```

On first launch, follow the prompts to sign in with your Google account. If you are moving from Gemini CLI, your old setup comes with you: run `agy plugin import gemini` to convert your Gemini CLI extensions into Antigravity plugins, including the OwlMem extension if you had it installed. Your `GEMINI.md` and `AGENTS.md` files keep working unchanged.

If you use the Antigravity IDE instead, install the official Google Antigravity extension from the Extensions view in VS Code, or download the standalone Antigravity IDE. The MCP steps below are the same; only the place you edit the config changes.

## Step 2: Add OwlMem to the MCP config

Antigravity reads MCP servers from `mcp_config.json`. The global file applies to every project:

```text
~/.gemini/config/mcp_config.json
```

A workspace file applies to one project only:

```text
<workspace>/.agents/mcp_config.json
```

Open the global file — create it if it does not exist — and add OwlMem. Merge it into the file if you already have other servers; do not replace the whole file.

```json
{
  "mcpServers": {
    "owlmem": {
      "serverUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

Two details matter. First, the key for a remote server is `serverUrl`. The legacy Gemini CLI keys, `url` and `httpUrl`, belong to the old `settings.json` format; in `mcp_config.json`, a remote server uses `serverUrl`. Second, there is nothing to add for OAuth. Antigravity handles OAuth 2.0 with PKCE on its own for servers that support dynamic client registration, and OwlMem supports the MCP authorisation spec, so the sign-in just works.

The quickest way to open the file in the CLI is the interactive MCP manager. Inside `agy`, type `/mcp` and press Enter. It shows your servers and lets you add one without editing JSON by hand.

In the Antigravity IDE, the easiest way is the MCP Store: click **…** at the top of the agent side panel, choose **MCP Servers**, and click **Install** on a server. For a custom server like OwlMem, click **Manage MCP Servers**, then **View raw config**, and edit `mcp_config.json` as above.

In the Antigravity app, go to **Customizations** in the sidebar, click **Installed**, scroll to **MCP Servers**, and click **Add MCP Server**.

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Step 3: Sign in to OwlMem

In the Antigravity app, go to **Customizations → Installed → MCP Servers** and click **Authenticate** next to `owlmem`. Complete the sign-in in your browser and paste the authorisation code into the field the app shows. Once it is done, the server reconnects on its own.

In the CLI, check the server in the MCP manager (`/mcp`). When sign-in is needed, a browser prompt appears: sign in with your email, give this AI a name, such as `antigravity-laptop`, and click **Allow**. You can also sign in from the app, as above.

Tokens for the connection are stored under `~/.gemini/antigravity/mcp_oauth_tokens.json`. Expired tokens refresh themselves.

## Check that it works

In the CLI, open the MCP manager with `/mcp` and check that `owlmem` is listed and connected. Then ask for something that needs your memory:

```text
Search OwlMem for the decisions we made about the checkout flow.
```

Antigravity should call `kb_find` and answer from your shared memory. If the space is new, save a fact and read it back:

```text
Save to OwlMem that the checkout flow uses the payment provider's test mode on staging.
```

Close the session, start `agy` again, and ask:

```text
What payment mode does checkout use on staging?
```

If it answers from OwlMem, the connection works. The same check works in the IDE and the app: ask the agent to search OwlMem, and watch it call the `kb_*` tools.

## What Antigravity does with the tools

Antigravity loads MCP tools lazily by default: it keeps the tool names in the prompt and reads the full definition only when the agent needs it, which keeps token use down. Tools you use all the time can be marked eager in the server entry, so they are registered up front:

```json
{
  "mcpServers": {
    "owlmem": {
      "serverUrl": "https://mcp.owlmem.com/mcp",
      "tools": {
        "kb_find": {
          "eager": true
        }
      }
    }
  }
}
```

MCP tools run in Ask mode by default: Antigravity asks before running one. You can allow specific tools or the whole server in your policy configuration, with entries like `mcp(owlmem/kb_find)` or `mcp(owlmem/*)`. Keep Ask mode on for anything that writes, and only allow reads without asking.

A long tool call can time out: Antigravity waits up to 5 minutes for a server to connect and 3 minutes per tool call by default. If a call needs longer, set `timeoutSeconds` in the server entry, for example `600` for ten minutes.

## Troubleshooting

**`owlmem` does not appear.** Check the file location. The global config is `~/.gemini/config/mcp_config.json`, not `~/.gemini/settings.json` — that is Gemini CLI's file. In the IDE, use **Manage MCP Servers → View raw config** to see the exact file it reads. Then check the JSON: a missing comma stops the whole server list loading.

**The server shows as unauthorised.** Click **Authenticate** next to it in the app, or remove it and add it again. If the browser step fails, check that the redirect goes to `https://antigravity.google/oauth-callback`, which is Antigravity's registered callback.

**Antigravity does not use the tools.** Say so plainly: "Search OwlMem with kb_find for…". If it still ignores the server, check that the server is enabled, not just configured — a disabled server stays in the file but does not connect. In the app, a disabled server can be restarted from the **More actions** menu.

**`agy` is not found after install.** Open a new terminal so the `PATH` change takes effect, or add `~/.local/bin` to your `PATH` yourself. Check with `agy --version`.

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name on the approval page, disable an unused agent in the OwlMem console, or move to a larger plan.

## Next steps

- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in your rules files, and what belongs in OwlMem. Antigravity reads the same `GEMINI.md` and `AGENTS.md` files.
- [Antigravity and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — hand work between agents in the same OwlMem space.
- [OwlMem docs](https://owlmem.com/docs).
- [Antigravity MCP docs](https://antigravity.google/docs/mcp) and the [getting started guide](https://antigravity.google/docs/getting-started/).
- [Migrating from Gemini CLI to Antigravity CLI](https://antigravity.google/docs/cli/gcli-migration/) — convert extensions, skills and MCP config.
