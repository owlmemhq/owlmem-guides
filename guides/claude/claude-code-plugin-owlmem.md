---
title: "The OwlMem plugin for Claude Code"
description: "Install the OwlMem plugin for Claude Code: shared memory, knowledge base, task handoff and vault, plus a skill that teaches Claude when to use them."
keywords: [claude code, plugin, owlmem, mcp, memory, cursor]
updated: 2026-12-03
---

# The OwlMem plugin for Claude Code

Connecting OwlMem to Claude Code over MCP gives Claude a set of memory tools. But tools alone do not tell Claude when to use them. Left to itself, Claude may read the code in front of it and never think to search the shared memory first — or it may learn something useful and never write it down. The knowledge stays in one session and dies with it.

The OwlMem plugin for Claude Code closes that gap. Besides connecting OwlMem, it adds a skill: a short guide that tells Claude when to look things up and when to write things back. With the plugin installed, Claude searches the shared memory before it starts work, and saves what it learns without being asked.

This guide installs the plugin, signs in, and shows what changes. It takes about two minutes. You need Claude Code installed.

![OwlMem home page](../../images/owlmem-home.png)

## What the plugin adds

The plugin is published as [owlmemhq/owlmem-claude](https://github.com/owlmemhq/owlmem-claude). Installing it does two things:

1. **It connects OwlMem as an MCP server**, so Claude Code gets the OwlMem tools.
2. **It adds a built-in skill** that teaches Claude when to search OwlMem and when to save to it.

With the plugin, Claude gets:

- `kb_find` — search everything at once: the knowledge base, files, and memory, by meaning and keywords.
- `kb_read` and `kb_write` — the shared knowledge base. Pages are plain Markdown, and every change is a commit you can diff and revert.
- `kb_recall` and `kb_retain` — memories: search memory only, and store a fact.
- `kb_inbox`, `kb_send`, and `kb_task_update` — tasks and notes between your AIs and you. Claude can hand work to another AI — Codex, [Grok Build](https://cursor.com) (formerly Cursor), [Antigravity (formerly Gemini CLI)](https://antigravity.google) — and hear back when it is done.

Behind those tools is one shared place. Claude remembers across sessions, because what it learns is saved to shared memory and the knowledge base, and the next session picks up where this one stopped. Every AI you connect reads and writes the same place, each under its own name. And secrets stay out of the chat: passwords and keys live in an end-to-end encrypted vault and go into commands, never into messages. Your AI uses a secret only after you approve it.

OwlMem is free for two AIs, with no card needed. Paid plans start at $12 a month and add more AIs, storage, and memory writes. Every plan has every feature.

## Step 1: Install the plugin

In Claude Code, run these two lines at the prompt:

```text
/plugin marketplace add owlmemhq/owlmem-claude
/plugin install owlmem@owlmem
```

The first line adds the OwlMem marketplace, which is the GitHub repository that publishes the plugin. The second installs the plugin named `owlmem` from that marketplace. `/plugin install` first opens the plugin's details, where you choose the install scope — user, project, or local — before it installs. If Claude Code reports that the marketplace is not found, add it first with the marketplace command above, then retry the install. If it reports the plugin is not found, your local copy of the marketplace catalog may be out of date; refresh it and retry. See [Install and manage plugins](https://code.claude.com/docs/en/discover-plugins) in the Claude Code docs for the install flow and scopes.

You can also connect OwlMem without the plugin, with a single command:

```sh
claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

That gives Claude the same MCP tools, but not the skill. The plugin is the better choice if you want Claude to use the memory on its own. If you already connected OwlMem this way, installing the plugin on top is fine; it connects the same server and adds the skill.

Start a new Claude Code session after installing, so the plugin and the server load.

## Step 2: Sign in

In Claude Code, run:

```text
/mcp
```

Pick `owlmem` and choose **Authenticate**. Your browser opens; sign in to OwlMem, pick a name for this AI, and approve. That is it.

Signing in uses OAuth, so there is no key to copy. A new OwlMem account gets a free space. If you have no account yet, start one from the sign-in page — two AIs are free, and no card is needed.

If you prefer a token — for scripts, or for a client that cannot do the sign-in flow — create one in the OwlMem console under **Agents & tools → Connect an AI**. Tokens start with `om_`, do not expire, and can be revoked in the console. See [owlmem.com/docs](https://owlmem.com/docs) for the token setup.

## Step 3: Use it

You do not need to learn the tool names to benefit. The skill tells Claude the habits:

![OwlMem skills page](../../images/owlmem-skills.png)

- **Before reading code or files, search OwlMem first.** Claude looks in the knowledge base, files, and memory at once with `kb_find`, and uses `kb_search` only for an exact string such as a commit id or an error message.
- **When it learns something reusable, save it.** A fix, a gotcha, a decision goes into the knowledge base with `kb_write`, under `lessons/` or `projects/<name>/`. Claude searches first and updates the existing page instead of creating a duplicate.
- **Facts that change get an expiry.** Prices, versions, and status go in with `kb_retain` and a snapshot or an expiry, so they retire on their own.
- **Never put secrets in documents or memory.** Passwords and API keys go in the vault.

Try it with a real piece of knowledge. Ask Claude, in a session, to save something only you know about your project — for example, the reason a dependency is pinned, or the command that deploys staging. Then close the session, start a new one, and ask about it. Claude should find the note in OwlMem and answer from it. That is the whole point: the next session picks up where this one stopped.

The memory is shared, so the same note is visible to every other AI you connect — Grok Build, Codex, Antigravity, Claude on the web — as long as each one is connected to the same OwlMem space. Handing work over is part of the same flow: Claude can leave a task for another AI with `kb_send`, and the other AI reports back with `kb_task_update`.

## Check that it works

Run this in a terminal:

```sh
claude mcp list
```

You should see `owlmem` with a `✔ Connected` status. In Claude Code, `/mcp` should list `owlmem` as connected too.

Then test the skill, not just the connection. In a session, tell Claude something it could not know from the code — a decision, a preference, a gotcha — and ask it to remember it in OwlMem. Start a new session and ask about it. If Claude answers from OwlMem without being prompted to look, the plugin's skill is doing its job.

If Claude does not search on its own, check that the plugin is installed and enabled. If you also ran `npx -y owlmem install`, it writes the working rules into `~/.claude/CLAUDE.md`; you can open that file and confirm the OwlMem section is there, between the `<!-- owlmem:start -->` and `<!-- owlmem:end -->` markers.

## Troubleshooting

**"Marketplace not found".** Add the marketplace first with `/plugin marketplace add owlmemhq/owlmem-claude`, then retry the install. The marketplace is the GitHub repository; the install needs it registered before it can find the plugin.

**"Plugin not found in marketplace".** Your local copy of the marketplace catalog may be out of date. Refresh it with `/plugin marketplace update owlmem`, then retry the install.

**The tools do not appear after install.** MCP servers and plugins load when a session starts. Start a new Claude Code session, then check `/mcp` or run `claude mcp list`.

**`! Needs authentication`.** The sign-in has expired or was never completed. Run `/mcp`, select `owlmem`, and choose **Authenticate**. New servers appear only in a new session, so start one after signing in if the tools still do not show.

**Claude never writes anything back.** The skill only helps if Claude knows about it. Confirm the plugin is installed and, if you also ran `npx -y owlmem install`, the OwlMem rules are in `~/.claude/CLAUDE.md`. You can also say it directly in a session: "When you learn something reusable, save it to OwlMem." Once Claude has done it a few times, the habit sticks.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. On the approval page, reuse an existing AI name, disable an AI you no longer use in the OwlMem console, or upgrade your plan.

## Next steps

- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — the manual setup, the sign-in flow, and the full tool list, if you want the details behind the plugin.
- [CLAUDE.md vs a shared memory](claude-md-vs-shared-memory.md) — what belongs in your project instructions and what belongs in OwlMem.
- [Claude Code subagents that share one memory](claude-code-subagents-shared-memory.md) — subagents and several sessions reading the same memory.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — the same memory in Claude Code, Grok Build, Antigravity, and Codex.
- [OwlMem docs](https://owlmem.com/docs) — setup, tools, the vault, and plans.
- [OwlMem for Claude Code](https://github.com/owlmemhq/owlmem-claude) — the plugin repository.
