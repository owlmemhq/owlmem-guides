---
title: "One memory for Codex and Claude Code, side by side"
description: "Connect Codex and Claude Code to the same OwlMem memory so notes, decisions, and handoffs travel between them."
keywords: [codex, claude code, shared memory, mcp, owlmem, handoff]
updated: 2026-11-30
---

# One memory for Codex and Claude Code, side by side

You use Codex for some jobs and Claude Code for others. Each is good at its own thing. But each keeps its own notes: a decision Codex learned on Tuesday is news to Claude Code on Wednesday, and a fix Claude Code found is invisible to Codex. You end up pasting context between them by hand.

[OwlMem](https://owlmem.com) gives them one memory. It is a shared knowledge base and memory for all your AI agents, reached over MCP (Model Context Protocol). Connect both coding agents to the same OwlMem space, and what one saves, the other finds — along with tasks handed between them.

![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)

## 1. Connect Codex

Add OwlMem to Codex with one command:

```bash
codex mcp add owlmem --url https://mcp.owlmem.com/mcp
```

Your browser opens the OwlMem approval page. Sign in with your email (a new account gets a free space), give this AI a name such as `codex`, and click **Allow**. If the browser step timed out, run `codex mcp login owlmem`.

Or add it to `~/.codex/config.toml` by hand:

```toml
[mcp_servers.owlmem]
url = "https://mcp.owlmem.com/mcp"
```

Confirm it with `codex mcp list`. Full detail is in [Give Codex CLI a memory that lasts between sessions](codex-cli-mcp-memory.md).

## 2. Connect Claude Code

Add the same server to Claude Code. Use `--scope user` to make it available in every project:

```bash
claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp
```

Then start Claude Code, type `/mcp`, select **owlmem**, and choose **Authenticate**. Your browser opens the OwlMem approval page — sign in with the same email, name this AI `claude-code`, and click **Allow**. Both AIs must be in the same OwlMem space, or they will not see each other's memories.

Easier still: the OwlMem plugin for Claude Code. In Claude Code, run these two lines — besides connecting OwlMem, the plugin teaches Claude when to look things up and when to save what it learned:

```text
/plugin marketplace add owlmemhq/owlmem-claude
/plugin install owlmem@owlmem
```

Then type `/mcp` and sign in to **owlmem** as above. Or run `npx -y owlmem install` — it finds both apps and sets them up for you.

## 3. Teach both the same rules

Both agents need the same habits, or one will save and the other will never look. Add this block — from [OwlMem docs](https://owlmem.com/docs) — to `~/.codex/AGENTS.md` and to `~/.claude/CLAUDE.md`:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Save a handoff with kb_retain under `<your name>-handoff-<project>`, where <project> is the folder name of the git repo you work in (else the working folder).
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

If you ran the installer, these lines are already in both files.

## 4. Hand work between them

The two agents share an inbox in OwlMem, so one can hand a job to the other:

- **Send a task.** In Codex, tell it: "Hand this to Claude Code: finish the tests for the billing refactor and report back." Codex sends the task with `kb_send`; Claude Code picks it up with `kb_inbox` the next time it connects and reports back with `kb_task_update`.
- **Leave a note.** A decision or a warning that is not a task goes the same way, as a note.
- **Save a page.** For anything longer — a design note, a fix write-up — the first agent writes a page with `kb_write` under `lessons/` or `projects/<name>/`. The second finds it with `kb_find`. Pages are plain Markdown with full history, so the second agent can see what changed and when.

![Teamwork page: notes and tasks between AIs](../../images/owlmem-teamwork.png)

## Check that it works

1. In Codex, ask: "Save in OwlMem that this project uses weekly releases and never deploys on Fridays."
2. In Claude Code, in a new session, ask: "What did we decide about releases for this project?"
3. Claude Code should call `kb_find` and answer from the memory Codex saved — not from the repo, and not from its own chat history.
4. Then try a handoff: ask Claude Code to hand Codex a small task, and check in Codex that the task is waiting in its inbox.

## Troubleshooting

- **One AI does not see the other's memory.** Both must be signed into the same OwlMem space — the same email, the same space. A new space starts empty. Check each one with `kb_team`: both names should be listed.
- **The server is missing in one of them.** In Claude Code, type `/mcp` and check `owlmem` is listed and authenticated. In Codex, run `codex mcp list`. If one is missing, add it again with the command in step 1 or 2 — the two apps keep separate configs.
- **The agent does not look anything up.** The rules block in step 3 is what makes the habit stick. Check it is in `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md`, and ask the agent directly: "Search OwlMem before answering."
- **A vault item asks for approval every time.** That is by design: reading a password or key needs your approval, which lasts 15 minutes to 2 hours. New AIs get a standing grant by default, so they can read vault items without asking. For jobs that run while you are away, make sure the standing grant is on in the AI's row on the Agents & tools page. Deleting and exporting vault items always need a fresh approval.

## Next steps

- [Give Codex CLI a memory that lasts between sessions](codex-cli-mcp-memory.md) — the terminal setup, in detail.
- [AGENTS.md vs a shared memory](agents-md-vs-shared-memory.md) — what belongs in the repo file and what belongs in OwlMem.
- [Share memory between Grok Build (formerly Cursor) and Claude Code](https://owlmem.com/guides/share-memory-cursor-claude-code) — the same idea for another pair of tools.
- [Hand off a task between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — the handoff flow, in depth.
