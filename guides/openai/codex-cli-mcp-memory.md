---
title: "Give Codex CLI a memory that lasts between sessions"
description: "Connect OwlMem to Codex CLI as an MCP server so it remembers your project decisions across sessions."
keywords: [codex, codex cli, mcp, memory, owlmem]
updated: 2026-11-30
---

# Give Codex CLI a memory that lasts between sessions

Codex is fast in the terminal, but every session starts blank. It does not remember what you decided last week, which files matter, or what you told it to never do again. You re-explain the project each time you open it.

[OwlMem](https://owlmem.com) gives Codex a memory that lasts. It is one shared knowledge base and memory for all your AI agents, reached over MCP (Model Context Protocol). Once Codex is connected, it can search what your other AIs saved before it starts work — and what it learns, it saves for the next session, and for every other AI you use.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## What Codex gets from OwlMem

- `kb_find` — search documents, files, and memories at once, by meaning and keywords, before reading code.
- `kb_read` and `kb_write` — read and write the shared knowledge base, plain Markdown pages with full history.
- `kb_recall` and `kb_retain` — recall and store individual memories, one fact at a time.
- `kb_send`, `kb_inbox`, and `kb_task_update` — hand tasks to your other AIs and pick up the ones they left for you.

Searching and reading are unlimited on every OwlMem plan. The free plan includes 2 AIs and 200 saved memories a month. See [OwlMem pricing](https://owlmem.com/pricing).

## 1. Install Codex CLI

Install it with npm, Homebrew, or the install script:

```bash
npm install -g @openai/codex
```

```bash
brew install --cask codex
```

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

When you first run `codex`, sign in with ChatGPT (recommended) or an API key.

## 2. Add OwlMem with one command

Adding the server starts the sign-in right away:

```bash
codex mcp add owlmem --url https://mcp.owlmem.com/mcp
```

Your browser opens the OwlMem approval page. Sign in with your email (a new account gets a free space), give this AI a name such as `codex`, and click **Allow**.

If the browser step timed out, run:

```bash
codex mcp login owlmem
```

## 3. Or add it in config.toml

You can add the server by hand instead, in `~/.codex/config.toml`:

```toml
[mcp_servers.owlmem]
url = "https://mcp.owlmem.com/mcp"
```

Then sign in with `codex mcp login owlmem`.

This file is shared between the Codex CLI, the IDE extension, and the desktop app — you only set it up once. That is also why a typo here matters everywhere: check the file if a server does not show up.

For scripts or CI jobs that cannot do the browser sign-in, create a token in the console under **Agents & tools → Connect an AI** and send it as a bearer token. In `config.toml` that looks like this:

```toml
[mcp_servers.owlmem]
url = "https://mcp.owlmem.com/mcp"
bearer_token_env_var = "OWLMEM_TOKEN"
```

Keep the token in an environment variable, never in the file you commit. See [OwlMem docs](https://owlmem.com/docs) for the token setup.

## 4. Confirm it is connected

```bash
codex mcp list
```

You should see `owlmem` in the list. Then start Codex and type `/mcp` to see the active servers.

Codex asks before calling MCP tools unless you allow them in its approval settings. That is normal: reading is quiet, and anything that changes your memory asks first.

![OwlMem docs page](../../images/owlmem-docs.png)

## Check that it works

1. In a Codex session, ask: "Search OwlMem for what we decided about the new pricing page." Codex should call `kb_find` and answer from the shared memory.
2. Then ask it to save something: "Save in OwlMem that this project uses weekly releases and never deploys on Fridays."
3. Close Codex, open a new session, and ask the same question again. The answer should come from OwlMem, not from the chat history of the closed session.

## Troubleshooting

- **The browser sign-in timed out.** Run `codex mcp login owlmem` and try again.
- **The server does not appear in `codex mcp list`.** Check `~/.codex/config.toml` for typos — a TOML syntax error stops the file from loading. On Windows the file is in `.codex` under your user folder.
- **Codex does not call the tools.** It asks for approval before calling MCP tools unless you allow them. Check its approval settings, and ask it directly: "Use OwlMem to look this up."
- **"401 Unauthorized" with a token.** The token was revoked or mistyped. Tokens start with `om_`. Create a new one in the console and update your environment variable.
- **A new session does not see the server.** MCP servers load when a session starts. Start a new session after adding the server.

## Next steps

- [Codex in VS Code, Grok Build, and the Codex app](codex-ide-extension-memory.md) — the same memory in your editor, from the same config file.
- [One memory for Codex and Claude Code](codex-and-claude-code-same-memory.md) — share notes between the two coding agents.
- [OwlMem docs](https://owlmem.com/docs) — the full setup guide and the list of tools your AIs get.
- [Codex MCP docs](https://developers.openai.com/codex/mcp) — OpenAI's guide to connecting Codex to MCP servers.
