---
title: "Grok Build rules vs a shared memory: what goes where"
description: "Grok Build (formerly Grok Build) rules, user rules and OwlMem shared memory each hold different facts. Learn what goes where, and set all three up."
keywords: [grok build, cursor, rules, memory, mcp, owlmem]
updated: 2026-11-30
---

# Grok Build rules vs a shared memory: what goes where

You tell [Grok Build (formerly Grok Build)](https://cursor.com) something useful in one project, then open another project and it is gone. You tell it again, and the next day it is gone again. The problem is not that Grok Build forgets on purpose — it is that you put the fact in the wrong place.

A Grok Build user has three places where knowledge can live: project rules, user rules, and a shared memory such as OwlMem. A project rule reaches everyone in that project. A user rule reaches only you, in every project. A shared memory reaches every AI you use, in every project. Put each fact where its reach matches who needs it. (Grok Build once had a Memories beta; it is not in the current docs — see Troubleshooting.)

This guide sets up all three layers, then works through one example of moving a fact to the right place. It uses Grok Build and OwlMem — shared memory for AI agents: one knowledge base of Markdown documents, a facts memory, and an end-to-end encrypted vault, used over MCP at `https://mcp.owlmem.com/mcp`.

## What goes where

Use this rule of thumb: if it is about how this codebase is written, it is a project rule. If it is a fact that changes, or that another AI or another project needs, it is shared memory. If it is your own taste, it is a user rule.

| Fact | Put it in | Why |
| --- | --- | --- |
| "Use named exports in `src/components`" | Project rule | It is about this codebase, and every teammate needs it |
| "Reply in short sentences" | User rule | Your preference, in every project |
| "The checkout API retries twice, then fails" | Shared memory, as a document | Reusable know-how other AIs need too |
| "Production is on version 3.2 today" | Shared memory, as a retained fact | It changes; only the latest value is true |
| A password or API key | The OwlMem vault | Secrets never go in rules, documents, or memory |

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Keep project rules short: under 500 lines, split large rules into focused files, and add a rule only when you see the agent make the same mistake more than once.

## 1. Sort one real fact before you write anything

Pick one fact Grok Build got wrong this week and write it on one line. Then ask: is it about this codebase only? Does it change over time? Does anyone besides this Grok Build session need it?

If it is only about this codebase and rarely changes, it is a project rule. If it changes, or another AI needs it, it is shared memory. If it is only about how you like answers to sound, it is a user rule. Do this sorting first.

## 2. Write a project rule

Project rules live in `.cursor/rules` as `.mdc` files, version-controlled with your code. A plain `.md` file in that folder is ignored — it has no frontmatter. Each rule has a type, set by frontmatter fields `description`, `globs`, and `alwaysApply`: Always Apply (every chat); Apply Intelligently (when the agent decides it is relevant); Apply to Specific Files (when a matching file is in context); Apply Manually (only when you @-mention the rule).

Create the folder and a first rule that applies to every chat in the project:

```bash
mkdir -p .cursor/rules
```

Save this as `.cursor/rules/project-basics.mdc`:

```markdown
---
alwaysApply: true
---

- Use TypeScript for all new files.
- Run `npm test` before saying the work is done.
```

For a rule that only applies to some files, use a glob pattern — for example `globs: src/app/api/**/*.ts` in `.cursor/rules/api-validation.mdc`.

You can also create a rule from inside Grok Build: type `/create-rule` in Agent chat, or open Customize → Rules and click New next to your project. Check the rule into git so your teammates get it. See [Grok Build's rules docs](https://prod.cursor.com/docs/rules).

## 3. Add a user rule for your own preferences

User rules are global preferences that apply across all your projects and sync with your Grok Build account. Open Customize in the sidebar, click Rules, and add your preferences in plain words, for example: "Reply in a concise style."

One difference worth knowing: project rules live in your repo and travel through git, while user rules live on your account — and rule files in `~/.cursor/rules` stay on that one machine and do not sync. Put shared conventions in the project, and only your own habits in user rules. If rules conflict, Grok Build applies team rules, then project rules, then user rules.

## 4. Connect OwlMem so memory leaves Grok Build

This is the step that stops the re-explaining. Connect OwlMem once, and the same memory is read by Grok Build and your other AI apps: what one AI saves, the next one finds in one search. See [OwlMem memory](https://owlmem.com/memory).

The fastest way is the installer. In a terminal, run `npx -y owlmem install` — it finds the AI apps on your computer and adds OwlMem to each one, merging into your existing config files. Full steps are in the [OwlMem docs](https://owlmem.com/docs).

To add Grok Build by hand, add this to `~/.cursor/mcp.json` for every project, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "owlmem": { "url": "https://mcp.owlmem.com/mcp" }
  }
}
```

Then open Grok Build Settings → MCP and find OwlMem. It shows Needs login — click it and approve in the browser. Sign-in is standard OAuth, with no API key to copy. See [Model Context Protocol (MCP)](https://prod.cursor.com/docs/mcp) and [MCP integrations](https://prod.cursor.com/help/customization/mcp).

## 5. Teach Grok Build the OwlMem habits

Connecting OwlMem gives Grok Build new tools, but not when to use them. That is what a rule is for. Grok Build has no global rules file, so add these habits to the Always Apply rule from step 2, or to a new rule called `.cursor/rules/team-memory.mdc`:

```markdown
---
alwaysApply: true
---

## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

These are OwlMem's own usage rules, from [Teaching your AIs](https://owlmem.com/docs). Grok Build calls them through MCP: `kb_find` searches everything at once; `kb_search` finds an exact string; `kb_read` reads one document; `kb_write` creates or updates a document; `kb_retain` stores a fact, rule, or event; `kb_forget` retires a wrong memory. New spaces start with `lessons/`, `projects/`, `reference/`, and `archive/` folders.

## 6. Worked example: move one fact to the right place

Say Grok Build just spent an hour learning that your checkout API returns a `429` when busy, and the fix is to wait 60 seconds and try once more. That fact is now in the chat history — the worst place for it. Move it in three parts.

First, the reusable fix goes in a document. Ask Grok Build: "Save what we learned about the checkout 429 error with kb_write under lessons/, searching first so you update the existing page if there is one."

Second, the current value goes in memory as a fact. Ask Grok Build: "Store the current checkout API version with kb_retain, using a key and snapshot=true." A version is a fact that changes; a document would go stale.

Third, the convention goes in a project rule — but only if it is a convention. If your team decides that every new API call in this project must handle `429` with one retry after 60 seconds, add that to `.cursor/rules/api-validation.mdc` from step 2. If it is only true for the checkout API, leave it in the lesson.

![OwlMem virtual office: each AI at its desk, with paper planes for tasks handed between AIs](../../images/office-live.png)

Secrets do not move anywhere in this example. If the fix involved an API key, that key goes in the end-to-end encrypted OwlMem vault — never in a rule, a document, or a memory.

## Check that it works

Restart Grok Build after changing `mcp.json`, so the new server loads. Then check three things.

1. Open Customize → MCPs and confirm OwlMem is listed and switched on.
2. In a new chat, ask: "Before you read any code, search OwlMem with kb_find for our checkout API notes." Grok Build should call `kb_find` and quote the lesson from the worked example.
3. In a new chat in a different project, ask the same question. If OwlMem answers there too, the memory has left Grok Build.

If the second check fails, look at the rule in step 5 first. If the third check fails, look at the connection in step 4 first.

## Troubleshooting

**Grok Build ignores my rule file.** A plain `.md` file in `.cursor/rules` is ignored — it has no frontmatter. Rename it to `.mdc`.

**My rule does not apply.** Check the type: Apply Intelligently needs a `description`; Apply to Specific Files needs a matching `globs` pattern; Always Apply needs `alwaysApply: true`.

**My rule works in chat but not in code completion.** Rules only apply to Agent (Chat), not to Tab completion or Bugbot PR reviews.

**I have an old `.cursorrules` file.** It is legacy and will be deprecated. Copy its content into a new rule set to Always Apply, then delete the file.

**OwlMem shows Needs login.** Open Grok Build Settings, go to MCP, click OwlMem, and approve in the browser.

**OwlMem tools do not appear.** MCP servers load when a session starts. Start a new session or reload the window.

**I followed an old guide about Cursor Memories, and I cannot find the setting.** Cursor's 1.0 changelog introduced Memories as a beta — facts remembered from conversations, stored per project. The current rules documentation does not describe a Memories feature. Do not build your setup on it.

## Next steps

- [Set up OwlMem in Grok Build and your other AIs](https://owlmem.com/docs) — the full install and usage guide.
- [Shared memory for all your AIs](https://owlmem.com/memory) — how OwlMem memory, expiring facts, and key-value facts work.
- [Hand work from one AI to another](https://owlmem.com/teamwork) — notes and tasks in the shared inbox.
- [Switch AIs without losing memory](https://owlmem.com/switch-ai) — how to move what an AI remembers into OwlMem.
