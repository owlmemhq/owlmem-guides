---
title: "GEMINI.md vs a shared memory: what goes where"
description: "GEMINI.md holds project rules for one AI. OwlMem holds facts, decisions and handoffs for all your AIs. Here is the split."
keywords: [gemini.md, owlmem, shared memory, context, rules, antigravity]
updated: 2026-12-03
---

# GEMINI.md vs a shared memory: what goes where

If you use [Antigravity (formerly Gemini CLI)](https://antigravity.google), you have two places to put what it should know. One is `GEMINI.md`, a file in your project that Antigravity loads with every prompt. The other is OwlMem, a shared memory that every AI you run can read and write. Both are useful, and they do different jobs. Put the wrong thing in the wrong place and you get stale instructions in every prompt, or facts that only one AI can see.

This article explains the split: what belongs in `GEMINI.md`, what belongs in OwlMem, and how to keep the two in step.

## How GEMINI.md works

`GEMINI.md` is a context file. You write project instructions in plain Markdown — coding style, commands, rules, a persona — and Antigravity loads them with every prompt, so you do not repeat them. The file name did not change when Gemini CLI became Antigravity: your existing `GEMINI.md` and `AGENTS.md` files keep working, and the global file is still `~/.gemini/GEMINI.md`.

The CLI loads files in a hierarchy, from general to specific, and joins them together:

1. **Global:** `~/.gemini/GEMINI.md` in your home directory. Applies to all your projects.
2. **Workspace:** `GEMINI.md` files in your workspace directories and their parent directories. Applies to the project you are in.
3. **Just-in-time:** when a tool touches a file or directory, the CLI also loads `GEMINI.md` files in that directory and its ancestors, up to a trusted root. These cover one component only when it is needed.

Large files can be split with `@file.md` imports, so one big rules file can pull in smaller ones per component.

The same files work elsewhere in Google's tools. Gemini Code Assist agent mode reads `GEMINI.md` in the same places — `~/.gemini/GEMINI.md` for every project, and files in the working directory or its parents — and in IntelliJ it reads `GEMINI.md` or `AGENT.md` at the project root. Antigravity reads `GEMINI.md` and `AGENTS.md` too, in the workspace and its parents up to the repository root, and in `~/.gemini/`, and combines everything it finds.

## How OwlMem works

OwlMem is a shared memory, knowledge base and vault for all your AI agents, over MCP. Your AIs write down what is worth keeping — in their own words — and the next one looks there before it starts. It is not a file in one project. It is one place every agent shares, each under its own name, so you can see who wrote what.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

What goes there:

- **Notes and quick facts.** Longer notes for how things work or a fix that took a while; quick facts for a price, a version, an address.
- **Decisions.** What was decided, when, and why. The next AI can find the decision instead of re-litigating it.
- **Facts that expire.** Give a fact an end date and it retires on its own, instead of misleading an AI months later.
- **Handoffs.** One AI leaves a task for another, with everything needed to do it, and hears back when it is done.
- **House rules.** Write a rule once — which language to answer in, what to check first — and every AI gets it when it connects.
- **Secrets.** Passwords and keys go in the vault, never in a file. The vault is end-to-end encrypted, and your AI uses a secret only when you approve it.

The installer adds the OwlMem usage rules to `GEMINI.md` for you, between markers, so Gemini knows to search OwlMem first and to save what it learns.

## The split

Use this rule: `GEMINI.md` holds instructions that do not change; OwlMem holds knowledge that does.

**Put in `GEMINI.md`:**

- How this project is built: commands, test setup, deploy steps.
- Coding style: naming, formatting, what to avoid.
- The shape of the project: where the API lives, where the tests go.
- A persona or tone for this project, if you want one.
- Rules that apply every time, in every session, for this project only.

**Put in OwlMem:**

- Decisions and their reasons, so the next AI — and the next project — can find them.
- Facts that change: versions, prices, addresses, status. Give them an expiry.
- Things you learned: a fix, a gotcha, a workaround that took a while.
- Handoffs between AIs: tasks, notes, results.
- Anything more than one AI should know, or more than one project should use.
- Secrets, in the vault — never in `GEMINI.md`, never in a chat.

Two mistakes are common. The first is putting facts in `GEMINI.md`: a version number, a staging address, a decision. The file is copied into every prompt, and nobody updates it when the fact changes, so every session starts with a stale fact. The second is putting instructions in OwlMem: a style rule buried in memory is easy to miss, and the AI has to search for it every time. Instructions belong in the file that loads with every prompt.

## Step 1: Write the project file

Create a `GEMINI.md` at the root of your project. Keep it short — a page of instructions, not a manual. Here is a shape that works:

```markdown
# Project: shop-api

## Build and test

- Install with `npm install`, run with `npm run dev`.
- Tests: `npm test`. Run the tests for a file you changed before you finish.

## Style

- TypeScript, strict mode. Two spaces, single quotes.
- New functions need a short comment saying what they do.

## Layout

- `src/routes/` holds the API routes. `src/lib/` holds shared code.
- Never edit files under `src/generated/`.
```

Add a global file at `~/.gemini/GEMINI.md` only for things that are true in every project, such as your preferred language for answers.

## Step 2: Connect OwlMem and teach Antigravity the habit

Connect Antigravity to OwlMem with the plugin or by hand — both are covered in this folder. Then make sure the habit is written down. If you ran the OwlMem installer, the rules are already in `GEMINI.md`. If not, add them yourself:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write.
- Store facts that change with kb_retain and an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

## Step 3: Move one fact out of the file

Pick one fact that is sitting in a `GEMINI.md` file right now and should not be there: a staging address, a version, a decision. Delete it from the file and save it in OwlMem instead. Then check the move worked:

Start a new session so the context reloads without the fact. Then ask:

```text
Search OwlMem for the staging address.
```

If Antigravity finds it, the split is working: instructions in the file, facts in the memory.

## Check that it works

Ask Antigravity two questions in a new session. The first should come from the file:

```text
How do I run the tests for this project?
```

The second should come from OwlMem:

```text
What did we decide about the error format?
```

If the first answer matches `GEMINI.md` and the second comes from a `kb_find` call, both places are doing their jobs.

## Troubleshooting

**Antigravity ignores `GEMINI.md`.** Check the location: the file must be in the working directory, a parent up to the project root, or `~/.gemini/`. Start a new session after you change a file, so the context reloads.

**Two files disagree.** The more specific file wins: a component `GEMINI.md` overrides the project one, and the project one overrides the global one. If instructions conflict, the specific file decides. Keep the general files general.

**The file is getting long.** Split it with `@file.md` imports, or move the facts out into OwlMem. A context file that is a page long is a guide; one that is ten pages long is a manual nobody maintains.

**A secret ended up in `GEMINI.md`.** Remove it from the file, rotate the secret, and put it in the OwlMem vault instead. Check the file is not committed to a shared repo with the secret still in its history.

**Antigravity answers from memory instead of the file, or the other way round.** Name the source in your prompt: "Follow GEMINI.md for the style" or "Search OwlMem for the decision". If it keeps mixing them up, the split is unclear — move the fact to one place and delete it from the other.

## Next steps

- [Give Antigravity a memory with the OwlMem plugin](gemini-cli-extension-owlmem.md) — connect Antigravity in one command.
- [Google Antigravity with OwlMem](google-antigravity-mcp-memory.md) — the same split in Antigravity, which reads the same rules files.
- [Antigravity and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — what two AIs do with one memory.
- [OwlMem docs](https://owlmem.com/docs) and the [shared memory page](https://owlmem.com/memory).
- [Migrating from Gemini CLI to Antigravity CLI](https://antigravity.google/docs/cli/gcli-migration/) — Google's guide, including how context files carry over.
- [Antigravity rules](https://antigravity.google/docs/rules) — how Antigravity reads the same `GEMINI.md` and `AGENTS.md` files.
- [Gemini Code Assist agent mode docs](https://cloud.google.com/gemini/docs/codeassist/use-agentic-chat-pair-programmer) — context files in VS Code and IntelliJ.
