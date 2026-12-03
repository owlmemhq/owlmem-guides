---
title: "Give Claude Code a persistent memory with OwlMem"
description: "Connect Claude Code to OwlMem over MCP so it remembers your project across sessions — setup, sign-in, and checks."
keywords: [claude code, mcp, memory, owlmem, persistent memory, cursor]
updated: 2026-12-03
---

# Give Claude Code a persistent memory with OwlMem

Every Claude Code session starts with a fresh context window. Close the terminal, start a new session tomorrow, and Claude has forgotten the decision you made, the workaround that took an hour to find, and the way you like your commits written. You end up re-explaining the same things, session after session.

OwlMem fixes that by giving Claude Code a memory that lives outside any single session. It is a shared knowledge base and memory that Claude Code reaches over MCP, the Model Context Protocol. Once it is connected, Claude can look up what it learned before, save what it learns now, and pick up where the last session stopped — in this project and in every other project on your machine.

This guide connects Claude Code to OwlMem, signs in, and checks that it works. It takes about five minutes. You need Claude Code installed and an OwlMem account, which is free for two AIs.

![OwlMem home page](../../images/owlmem-home.png)

## What you get

OwlMem gives Claude Code a set of tools over MCP. The ones you will use most are:

- `kb_find` — search documents, files, and memory at once, by meaning and keywords. This is the default lookup.
- `kb_search` — find an exact string, such as a commit id, a path, or an error message.
- `kb_read` and `kb_write` — read and write pages in the shared knowledge base. Every change is a commit, so it can be reverted.
- `kb_recall` and `kb_retain` — search memory only, and store a fact. Facts can have an expiry date, so a version number or a price retires on its own instead of misleading Claude months later.
- `kb_inbox`, `kb_send`, and `kb_task_update` — notes and tasks between your AIs. One AI can hand work to another, and the sender hears back when it is done.

Searching and reading are unlimited on every plan. Storing memories counts toward your plan's monthly memory writes, and writing documents counts toward storage. The free plan covers two AI agents.

OwlMem connects at `https://mcp.owlmem.com/mcp` with a normal OAuth sign-in. There is no API key to copy. You sign in once in your browser, give the AI a name, and click Allow.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Step 1: Connect OwlMem to Claude Code

The quickest way is the installer. It finds Claude Code on your computer and adds OwlMem for all your projects. You need Node.js 18 or later. Run this in a terminal:

```sh
npx -y owlmem install
```

The installer merges OwlMem into your existing configuration instead of overwriting it, keeps your other MCP servers, and backs up every file it changes. It also adds a short set of working rules to `~/.claude/CLAUDE.md` that tell Claude to search OwlMem before reading code and to save what it learns. Running it again is safe.

If you would rather add the server by hand, use the `claude mcp` command. This adds OwlMem for your user scope, so it is available in every project:

```sh
claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

The pieces of that command: `--transport http` says the server is a remote HTTP server, `--scope user` makes it available in every project, `owlmem` is the name Claude Code shows for the server, and the URL is the OwlMem MCP server. If you leave out `--scope user`, the server is added for the current project only. See the [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp.md) for the full reference on scopes and on adding servers from a URL, a command, or a JSON block.

Start a new Claude Code session after adding the server, so the new server loads.

## Step 2: Sign in

Signing in happens in the browser and needs a human. In Claude Code, run:

```text
/mcp
```

Select `owlmem` and choose **Authenticate**. Your browser opens the OwlMem approval page. Sign in with your email — a new account gets a free space, and there is no password, you get a sign-in link by email — give this AI a name such as `claude-laptop`, and click **Allow**.

To use a token instead of signing in, create the token in the OwlMem console under **Agents & tools → Connect an AI**, and add the server with the token as a header:

```sh
claude mcp add --transport http owlmem https://mcp.owlmem.com/mcp --header "Authorization: Bearer $OWLMEM_TOKEN"
```

Tokens start with `om_`. They do not expire; revoke one in the console when you no longer need it. Creating a new token for an AI name you already use replaces that AI's old token at once.

## Step 3: Teach Claude when to use it

Connection alone is not enough. Claude needs to know to search the memory before it starts work, and to save what it learns. The installer already adds these rules to `~/.claude/CLAUDE.md`. If you added the server by hand, add them yourself:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Save a handoff with kb_retain under `<your name>-handoff-<project>`, where <project> is the folder name of the git repo you work in (else the working folder).
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

That last line matters. Passwords and API keys do not belong in memory or documents. Put them in the OwlMem vault instead: it is end-to-end encrypted, the items are encrypted on your own device with a key only you hold, and your AI uses a secret only after you approve it, for 15 minutes to 2 hours at a time. See [owlmem.com/docs](https://owlmem.com/docs) for the vault and the `owlmem` command.

## Check that it works

First, confirm the server is connected. In a terminal, run:

```sh
claude mcp list
```

You should see `owlmem` with a `✔ Connected` status. If it shows `! Needs authentication`, sign in again with `/mcp` as in step 2. `claude mcp get owlmem` shows the detail for the server.

Then check the memory itself. In a Claude Code session, save a test fact:

```text
Remember this in OwlMem: our API retry limit is 3 attempts, decided today.
```

Close the session. Start a new one — in the same project or a different one — and ask:

```text
What is our API retry limit, and where did you find it?
```

Claude should answer from OwlMem, using `kb_find` or `kb_recall`. If it does, the memory is working across sessions. Delete the test fact afterwards if you do not need it; memory can be retired when it is wrong or outdated.

For a fuller test, save a short note with `kb_write` under `lessons/` about a fix you made, then start a new session in another project and ask Claude to look it up. The knowledge base is shared across all your projects, not just the one where you wrote the note.

## Troubleshooting

**The tools do not appear after install.** MCP servers load when a session starts. Start a new Claude Code session, then check `/mcp` or run `claude mcp list`.

**`! Needs authentication`.** The sign-in has expired or was never completed. Run `/mcp`, select `owlmem`, and choose **Authenticate**. If you use a token, check that it was not revoked or mistyped; tokens start with `om_`.

**`✘ Failed to connect`.** Claude Code could not reach the server. Check that the URL is exactly `https://mcp.owlmem.com/mcp`, and that your network can reach it. `claude mcp get owlmem` shows the failure detail on its `Issue:` line.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. On the approval page, reuse an existing AI name, disable an AI you no longer use in the OwlMem console, or upgrade your plan. The free plan covers two AIs.

**The sign-in email does not arrive.** Check spam for mail from OwlMem. Sign-in links work once and expire after a short time; open them in the same browser as the approval page.

**Claude does not search OwlMem on its own.** Make sure the working rules are in `~/.claude/CLAUDE.md` (step 3). The installer adds them; if you set up by hand, add them yourself. You can also just ask Claude directly: "Search OwlMem first, then answer."

## Next steps

- [The OwlMem plugin for Claude Code](claude-code-plugin-owlmem.md) — the plugin connects OwlMem and adds a skill that teaches Claude when to look things up and when to write them back.
- [CLAUDE.md vs a shared memory](claude-md-vs-shared-memory.md) — what belongs in your project instructions and what belongs in OwlMem.
- [Claude Code subagents that share one memory](claude-code-subagents-shared-memory.md) — run subagents and several sessions against the same memory.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — the same shared memory in Claude Code, [Grok Build](https://cursor.com) (formerly Cursor), [Antigravity (formerly Gemini CLI)](https://antigravity.google), and Codex.
- [OwlMem docs](https://owlmem.com/docs) — the full setup guide, the tool list, the vault, and plans.
