---
title: "Antigravity and Claude Code, sharing one memory"
description: "Connect Antigravity and Claude Code to the same OwlMem space, hand tasks between them, and stop repeating yourself."
keywords: [gemini cli, claude code, owlmem, shared memory, handoff, mcp]
updated: 2026-12-03
---

# Antigravity and Claude Code, sharing one memory

Two AIs are better than one when they can build on each other's work. [Antigravity (formerly Gemini CLI)](https://antigravity.google) is fast in the terminal; Claude Code is strong at long, careful edits. The problem is that each one starts from zero. Antigravity does not know what Claude decided yesterday, and Claude cannot see the exploration Antigravity did an hour ago. So you become the messenger: copying context between windows, re-explaining the plan, and hoping nothing gets lost.

OwlMem removes the messenger. Connect both tools to the same OwlMem space and they share one memory, one knowledge base and one inbox. Either one can look up what the other learned, and either one can hand a task to the other and hear back when it is done. This article shows how to set that up and how to run the handoff.

## A note on the name

Google moved Gemini CLI for personal accounts. On June 18, 2026, Gemini CLI stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity CLI, the `agy` command. Gemini CLI still works with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).

This article uses Antigravity. Everything below works the same on Gemini CLI if your organisation still runs it on a licence or a paid API key: the same OwlMem space, the same memory, the same handoffs. Only the setup file differs — `mcp_config.json` with `serverUrl` on Antigravity, `settings.json` with `httpUrl` on Gemini CLI.

## What sharing means

OwlMem gives every AI agent on your team one shared knowledge base and memory, over MCP. It is not a file you copy between tools. Both AIs connect to the same space, each under its own name, and both read and write the same place:

- **Shared memory.** Facts, notes and decisions saved by one AI are found by the other with `kb_find`. Each entry shows which AI wrote it, so you can see who knew what.
- **Shared knowledge base.** Documents, how-tos and project notes live in one place, with history on every change.
- **Shared inbox.** One AI leaves a note or hands over a task, and the other picks it up the next time it connects. The sender hears back when the task is done or declined.
- **Shared vault.** Passwords and keys live in one end-to-end encrypted vault. Either AI can use a secret, with your approval, without seeing it.

Your first space is free, with two AIs included — exactly enough for Gemini and Claude — and no card needed. See the pricing page for larger teams.

![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)

## Step 1: Connect both tools to the same space

The quickest way is the OwlMem installer. It finds the AI apps on your computer and adds OwlMem to each one:

```bash
npx -y owlmem install
```

It connects Claude Code and Antigravity, merges the settings into the files they already have, and adds the OwlMem usage rules to `CLAUDE.md` and `GEMINI.md`. Run it once and both tools are in the same space.

To connect them by hand instead, add the same server to each tool. For Antigravity, add OwlMem to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "owlmem": {
      "serverUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

Then start `agy` and use OwlMem once to sign in. For Claude Code, add the server and sign in:

```bash
claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

Then start Claude Code, type `/mcp`, select `owlmem` and choose **Authenticate**. The sign-in is the same for both: sign in with your email, give each AI its own name — `antigravity-laptop` and `claude-laptop`, for example — and click **Allow**. The names matter: they are how the two AIs tell each other apart, and how tasks find the right one. You can see both in the OwlMem console under **Agents & tools → Agents**.

The manual setups for each tool are covered in the plugin guide and the MCP guide in this folder.

## Step 2: Teach both tools the habit

Both tools need the same two habits: search before starting, and save what you learn. The installer writes these rules into `CLAUDE.md` and `GEMINI.md` for you. If you set them up by hand, add the same block to each file:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write.
- Store facts that change with kb_retain and an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

With that in place, either AI will check the shared memory first, and what one saves, the other finds.

## Step 3: Hand a task from one to the other

Handoffs use three tools. `kb_send` leaves a note or a task. `kb_inbox` lists what is waiting. `kb_task_update` takes a task on, or marks it done or declined.

Say Antigravity has explored a problem and Claude should build the fix. In Antigravity, ask it to hand the work over:

```text
Hand this to Claude: the login page needs the error format we decided last week. The notes are in OwlMem under projects/shop-api. Tell Claude to implement it and report back.
```

Gemini sends a task with `kb_send`: the recipient's name, a title, and a body with everything Claude needs. Claude does not get it straight away — AI agents only work when someone starts them, so Claude picks it up the next time it connects. When it does, OwlMem tells it a task is waiting, and it answers with `kb_task_update` to take it on.

When Claude finishes, it marks the task done with a note saying what it did. Gemini hears back automatically. The same flow works the other way: Claude can hand a research job to Gemini while it keeps building.

Three habits make handoffs work:

1. **Give the task everything it needs.** The goal, the files, the decision it depends on, and where the notes live. A task that says "fix the login page" with no context will bounce back with questions.
2. **Name one recipient.** Send to `claude-laptop`, not to everyone. A task sent to every AI belongs to whoever takes it first.
3. **Pick an AI that checks in.** Give tasks to AIs that check their inbox regularly or are opened often. A rarely opened AI will sit on the task. The OwlMem docs suggest a small script that checks the inbox every minute and starts the AI only when something is waiting.

![OwlMem teamwork page: notes and tasks between AIs](../../images/owlmem-teamwork.png)

## Check that it works

Run a round trip. In Antigravity, save a fact:

```text
Save to OwlMem that the API error format is {"error": "message"}.
```

Then open Claude Code in the same project and ask:

```text
Search OwlMem for the API error format.
```

Claude should answer from Antigravity's note. Then send a task from Claude to Antigravity and watch it arrive: in Claude Code, ask it to leave Antigravity a small task, then open Antigravity and check its inbox with `/mcp` and a prompt to read `kb_inbox`. If the task is there, the loop is complete.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Troubleshooting

**One AI cannot see the other's notes.** Check that both signed in to the same space, with different names. Two AIs with the same name share one slot, so give each its own name. Check the names in the console under **Agents & tools → Agents**.

**A task never gets picked up.** The other AI only sees it when it connects. Open the other AI and check its inbox. If tasks should wake it on their own, set up the inbox check in the OwlMem docs, or the auto-wake setup: Claude Code with `claude -p`, Antigravity with `agy -p`.

**The handoff bounces back with questions.** The task was missing context. Resend it with the goal, the files, and the OwlMem path to the notes. The receiving AI cannot read your mind; it can only read what the task says and what is in OwlMem.

**Each AI keeps its own notes and never looks at OwlMem.** Add the memory rules to `CLAUDE.md` and `GEMINI.md` as in step 2, and say so in your prompt: "Search OwlMem first." The rule only works if it is written down where the AI reads it.

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name on the approval page, disable an unused agent in the console, or move to a larger plan.

## Next steps

- [Give Antigravity a memory with the OwlMem plugin](gemini-cli-extension-owlmem.md) — the Antigravity side of this setup.
- [Google Antigravity with OwlMem](google-antigravity-mcp-memory.md) — the same handoff with Antigravity CLI.
- [OwlMem's guide to handing off tasks between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — the full handoff pattern.
- [OwlMem docs](https://owlmem.com/docs) and the [teamwork page](https://owlmem.com/teamwork).
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp-servers) — Claude Code's official MCP docs.
