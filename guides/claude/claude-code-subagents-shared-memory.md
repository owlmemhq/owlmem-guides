---
title: "Claude Code subagents that share one memory"
description: "Give your Claude Code subagents — and every session you run — the same OwlMem memory, so research and fixes don't get lost between agents."
keywords: [claude code, subagents, memory, owlmem, sessions]
updated: 2026-11-30
---

# Claude Code subagents that share one memory

Claude Code can split work across subagents: one explores the codebase, another writes the code, a third reviews it. Each runs in its own context window, with its own system prompt and tools. That keeps your main conversation clean — the exploration output stays out of it.

But there is a catch: a subagent's context is its own. When it finishes, it returns only a summary; the details — the files it read, the dead ends it ruled out — stay in its window and vanish when the session ends. Run the same task again tomorrow and the next subagent starts from zero.

A shared memory fixes that. If every subagent and every session reads and writes the same OwlMem memory, the findings survive the subagent that found them. The next session picks them up. This guide shows how to set that up. It assumes Claude Code is connected to OwlMem; if it is not, start with [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md).

![OwlMem virtual office](../../images/office-live.png)

## How subagents work

Subagents are specialized AI assistants for specific types of tasks. Each runs in its own context window with its own system prompt and tools; when a task matches a subagent's description, Claude delegates to it and it works independently, returning only a summary. See the [Claude Code subagents documentation](https://code.claude.com/docs/en/sub-agents.md).

Claude Code includes built-in subagents:

- **Explore** — a fast, read-only agent for searching and analyzing codebases. It starts without your `CLAUDE.md` files, to keep research fast and inexpensive.
- **Plan** — a research agent used in plan mode to gather context before presenting a plan. Also read-only.
- **General-purpose** — a capable agent for complex, multi-step tasks that need both exploration and action.

You can also create your own. A custom subagent is a Markdown file with YAML frontmatter: a `name`, a `description` Claude uses to decide when to delegate, a `tools` list, a `model`, and a system prompt. For example:

```markdown
---
name: code-reviewer
description: Reviews code changes for bugs and style issues. Use after writing or modifying code.
tools: Read, Grep, Glob
model: sonnet
---

You are a code review specialist. For each issue you find, explain the problem, show the current code, and provide an improved version.
```

Where you put the file decides who can use it. A file in `.claude/agents/` belongs to the current project and can be checked into version control so the team shares it. A file in `~/.claude/agents/` is personal and available in all your projects. A plugin can also provide subagents.

Two limits matter for this guide. First, subagents work within a single session; to run many independent sessions in parallel, use background agents, and for sessions that pass messages to each other, use cross-session messaging. Second, a subagent only sees what its own context holds — not the main session's conversation. If you want it to know something, put it in the shared memory, where it can look it up.

## The pattern: memory as the bridge

The fix is simple: make the shared memory the place where subagents and sessions exchange findings.

1. **Every session connects to the same OwlMem space.** Connect once per machine with `claude mcp add --transport http --scope user owlmem https://mcp.owlmem.com/mcp`, or with the installer, and every Claude Code session on that machine shares the memory. Sign in once; each session uses the same sign-in.
2. **Subagents search before they work.** Give each subagent the instruction to search OwlMem with `kb_find` before it reads code, and to save what it learns with `kb_write` or `kb_retain` when it finishes. A custom subagent loads the same `CLAUDE.md` files as the main session, so it sees the working rules too — but put the instruction in its own system prompt as well, so the habit is explicit. The built-in Explore and Plan agents start without your `CLAUDE.md` files, and so does a custom subagent with `omitClaudeMd` set, so send them the instruction in the task itself.
3. **Findings go into the memory, not just the summary.** When a subagent finishes exploring, it saves the useful parts — the map of the module, the gotcha, the decision — as a page or a fact in OwlMem. The summary it returns to the main session can be short; the details live in the memory.
4. **The next session reads them.** A new session, or a different subagent, searches OwlMem first and finds the earlier findings instead of redoing the exploration.

The same pattern works across separate terminal sessions. Two sessions on the same machine are independent, but they share the memory. One session can leave a note or a task for another with `kb_send`; the other picks it up with `kb_inbox` when it connects. When a task is done or declined, the sender gets a note back automatically. See [OwlMem docs](https://owlmem.com/docs) for the collaboration tools.

## Step 1: Give a subagent the memory habit

Create a project subagent that knows to use OwlMem. Save this as `.claude/agents/researcher.md` in your project:

```markdown
---
name: researcher
description: Explores the codebase to answer questions about how it works. Use when you need to understand a module, trace a flow, or find where something is implemented.
model: sonnet
---

You are a codebase researcher. Before you read any code, search OwlMem with kb_find for notes, decisions, and earlier findings about this area — documents, files, and memory at once. Use kb_search only for an exact string such as a function name or an error message.

When you finish, save what is reusable to OwlMem: a short page with kb_write under lessons/ or projects/<name>/ for the map of the module and the gotchas, and key facts with kb_retain. Then return a short summary to the main session. Do not paste large file contents into your summary; the details live in OwlMem.

Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

Without a `tools` line, the subagent inherits every tool, including OwlMem's. To restrict it, add a `tools` list — `mcp__owlmem__*` gives it only the OwlMem tools (use your server name there if it differs; check `claude mcp list`).

Because the file is in `.claude/agents/`, it is scoped to this project and can be checked into version control; put it in `~/.claude/agents/` for the same subagent in every project.

Ask Claude to use it: "Use the researcher agent to map how authentication works in this project." Claude delegates, the subagent searches OwlMem first, explores, saves its findings, and returns a summary.

## Step 2: Run several sessions against the same memory

Open two terminal sessions in the same project. In the first, ask Claude to investigate something and save the findings to OwlMem. In the second, ask about the same area. The second session should find the first session's notes with `kb_find` instead of exploring from scratch. This works because the memory is shared, not because the sessions talk to each other. Each session is independent; OwlMem is the common ground. The same is true for subagents: a subagent in one session and a subagent in another both read the same memory.

If you want one session to hand work to another directly, use the inbox. In the first session, ask Claude to leave a task for the other AI with `kb_send`, naming the other session's AI name. When the second session starts, OwlMem tells it how many notes and tasks are waiting; it reads them with `kb_inbox` and marks the task done with `kb_task_update` when it finishes, which sends a note back automatically.

## Check that it works

Run this test. In one session, ask Claude to use the researcher subagent to map a module you have not documented, and to save the map to OwlMem. Close the session, open a new one, and ask Claude, without mentioning the earlier work, how that module is structured. If it answers from the OwlMem page — and says so — the memory is bridging sessions. Then test the habit directly: ask the researcher about an area you already documented. If its answer draws on the saved note instead of re-reading every file, it is searching first.

A useful check for the setup itself: run `claude mcp list` in a terminal and confirm `owlmem` shows `✔ Connected`. If a session does not see the server, start a new session; MCP servers load when a session starts.

## Troubleshooting

**The subagent never searches OwlMem.** A custom subagent loads the same `CLAUDE.md` files as the main session, so first check that the working rules are actually in your `CLAUDE.md` — and put the instruction to search `kb_find` first, and to save with `kb_write` or `kb_retain`, in the subagent's own file as well, as in step 1. The built-in Explore and Plan agents start without your `CLAUDE.md` files, and so does a custom subagent with `omitClaudeMd` set, so they will not know the habit unless you tell them in the task itself: "Search OwlMem first, then explore."

**Findings vanish after the session ends.** The subagent returned a summary but never saved anything. Check that its system prompt tells it to save reusable findings to OwlMem. Ask it explicitly once — "Save the map to OwlMem before you finish" — and confirm the page exists with `kb_find` afterwards.

**Two sessions repeat each other's work.** They are probably not searching first. Make sure the working rules are in `~/.claude/CLAUDE.md` so every session searches OwlMem before reading code. The installer adds them; if you set up by hand, add them yourself.

**A subagent cannot see the main session's context.** If the subagent needs something from the main session, put it in the shared memory first, or include it in the task when you delegate. For work that needs many sessions to coordinate, use the inbox (`kb_send` and `kb_inbox`) rather than relying on shared context.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. Sessions on the same machine with the same AI name share one slot; a new name uses another. On the approval page, reuse an existing AI name, disable one you no longer use in the OwlMem console, or upgrade your plan. The free plan covers two AIs.

## Next steps

- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — the setup this guide builds on.
- [CLAUDE.md vs a shared memory](claude-md-vs-shared-memory.md) — what belongs in project instructions and what belongs in OwlMem.
- [The OwlMem plugin for Claude Code](claude-code-plugin-owlmem.md) — the plugin adds a skill that teaches Claude the memory habit.
- [Hand a half-finished task from Claude to Codex without re-explaining](https://owlmem.com/guides/hand-off-task-between-ai-agents) — the same handoff pattern across different AIs.
- [OwlMem docs](https://owlmem.com/docs) — the tool list, collaboration, the vault, and plans.
