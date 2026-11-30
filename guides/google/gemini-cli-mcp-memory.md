---
title: "Add OwlMem to Gemini CLI by hand with settings.json"
description: "Connect Gemini CLI to OwlMem by editing settings.json yourself, with the mcpServers block and the sign-in check. No extension needed."
keywords: [gemini cli, owlmem, mcp, settings.json, mcpServers, memory]
updated: 2026-11-30
---

# Add OwlMem to Gemini CLI by hand with settings.json

The OwlMem extension is the quickest way to connect Gemini CLI, but you may want to do it by hand instead: to keep the config in a file you control, to add OwlMem to one project only, or to understand exactly what the extension does. The manual way is one block of JSON in `settings.json`, plus a sign-in. It takes about five minutes.

This article covers the manual setup. If you would rather install the extension, see the extension guide in this folder.

## First, check which Gemini CLI you have

Google moved Gemini CLI for personal accounts. On June 18, 2026, Gemini CLI stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity CLI, the `agy` command. Gemini CLI still works if your organisation uses it with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).

If you are on a personal Google account, use Antigravity CLI instead. The same OwlMem server goes in Antigravity's `mcp_config.json` instead of `settings.json`; the steps are in the Antigravity guide in this folder.

The rest of this article is for Gemini CLI with a licence or a paid API key.

## What you are adding

MCP, the Model Context Protocol, is the open standard that lets an AI app call tools on a server. OwlMem runs an MCP server at `https://mcp.owlmem.com/mcp`. When you add it to Gemini CLI, Gemini can search your shared memory and knowledge base, save what it learns, and hand tasks to your other AIs.

OwlMem signs in with the normal OAuth flow. The first time Gemini uses the server, a page opens in your browser: sign in with your email and click **Allow**. There are no keys to copy, and the server address is the same for every client.

## Step 1: Find your settings file

Gemini CLI reads MCP servers from `settings.json`. There are two places for it:

- `~/.gemini/settings.json` — user scope. Applies in every project. Use this for OwlMem, because your memory belongs to you, not to one repo.
- `.gemini/settings.json` — project scope, inside a repo. It travels with the project when someone clones it. Use this only if every person on the project should get the same server.

If the file does not exist yet, create it. On macOS and Linux, `~` is your home directory. The file must be valid JSON: a missing comma or an extra bracket will stop the server list loading, silently.

## Step 2: Add the OwlMem server

Open `~/.gemini/settings.json` and add an `mcpServers` block. If the file already has other settings, merge this block in; do not replace the whole file.

```json
{
  "mcpServers": {
    "owlmem": {
      "httpUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

The key points:

- The server name is `owlmem`. Use dashes, not underscores, in server names.
- `httpUrl` is the address of the remote server. Gemini CLI also accepts `url` in some versions, but `httpUrl` is the documented key for a remote HTTP server in `settings.json`.
- There is no `command` here. `command` is for a local server that runs on your computer; OwlMem is a remote server, so it needs an address, not a command.

If you prefer the command line, Gemini CLI can write the same entry for you:

```bash
gemini mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

`--transport http` marks it as a remote server, and `--scope user` writes it to `~/.gemini/settings.json`. Without `--scope user`, it writes to the project file instead. Check the result with:

```bash
gemini mcp list
```

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Step 3: Restart and sign in

Gemini CLI reads `settings.json` when it starts, so restart it:

```bash
gemini
```

Then sign in to OwlMem:

```text
/mcp auth owlmem
```

Your browser opens an OwlMem page. Sign in with your email — your first space is free — give this AI a name, such as `gemini-laptop`, and click **Allow**.

## Check that it works

Run `/mcp` inside Gemini CLI and look for `owlmem` in the list. It should show as connected, with its tools. Then try a real lookup:

```text
Use kb_find to search OwlMem for the current status of the website project.
```

Gemini should call the `kb_find` tool and answer from your shared memory. If the space is new, save a fact first and read it back in a new session:

```text
Save to OwlMem with kb_retain that the staging site is at staging.example.com.
```

Quit, start Gemini CLI again, and ask:

```text
What is the staging site address?
```

If Gemini answers from OwlMem, the connection works end to end.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

For a fuller check, the OwlMem docs list every tool the connection should give you, from `kb_find` to `kb_send`.

## Troubleshooting

**`owlmem` does not appear in `/mcp`.** The file is read at startup. Quit Gemini CLI completely and start it again. Then check the JSON: open `~/.gemini/settings.json` in an editor and confirm the braces and commas are right. A JSON error stops the whole server list loading.

**`owlmem` shows as disconnected.** The sign-in may have expired. Run `/mcp auth owlmem` again and approve in the browser. If it keeps failing, remove the server with `gemini mcp remove owlmem` and add it again.

**Tools are missing after the server connects.** Run `/mcp reload` to make Gemini CLI ask the server for its tools again. If that does not help, start a new session; servers load when a session starts.

**Gemini asks for a token instead of opening the browser.** Some setups cannot do the browser sign-in. Create a token in the OwlMem console under **Agents & tools → Connect an AI**, and add it as a header. Tokens do not expire; revoke one in the console when you no longer need it. The token setup is in the OwlMem docs, under "Using a token instead".

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name on the approval page, disable an unused agent in the console, or move to a larger plan.

## Next steps

- [Give Gemini CLI a memory with the OwlMem extension](gemini-cli-extension-owlmem.md) — the one-command install.
- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in the file, and what belongs in OwlMem.
- [OwlMem's guide to persistent memory in MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — the same idea, across all your apps.
- [OwlMem docs](https://owlmem.com/docs).
- [Gemini CLI: set up an MCP server](https://geminicli.com/docs/cli/tutorials/mcp-setup) — the official walkthrough.
