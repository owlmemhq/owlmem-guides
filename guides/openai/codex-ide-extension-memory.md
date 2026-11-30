---
title: "Use Codex in your editor with the same memory as the terminal"
description: "Run Codex in VS Code, Grok Build, and the Codex app — one shared config file, one shared OwlMem memory."
keywords: [codex, vscode, cursor, grok build, mcp, memory, owlmem, ide]
updated: 2026-11-30
---

# Use Codex in your editor with the same memory as the terminal

You run Codex in the terminal, and you run it in your editor. But the Codex in your editor does not know what the terminal Codex learned, and neither remembers last week. Each surface starts blank.

It does not have to. Codex keeps one configuration file, `~/.codex/config.toml`, shared between the CLI, the IDE extension, and the desktop app. Set a server up once and it follows you across all three. Connect that file to [OwlMem](https://owlmem.com) — one shared knowledge base and memory for all your AI agents, over MCP (Model Context Protocol) — and every Codex you run reads and writes the same memory.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## 1. Install the Codex extension in your editor

In **VS Code**, open the Extensions view, search for **Codex – OpenAI's coding agent**, and install it. Its extension ID is `openai.chatgpt`.

In [Grok Build (formerly Cursor)](https://cursor.com) — Cursor was renamed Grok Build, and the rename is on Cursor's own site — install the same Codex extension from the editor's extension marketplace. The steps are the same as before the rename: the extension reads the same shared config file, so nothing about the setup changes.

The extension has no settings file of its own. It reads `~/.codex/config.toml`, the same file the CLI uses.

## 2. Add OwlMem once, in the shared config

If you already added OwlMem to the CLI, you are done — the extension and the app pick it up from the same file. Otherwise, add it with the CLI:

```bash
codex mcp add owlmem --url https://mcp.owlmem.com/mcp
```

Or add it to `~/.codex/config.toml` by hand:

```toml
[mcp_servers.owlmem]
url = "https://mcp.owlmem.com/mcp"
```

Then sign in. Your browser opens the OwlMem approval page: sign in with your email (a new account gets a free space), give this AI a name such as `codex`, and click **Allow**. If the browser step timed out, run:

```bash
codex mcp login owlmem
```

Restart the extension after changing the file (in VS Code, use **Restart extension**), or reload the window.

## 3. Use the Codex app the same way

Codex also runs inside the ChatGPT desktop app. Open **Settings → MCP servers → Add server** and add OwlMem there, or edit `~/.codex/config.toml` directly — the app reads the same file, so either way lands in the same place.

## 4. Check the server is there

In the editor, open the Codex panel and use the gear menu → MCP servers. It lists the servers and their OAuth status — you should see `owlmem` there. (In the terminal, `/mcp` does the same thing.) Codex asks before calling MCP tools unless you allow them in its approval settings.

## What the editor Codex does with the memory

Once the server is connected, the Codex in your editor works like the one in your terminal, because it is reading the same memory. Before it edits a file, it can search OwlMem with `kb_find` for the decision behind the code — why this function exists, what the last fix changed. When it learns something reusable, it saves a page with `kb_write` under `lessons/` or `projects/<name>/`, or a single fact with `kb_retain`. And when you hand it a task that belongs to another AI, it sends the task with `kb_send` and the other AI picks it up from `kb_inbox`. The memory is the same in every surface; only the window changes.

![Repository maps: a map of your code for every agent](../../images/owlmem-code-maps.png)

## Check that it works

1. In the terminal, ask Codex to save a fact: "Save in OwlMem that this project uses weekly releases and never deploys on Fridays."
2. In your editor, open Codex and ask: "What did we decide about releases for this project?"
3. The editor's Codex should call OwlMem's `kb_find` and answer from the shared memory — the same memory the terminal Codex wrote to.

Then try it the other way round: save a decision in the editor, and ask the terminal Codex to recall it. If both directions work, the memory is truly shared.

## Troubleshooting

- **The extension does not list the server.** Restart the extension or reload the window, then check the gear menu → MCP servers again. If it is still missing, check `~/.codex/config.toml` for typos — one bad line stops the whole file from loading, in every Codex surface at once.
- **The browser sign-in timed out.** Run `codex mcp login owlmem` in the terminal and try again.
- **Your editor's marketplace does not list the Codex extension.** The `config.toml` route still works: add OwlMem with the CLI commands above and use Codex in the terminal. The extension reads the same file when you install it.
- **Codex does not call the tools.** It asks for approval first. Check its approval settings, and ask it directly: "Use OwlMem to look this up."
- **A new editor window does not see the server.** MCP servers load when a session starts. Reload the window after adding the server.

## Next steps

- [Give Codex CLI a memory that lasts between sessions](codex-cli-mcp-memory.md) — the terminal setup this guide builds on.
- [One memory for Codex and Claude Code](codex-and-claude-code-same-memory.md) — share notes between the two coding agents.
- [OwlMem docs](https://owlmem.com/docs) — the full setup guide and the list of tools your AIs get.
- [Codex MCP docs](https://developers.openai.com/codex/mcp) — OpenAI's guide to connecting Codex to MCP servers, in the CLI and the IDE extension.
