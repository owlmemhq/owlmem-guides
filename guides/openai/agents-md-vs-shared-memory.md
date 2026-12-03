---
title: "AGENTS.md vs a shared memory: what goes where"
description: "AGENTS.md holds how to work in one repo. A shared memory holds what was decided everywhere. Keep the split clean."
keywords: [agents.md, shared memory, owlmem, codex, claude code, memory]
updated: 2026-12-03
---

# AGENTS.md vs a shared memory: what goes where

Every coding agent needs two kinds of knowledge. It needs to know how to work in this repository: the build command, the test command, the rules that keep it from breaking things. And it needs to know what was decided: why this design, what the customer asked for, what last week's fix taught you.

The mistake is putting both in the same place. An `AGENTS.md` that holds every decision grows into a wall of text no one updates. A shared memory that holds build commands makes the agent search for something that should be one line in the repo. Keep the split clean, and each does its job.

## What AGENTS.md is

`AGENTS.md` is an open format for the instructions an AI coding agent needs to work in a repository. Think of it as a README for agents: a plain Markdown file at the root of your project. There is no schema and no required section list — the format's only real convention is the filename and the location. Large repositories can add more `AGENTS.md` files in subfolders, and the file nearest to the code being edited takes precedence.

The format emerged from collaborative efforts across the industry, including OpenAI Codex, Amp, Jules from Google, Cursor, and Factory, and it is now stewarded by the Agentic AI Foundation under the Linux Foundation. Its home is [agents.md](https://agents.md/). The tools that read it include Codex, [Grok Build (formerly Cursor)](https://cursor.com), [Antigravity (formerly Gemini CLI)](https://antigravity.google), GitHub Copilot's coding agent, Zed, Aider, Devin, Windsurf, and JetBrains Junie. Claude Code reads `AGENTS.md` when a repository has no `CLAUDE.md`, and you can import it into `CLAUDE.md` with `@AGENTS.md`.

## What a shared memory is

A shared memory is where facts live outside any one repository. [OwlMem](https://owlmem.com) is one: a shared knowledge base and memory for all your AI agents, reached over MCP (Model Context Protocol). Your AIs save what they learn with `kb_retain` (one fact at a time) or `kb_write` (a page in the knowledge base), and find it again with `kb_find` — one search across documents, files, and memories. What one AI saves, every other AI you connect can find, in any project.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## The split

| Belongs in `AGENTS.md` | Belongs in shared memory |
|---|---|
| The exact build, test, and lint commands for this repo | Decisions: why this design, what was rejected and why |
| Code style the linter does not enforce | Preferences and house rules that span projects |
| Project layout: where things live, what is generated | Things learned: a fix, a gotcha, a lesson from last week |
| What never to do in this repo | Handoffs: what the next AI should pick up, and where it stands |
| Commit and pull request conventions | Context about the customer, the deadline, the plan |

Three rules keep the split clean:

1. **AGENTS.md is for this repo only.** If a rule applies everywhere, it does not belong in one repo's file — put it in the shared memory, or in your team's shared rules.
2. **Memory is for facts, not procedures.** A decision ("we use weekly releases") is a memory. The command that performs a release belongs in `AGENTS.md`.
3. **Link, do not copy.** If a decision is recorded in OwlMem, link to it from `AGENTS.md` rather than pasting it in. Copies drift apart; links do not.

## 1. Write a short AGENTS.md

Keep it short. A minimal one looks like this:

```markdown
# Atlas

A billing service in Go. Humans should start with README.md.

## Setup commands

- Install deps: `go mod download`
- Run the server: `go run ./cmd/atlas`
- Run tests: `go test ./...`

## Code style

- Run `gofmt` before committing.
- Never edit files under `gen/` — they are generated.

## Testing

- Every fix ships with a test that fails without it.

## Boundaries

- Never commit a secret. Use the OwlMem vault.
- Never deploy on Fridays.
```

## 2. Add the OwlMem rules block

Tell every agent how to use the shared memory. Add this block to your `AGENTS.md` — it is the block from [OwlMem docs](https://owlmem.com/docs):

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Save a handoff with kb_retain under `<your name>-handoff-<project>`, where <project> is the folder name of the git repo you work in (else the working folder).
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

If you use the installer (`npx -y owlmem install`), it adds these lines for you to `~/.codex/AGENTS.md` and your other agents' rules files.

## 3. Teach the agent to save what it learns

The block above is the habit. When an agent fixes something worth remembering, it writes a short page under `lessons/` or `projects/<name>/` in OwlMem — searched first, so it updates the existing page instead of creating a duplicate. When it learns a fact — a version, a decision, a name — it stores it with `kb_retain`. Facts that change get a snapshot or an expiry, so they retire on their own instead of going stale.

## Check that it works

1. Open a fresh agent session in the repo and ask: "What is the command to run the tests?" The answer should come from `AGENTS.md`, word for word.
2. Then ask: "What did we decide about releases last week?" The answer should come from OwlMem — a memory or a page, not from the repo.
3. If the agent answers both without being told where to look, the split is working.

![OwlMem compared with other memory tools](../../images/owlmem-compare.png)

## Troubleshooting

- **The agent ignores AGENTS.md.** Check that the tool reads it. Codex, Grok Build, and the other tools on the list at [agents.md](https://agents.md/) read it natively. Claude Code reads it when the repo has no `CLAUDE.md`; otherwise import it with `@AGENTS.md` at the top of `CLAUDE.md`.
- **The file keeps growing.** Move detail out. Keep commands and rules in `AGENTS.md`; move explanations and decisions to OwlMem and link them. If the file keeps growing, split it — nested `AGENTS.md` files in subfolders work too.
- **The agent cannot find a memory.** Search with `kb_find` and check the fact was saved: ask the agent that learned it what it stored. Memories are saved in the AI's own words, so search by meaning, not by an exact phrase.
- **Secrets in the file.** Never put passwords or API keys in `AGENTS.md` or in memory. Put them in the OwlMem vault, which is end-to-end encrypted and approved per use. See [OwlMem docs](https://owlmem.com/docs).

## Next steps

- [Give Codex CLI a memory that lasts between sessions](codex-cli-mcp-memory.md) — connect Codex to OwlMem so the rules block has something to work with.
- [Move your ChatGPT memory to OwlMem](move-chatgpt-memory-to-owlmem.md) — carry what ChatGPT already remembers into the shared memory.
- [Hand off a task between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — leave work for another AI to pick up.
- [agents.md](https://agents.md/) — the format's home page, with the list of tools that read it.
