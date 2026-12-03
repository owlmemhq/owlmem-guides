---
title: "Add OwlMem to Antigravity by hand with mcp_config.json"
description: "Connect Antigravity (formerly Gemini CLI) to OwlMem by editing mcp_config.json yourself, with the serverUrl block and the sign-in check."
keywords: [antigravity, gemini cli, owlmem, mcp, mcp_config.json, serverUrl, memory]
updated: 2026-12-03
---

# Add OwlMem to Antigravity by hand with mcp_config.json

Importing the OwlMem extension as a plugin is the quickest way to connect [Antigravity](https://antigravity.google) (formerly Gemini CLI), but you may want to do it by hand instead: to keep the config in a file you control, to add OwlMem to one project only, or to understand exactly what the plugin does. The manual way is one block of JSON in `mcp_config.json`, plus a sign-in. It takes about five minutes.

This article covers the manual setup. If you would rather import the extension as a plugin, see the plugin guide in this folder.

## Why the file changed

Google moved Gemini CLI for personal accounts. On June 18, 2026, Gemini CLI stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity CLI, the `agy` command. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/), and the [Antigravity migration guide](https://antigravity.google/docs/cli/gcli-migration/) explains the config changes.

Antigravity separates MCP servers into their own `mcp_config.json` file instead of nesting them in `settings.json` the way Gemini CLI did. If your organisation still uses Gemini CLI with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key, your old `settings.json` steps still work — they are at the end of this article.

## What you are adding

MCP, the Model Context Protocol, is the open standard that lets an AI app call tools on a server. OwlMem runs an MCP server at `https://mcp.owlmem.com/mcp`. When you add it to Antigravity, Antigravity can search your shared memory and knowledge base, save what it learns, and hand tasks to your other AIs.

OwlMem signs in with the normal OAuth flow. The first time Antigravity uses the server, a page opens in your browser: sign in with your email and click **Allow**. There are no keys to copy, and the server address is the same for every client.

## Step 1: Find your config file

Antigravity reads MCP servers from `mcp_config.json`. There are two places for it:

- `~/.gemini/config/mcp_config.json` — global servers. Applies in every project. Use this for OwlMem, because your memory belongs to you, not to one repo.
- `.agents/mcp_config.json` — workspace servers, inside a project. It travels with the project when someone clones it. Use this only if every person on the project should get the same server.

If the file does not exist yet, create it. On macOS and Linux, `~` is your home directory. The file must be valid JSON: a missing comma or an extra bracket will stop the server list loading, silently.

## Step 2: Add the OwlMem server

Open `~/.gemini/config/mcp_config.json` and add an `mcpServers` block. If the file already has other servers, merge this block in; do not replace the whole file.

```json
{
  "mcpServers": {
    "owlmem": {
      "serverUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

The key points:

- The server name is `owlmem`. Use dashes, not underscores, in server names.
- `serverUrl` is the address of the remote server. It replaces the legacy Gemini CLI keys `url` and `httpUrl`; in `mcp_config.json`, a remote server uses `serverUrl`.
- There is no `command` here. `command` is for a local server that runs on your computer; OwlMem is a remote server, so it needs an address, not a command.

If you are migrating a Gemini CLI setup, the same change applies to every remote server in your old `~/.gemini/settings.json`: move each entry into `mcp_config.json` and rename its `url` or `httpUrl` key to `serverUrl`. Running `agy` for the first time also offers to convert your old configuration for you.

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Step 3: Restart and sign in

Antigravity reads `mcp_config.json` when it starts, so restart it:

```bash
agy
```

Then ask Antigravity to use OwlMem — search your memory, for example. The first use opens an OwlMem page in your browser. Sign in with your email — your first space is free — give this AI a name, such as `antigravity-laptop`, and click **Allow**.

## Check that it works

Try a real lookup:

```text
Use kb_find to search OwlMem for the current status of the website project.
```

Antigravity should call the `kb_find` tool and answer from your shared memory. If the space is new, save a fact first and read it back in a new session:

```text
Save to OwlMem with kb_retain that the staging site is at staging.example.com.
```

Quit, start Antigravity again, and ask:

```text
What is the staging site address?
```

If Antigravity answers from OwlMem, the connection works end to end.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

For a fuller check, the OwlMem docs list every tool the connection should give you, from `kb_find` to `kb_send`.

## Troubleshooting

**`owlmem` does not connect.** Check the file location first: global servers live in `~/.gemini/config/mcp_config.json`. Editing `~/.gemini/settings.json` does nothing in Antigravity — that file belonged to Gemini CLI. Restart `agy` after editing, then check the JSON: open the file in an editor and confirm the braces and commas are right. A JSON error stops the whole server list loading.

**The server connects but the tools are missing.** Start a new session; servers load when a session starts. If the tools are still missing, check that the entry uses `serverUrl`, not the legacy `url` or `httpUrl` keys.

**Antigravity asks for a token instead of opening the browser.** Some setups cannot do the browser sign-in. Create a token in the OwlMem console under **Agents & tools → Connect an AI**, and add it as a header. Tokens do not expire; revoke one in the console when you no longer need it. The token setup is in the OwlMem docs, under "Using a token instead".

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name on the approval page, disable an unused agent in the console, or move to a larger plan.

## Enterprise Gemini CLI users

Gemini CLI remains available with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key, and its setup is unchanged. Gemini CLI reads MCP servers from `~/.gemini/settings.json` (user scope) or `.gemini/settings.json` (project scope), using the legacy `httpUrl` key:

```json
{
  "mcpServers": {
    "owlmem": {
      "httpUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

Or let Gemini CLI write the entry for you: `gemini mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp`, then check it with `gemini mcp list`. Restart Gemini CLI, run `/mcp auth owlmem` to sign in, and run `/mcp` to confirm `owlmem` shows as connected.

## Next steps

- [Give Antigravity a memory with OwlMem](gemini-cli-extension-owlmem.md) — the plugin import route.
- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in the file, and what belongs in OwlMem.
- [OwlMem's guide to persistent memory in MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — the same idea, across all your apps.
- [OwlMem docs](https://owlmem.com/docs).
- [Migrating from Gemini CLI: MCP config formatting changes](https://antigravity.google/docs/cli/gcli-migration/) — the official mapping from `settings.json` to `mcp_config.json`.
