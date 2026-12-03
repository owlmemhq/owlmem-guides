---
title: "CLAUDE.md vs a shared memory: what goes where"
description: "CLAUDE.md holds instructions for one project. OwlMem holds facts every AI can use. Here's how to split them — and what to do when they disagree."
keywords: [claude.md, memory, owlmem, claude code, instructions, cursor]
updated: 2026-12-03
---

# CLAUDE.md vs a shared memory: what goes where

Claude Code has two places that remember things, and people mix them up. One is `CLAUDE.md`, a file in your project that tells Claude how to behave. The other is a shared memory like OwlMem, where facts, decisions, and notes live for every AI you run.

Put everything in `CLAUDE.md` and the file grows long, goes stale, and eats context in every session. Put instructions in the shared memory and Claude may never see them when it matters, because memory is something Claude searches for — it is not a standing order. The fix is to split them by kind: instructions in `CLAUDE.md`, facts in shared memory.

This guide explains what each one is for, how to decide where something goes, and how to make them work together. It assumes Claude Code is already connected to OwlMem; if it is not, start with [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md).

![OwlMem compare page](../../images/owlmem-compare.png)

## What CLAUDE.md is

`CLAUDE.md` files are Markdown files that give Claude persistent instructions for a project, your personal workflow, or your organization. You write them in plain text; Claude reads them at the start of every session. See the [Claude Code memory documentation](https://code.claude.com/docs/en/memory.md).

They can live in several places, each with a different scope:

| Scope | Location | Shared with |
| --- | --- | --- |
| User instructions | `~/.claude/CLAUDE.md` | Only you, all projects |
| Project instructions | `./CLAUDE.md` or `./.claude/CLAUDE.md` | The team, through version control |
| Local instructions | `./CLAUDE.local.md` | Only you, current project |
| Managed policy | Set by your organization | All users in the organization |

A project `CLAUDE.md` can also be an `AGENTS.md` file instead; Claude reads a repository's `AGENTS.md` in place of `CLAUDE.md`. A `CLAUDE.local.md` holds personal project preferences and should be added to `.gitignore` so it is not committed.

Treat `CLAUDE.md` as the place you write down what you would otherwise re-explain. Add to it when Claude makes the same mistake a second time, when a code review catches something Claude should have known, or when you type the same correction into chat that you typed last session. Keep it to facts Claude should hold in every session: build commands, conventions, project layout, "always do X" rules.

Three limits matter:

- **Keep it short.** Target under 200 lines per file. Longer files consume more context and reduce adherence. Move instructions that matter for only part of the codebase into path-scoped rules, or into a skill.
- **Write instructions that are concrete enough to verify.** "Use 2-space indentation" instead of "Format code properly". "Run `npm test` before committing" instead of "Test your changes".
- **It is context, not enforced configuration.** Claude treats `CLAUDE.md` as guidance. To block an action regardless of what Claude decides, use a hook instead.

To confirm the file loaded, run `/context all` in a session and check the list under **Memory files**. To generate a starting file, run `/init`; Claude analyzes your codebase and creates one with build commands, test instructions, and project conventions. To check your instruction files for outdated or conflicting content, run `/doctor prompt-audit`.

## What a shared memory is

OwlMem is a shared knowledge base and memory that your AIs reach over MCP. It holds two kinds of things:

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

- **Documents.** Pages in the knowledge base, written in Markdown, for how-tos, decisions, and project notes. Every change is a commit, so it can be reverted. Claude reads them with `kb_read` and writes them with `kb_write`.
- **Memories.** Individual facts Claude can recall by meaning: a decision, a fix, a preference, a version number. Claude stores them with `kb_retain` and searches them with `kb_recall` or `kb_find`.

Four properties make it different from `CLAUDE.md`:

- **It is shared.** Every AI you connect — Claude Code, Claude on the web, [Grok Build](https://cursor.com) (formerly Cursor), Codex, [Antigravity (formerly Gemini CLI)](https://antigravity.google) — reads and writes the same place, each under its own name. A fact saved in one project is visible in another.
- **It is searchable by meaning.** Claude does not have to read all of it. It searches with `kb_find` and gets the relevant pages and facts.
- **Facts can expire.** Give a fact an end date, or store a changing value with a key so only the latest value is kept. A price or a version retires on its own instead of misleading an AI months later.
- **It is not instructions.** Memory holds what is true; `CLAUDE.md` holds what Claude should do. Claude searches memory when it needs a fact. It follows `CLAUDE.md` in every session whether it searches or not.

Searching and reading are unlimited on every plan. The free plan covers two AI agents.

## The split: what goes where

| It is… | Put it in… | Example |
| --- | --- | --- |
| An instruction or rule Claude should follow in every session | `CLAUDE.md` | "Run `npm test` before committing." |
| A build command, a convention, the project layout | `CLAUDE.md` | "API handlers live in `src/api/handlers/`." |
| A personal preference for one project | `CLAUDE.local.md` | Your sandbox URL, your test data. |
| A fact, decision, or fix another session or AI will need | OwlMem memory | "We pinned `libx` at 2.4 because 2.5 breaks auth." |
| A how-to, a decision record, a project note | OwlMem knowledge base | A page explaining the deploy process. |
| A value that changes, like a version or a price | OwlMem memory, with expiry or key | "Current API version is v3." |
| A password or API key | The OwlMem vault, never either | A database password. |

Two rules of thumb. If it starts with a verb — do this, never do that, always run this — it is an instruction, and it goes in `CLAUDE.md`. If it starts with a noun — the reason, the decision, the version, the fix — it is a fact, and it goes in shared memory.

Secrets go in neither. Passwords and API keys go in the OwlMem vault: it is end-to-end encrypted, the items are encrypted on your own device with a key only you hold, and your AI uses a secret only after you approve it.

## Making them work together

The two are not rivals. The best setup uses `CLAUDE.md` to point Claude at the memory. The OwlMem installer already adds this block to `~/.claude/CLAUDE.md`:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Save a handoff with kb_retain under `<your name>-handoff-<project>`, where <project> is the folder name of the git repo you work in (else the working folder).
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

With that block in place, every session starts by searching the memory, and every session saves what it learns. `CLAUDE.md` stays short because the details live in OwlMem, and OwlMem stays useful because Claude actually writes to it.

A practical routine: when you finish a piece of work, ask Claude to save the reusable parts to OwlMem before you close the session. When you start new work, the first thing Claude does is search. After a few sessions the memory holds the decisions and gotchas that would otherwise live only in your head.

## Check that it works

Open your project `CLAUDE.md` and count the lines. If it is over 200, move the parts that are facts, not instructions, into OwlMem: save each one with `kb_retain` or as a page with `kb_write`, then delete it from the file.

Then test the split. In a new session, ask Claude a question that only the memory can answer — a decision from last week, a fix from another project. It should search OwlMem and answer from it. Then ask it to do something the instructions cover — run the tests before committing, follow the naming convention. It should follow `CLAUDE.md` without being asked.

Run `/context all` and check that your `CLAUDE.md` files appear under **Memory files**. If a file is missing, check its location: a project file belongs at `./CLAUDE.md` or `./.claude/CLAUDE.md`, and a personal file at `~/.claude/CLAUDE.md`.

## Troubleshooting

**`CLAUDE.md` is over 200 lines and Claude ignores half of it.** Split it. Move facts into OwlMem, move instructions that only matter for part of the codebase into path-scoped rules under `.claude/rules/`, and move multi-step procedures into a skill. Keep the file to the rules that apply everywhere.

**Two instructions contradict each other.** Claude may pick one arbitrarily. Review your `CLAUDE.md`, `CLAUDE.local.md`, and `AGENTS.md` files, plus the rules under `.claude/`, and remove the outdated one. Run `/doctor prompt-audit` to have Claude find conflicts for you; nothing changes until you ask it to apply the edits.

**Claude follows the memory instead of the instructions, or the reverse.** Check which one is wrong. If the instruction is stale, fix `CLAUDE.md`. If the fact is stale, update it in OwlMem with `kb_retain` or retire it. Memory can be wrong or outdated; it can be retired when it is, and restored from the console if needed.

**Claude does not search OwlMem.** Make sure the working rules block is in `~/.claude/CLAUDE.md` (see above). The installer adds it; if you set up by hand, add it yourself. You can also just ask: "Search OwlMem first, then answer."

**A fact is missing from memory.** It was never saved, or it was saved under a different name. Search with `kb_find` using different words, and with `kb_search` for an exact string. If it is not there, save it now with `kb_retain` so the next session finds it.

## Next steps

- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — connect Claude Code and teach it the working rules.
- [The OwlMem plugin for Claude Code](claude-code-plugin-owlmem.md) — the plugin adds a skill that teaches Claude when to search and when to save.
- [Claude Code subagents that share one memory](claude-code-subagents-shared-memory.md) — subagents and several sessions reading the same memory.
- [OwlMem docs](https://owlmem.com/docs) — the tool list, the vault, skills, and plans.
