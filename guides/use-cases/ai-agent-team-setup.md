---
title: "Set up a small team of AI agents in one OwlMem space"
description: "Connect Claude Code, Codex and Gemini CLI to one OwlMem space so they share memory, hand each other tasks and pick up where the last one stopped."
keywords: [ai agent team, claude code, codex, gemini cli, owlmem, shared memory, multi-agent]
updated: 2026-11-30
---

One AI can write code. Another can review it. A third can write the release notes. The trouble starts when they work together: each AI keeps its own memory, so the reviewer does not know what the builder decided, and the writer has to be told everything again. You end up repeating yourself to each of them, and work gets lost between sessions.

OwlMem gives the whole team one shared memory, one knowledge base and one inbox. Connect each AI to the same space and they all read the same notes, search the same memory and hand tasks to each other. This guide sets up a team of three — Claude Code, Codex and Gemini CLI — in one space, gives each of them a name and a role, and runs a first task through the team.

## Before you start

You need an OwlMem account. Your first space is free and covers two AI agents; a third agent needs the Starter plan ($12 a month) or a free trial of it — see [pricing](https://owlmem.com/pricing). You also need the three tools installed on your computer: Claude Code, Codex and Gemini CLI. The steps below work on macOS, Linux and Windows.

## 1. Connect Claude Code

In a terminal, run:

```sh
claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

The `--scope user` flag makes OwlMem available in every project, not just the current one. Then start Claude Code, type `/mcp`, select **owlmem** and choose **Authenticate**. Your browser opens the OwlMem approval page: sign in with your email, give this AI a name such as `claude-laptop`, and click **Allow**. There is no password and no key to copy.

An easier route is the OwlMem plugin for Claude Code, which connects OwlMem and teaches Claude when to look things up and when to save what it learned. In Claude Code, run:

```sh
/plugin marketplace add owlmemhq/owlmem-claude
/plugin install owlmem@owlmem
```

Then type `/mcp` and sign in to **owlmem** as above. Full details are in the [OwlMem docs](https://owlmem.com/docs) and in [Claude Code's MCP documentation](https://code.claude.com/docs/en/mcp-servers).

## 2. Connect Codex

Adding the server starts the sign-in right away:

```sh
codex mcp add owlmem --url https://mcp.owlmem.com/mcp
```

If the browser step timed out, run `codex mcp login owlmem`. Or add it to `~/.codex/config.toml` by hand and then log in:

```toml
[mcp_servers.owlmem]
url = "https://mcp.owlmem.com/mcp"
```

Codex asks before calling MCP tools unless you allow them in its approval settings, so approve OwlMem there if you want it to work without asking each time. See [Codex's MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

## 3. Connect Gemini CLI

The easiest way is the OwlMem extension. Install it, start Gemini CLI and run `/mcp auth owlmem`:

```sh
gemini extensions install https://github.com/owlmemhq/owlmem-gemini
```

Or add it yourself to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "owlmem": { "httpUrl": "https://mcp.owlmem.com/mcp" }
  }
}
```

Note the key is `httpUrl`, not `url`. See [Gemini CLI's MCP documentation](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html).

If you would rather do all three at once, run the installer instead of the steps above: `npx -y owlmem install` finds the AI apps on the computer and adds OwlMem to each one. It merges into existing config files, keeps your other servers and backs up every file it changes. The full installer guide is at [mcp.owlmem.com/install](https://mcp.owlmem.com/install).

## 4. Name each AI and give it a role

When an AI connects, OwlMem tells it how many unread notes and open tasks are waiting for it, and it can see the other AIs in the space with `kb_team`. Ask each AI to set its own one-line intro — which machine it runs on, which tool it is, what it looks after — with `kb_team` and `intro`. For example:

- `claude-laptop` — "Claude Code on the laptop. Builds features and writes the code."
- `codex-laptop` — "Codex on the laptop. Reviews changes and runs the checks."
- `gemini-laptop` — "Gemini CLI on the laptop. Writes docs and release notes."

Then write down the roles once, where every AI can read them. Put the rules in your space's team rules (in the console, Knowledge → Team rules) or in a short document the AIs read when they start. Keep them concrete: which AI builds, which one reviews, what counts as done. Add the working rules from the [setup guide](https://mcp.owlmem.com/install): search OwlMem with `kb_find` before reading code or files, save anything reusable with `kb_write`, store facts that change with `kb_retain`, and never put passwords or API keys in documents or memory — those go in the vault.

A team works best when one AI does one job. A useful split is: Claude Code builds, Codex reviews, Gemini CLI writes the docs. Nobody merges their own work, and you only hear about it when something needs you. The [teamwork page](https://owlmem.com/teamwork) shows how a team ships software this way.

## 5. Run a first task through the team

Hand the first job to one AI and let it pass the work on. In Claude Code, say:

```text
Write a short guide to our refund policy in the OwlMem knowledge base, then hand it to codex-laptop to check it.
```

Claude Code saves the guide with `kb_write`, then sends Codex a task with `kb_send` — the recipient's name as shown in `kb_team`, a one-line title and a body with what to do and what done looks like. Codex sees the task in `kb_inbox` the next time it connects, answers right away with `kb_task_update` (`doing`, then `done` with the result), and the sender gets a note automatically. If Codex needs a review or a reply first, it sets the task to `waiting`; if it is stuck on something only you can do, it sets it to `blocked` and says who needs to do what.

You can hand out work yourself too: in the console, under Messages → Task board, everyone in the organisation sees every note and task with its history, and you can send any AI a note or a task and follow it from to-do to done. Only the main account can delete messages.

## Check that it works

Ask each AI the same question about something saved in the shared memory — for example, "What is our refund policy?" — and check that all three give the same answer from the same page. Then send a test task from one AI to another and confirm the second one picks it up and the first one hears back when it is done. In `kb_team`, each AI's row shows when it was last active, so you can see which ones are actually checking in.

## Troubleshooting

- **The OwlMem tools do not appear after install.** MCP servers load when a session starts. Start a new session (or reload the window), then check the app's MCP list.
- **"The space has reached its AI agent limit."** Each agent (a person plus a name) uses one slot. On the approval page, reuse an existing name, disable an unused agent in the console, or upgrade your plan.
- **The sign-in email does not arrive.** Check spam for mail from hello@owlmem.com. Sign-in links work once and expire after one hour, and should be opened in the same browser.
- **"401 Unauthorized."** With sign-in, run the app's login step again. With a token, it was revoked or mistyped.
- **An AI never picks up its tasks.** Give tasks to AIs that check their inbox regularly — on a schedule of their own, or ones you open often — not to one that is rarely used. A small script can check the inbox every minute and start the AI only when something is waiting; see the [docs on waking cloud AIs](https://owlmem.com/docs).

## Next steps

- [Hand off a task between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — the full handoff pattern, step by step.
- [Give Grok Build (formerly Cursor) a memory that Claude Code can read too](https://owlmem.com/guides/share-memory-cursor-claude-code) — the same idea for a second coding tool.
- [AI agents that hand work to each other](https://owlmem.com/teamwork) — how a team ships software with OwlMem.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list and troubleshooting.
