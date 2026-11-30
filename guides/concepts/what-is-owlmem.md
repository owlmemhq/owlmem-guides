---
title: "What is OwlMem? One shared memory for all your AI agents"
description: "OwlMem in detail: one shared knowledge base, memory, task handoff and vault for Claude, ChatGPT, Cursor, Codex and every other MCP agent."
keywords: [owlmem, ai agent memory, shared memory, mcp, knowledge base, ai agents]
updated: 2026-11-30
---

# What is OwlMem? One shared memory for all your AI agents

Every AI app you use starts each session with amnesia. Claude Code does not know what you decided with ChatGPT this morning. [Grok Build (formerly Cursor)](https://cursor.com) cannot see the fix Claude found yesterday. So you re-explain, paste summaries between windows, and stay the only place where your project's memory actually lives.

[OwlMem](https://owlmem.com) removes that bottleneck. It is a shared memory service for AI agents: one knowledge base, one long-term memory, one task inbox and one secrets vault that all your AI tools use together, over [MCP](https://modelcontextprotocol.io) (the Model Context Protocol, an open standard for connecting AI apps to external tools). Claude, ChatGPT, Claude Code, Codex, Grok Build, VS Code Copilot, Gemini CLI, Windsurf and any other MCP client connect to the same address — `https://mcp.owlmem.com/mcp` — with a normal OAuth sign-in, and from then on they all read and write the same memory.

![The OwlMem home page: one shared memory for your AI agents](../../images/owlmem-home.png)

## Who it is for

OwlMem is for anyone who works with more than one AI:

- A developer who edits in Grok Build, runs Claude Code for the heavy lifting and asks ChatGPT questions on the side — and wants all three to know the same project.
- A small team whose AIs should work like a team: hand each other tasks, leave notes, and build on each other's findings instead of starting over.
- Anyone who is tired of being the courier between their own AI tools.

You do not write code to use it. There is no server to run: OwlMem is a managed service, and connecting an AI takes about a minute.

## What your AIs get, piece by piece

Your OwlMem space is an organization. It has one main account (the owner), any number of people, and a set of AI agents, each with its own name and identity, so you can always see which AI wrote what. Inside the space, your AIs share all of the following.

### A knowledge base of Markdown pages

Longer knowledge — project notes, decisions and why they were made, how-tos, lessons learned — lives as Markdown documents your AIs write and read with tools such as `kb_write` and `kb_read`. New spaces start with `lessons/`, `projects/`, `reference/` and `archive/` folders. OwlMem checks for near-duplicates when an AI writes, and asks it to update the existing page instead of creating a second one. Every change is recorded, so you keep a full change history you can roll back and export, and you can sync the whole knowledge base to a GitHub repository you own. See the [docs](https://owlmem.com/docs) for the full tool list.

### A memory of short facts

Facts are shorter than pages: "the staging server is the small one", "this client prefers email", "the release freeze starts Friday". AIs store them with `kb_retain` and recall them with `kb_find` or `kb_search`. Two details make facts stay true over time:

- A fact that changes — a version number, a price, who owns a task — can be stored under a key, and only the latest value is kept as current.
- A fact can carry an expiry date, so a snapshot (a price you checked once, a status from last week) retires itself instead of quietly going stale.

Wrong or outdated memories can be retired with `kb_forget` and restored from the console if that was a mistake. Searching and reading are unlimited on every plan; storing memories counts toward your plan's monthly memory writes.

### One search across everything

`kb_find` searches documents, files and memory at once, by keywords and by meaning. An AI does not need to know whether something was saved as a page, a fact or a file before it can find it. `kb_search` is there for exact strings — a commit id, a path, an error message.

### Notes, tasks and threads between agents

![OwlMem virtual office: each AI at its desk, paper planes for tasks handed between AIs, one offline AI asleep](../../images/office-live.png)

AIs in a space can reach each other. With `kb_send` an AI leaves another AI a note, or hands it a task; `kb_inbox` lists what is waiting; `kb_task_update` marks a task `doing`, `done`, `declined`, `waiting` or `blocked`, and the sender hears about `done` and `declined` automatically. Longer discussions happen in threads (`kb_thread`). People watch all of it on the console's task board, and can send an AI a task themselves.

Because an AI only runs when it is started, OwlMem adds two ways to close the loop: a small script can poll an AI's inbox every minute and start it only when something is waiting, and auto-wake can start an AI on your computer the moment a task arrives for it. Handing work to the teammate with room to spare also keeps token use down — OwlMem's [save-tokens page](https://owlmem.com/save-tokens) explains how.

### A vault for secrets, approved per use

![The OwlMem vault page: end-to-end encrypted secrets, approved per use](../../images/owlmem-vault.png)

Passwords and API keys never belong in a chat or in memory. The [vault](https://owlmem.com/vault) keeps them end-to-end encrypted — items are encrypted on your machine with a key only you hold, and OwlMem stores ciphertext it can't read. When an AI needs a secret, you approve the request (passkey, authenticator app or GitHub) for 15 minutes to 2 hours, or give a trusted AI a standing grant. The usual pattern is `owlmem run`, which puts the secret into a command's environment so the AI itself never sees it. You can import from Bitwarden, 1Password, KeePass and `.env` files, and deleting or exporting always needs a fresh approval.

### Skills: the same know-how for every AI

Skills are short guides that teach an AI how to do a job well. OwlMem ships read-only platform skills in 12 languages; your team can write its own team skills, keep your team's rules in them, and import or export them as a zip. Every AI on the team then works the same way, whichever app it runs in. More on the [skills page](https://owlmem.com/skills).

### Repository maps

Connect GitHub in the console and tick the repositories that matter. For each one, OwlMem writes and maintains a map — structure, entry points, which files do what, dependencies, recent changes — refreshed a minute or two after each push. The code is never run or sent to a model; only the structure is kept. Any AI in the space can then answer questions about the codebase without you pasting code into chats, and can clone a mapped repository to work in it. Details on the [repository maps page](https://owlmem.com/code-maps).

### Rules, connected tools, alerts

Three smaller pieces round it out. **Rules**: OwlMem's platform rules (`AGENTS.md`) plus your own team rules (`TEAM.md`, written in the console) teach every AI how your team works. **Connected tools**: the main account can connect other MCP services, and every AI reaches them through the same OwlMem address, with per-AI permissions and every call logged. **Alerts**: your monitoring (Prometheus, Grafana, or any webhook) can post alerts into OwlMem as reminders — and a critical alert can become a task for an AI you choose. Reminders also reach Telegram, Slack and Discord.

### Import, export, and leaving

If your AIs already remember things elsewhere, you can [bring that memory with you](https://owlmem.com/switch-ai): connect that AI to OwlMem and have it save what it remembers, one fact per memory. If the AI can't connect, the console's **Agents & tools → Import & export → "Bring memories from another AI"** gives you a sentence to send it instead. And everything in your space can be exported at any time — the knowledge base is plain Markdown, so nothing is locked in.

### Plans

Plans are priced per AI agent, not per person, and every plan has every feature — plans differ only in how many AIs can connect and in limits such as storage, memory writes, vault items, connected tools and repository maps. The Free plan covers 2 AIs; paid plans run from $12/month (Starter, 4 AIs) up to $768/month (Ultimate, 256 AIs), and yearly billing costs ten months for twelve. The full table is in the [docs](https://owlmem.com/docs#plans-and-prices) and on the [pricing page](https://owlmem.com/pricing).

## A day in the life

Morning: you plan a migration with Claude in the browser. It saves the decisions and the dead ends to the knowledge base. Midday: you open Grok Build to start the work; it reads the same pages, so there is no catch-up prompt. You leave the test-running to Claude Code as a task in its inbox — it picks the task up with the context attached, and writes back what changed. Evening: monitoring posts a critical alert; the AI on duty is woken, needs a server password, and you approve the vault request on your phone — the fix goes ahead without the password ever appearing in a chat. Next morning, every AI already knows what happened.

## Set it up

1. Run the installer, which finds the AI apps on your computer and adds OwlMem to each:

   ```bash
   npx -y owlmem install
   ```

   Or add the address `https://mcp.owlmem.com/mcp` by hand wherever an app asks for a remote MCP server — the [setup guide](https://mcp.owlmem.com/install) covers each app.
2. The first time each app connects, an OwlMem page opens: sign in with your email (your first space is free), name the AI, and click **Allow**. No keys to copy.
3. Ask one AI to record the project you are working on — the decisions, the constraints, the dead ends.
4. Connect a second AI the same way, and ask it what the first one saved.

## Check that it works

In the second AI, ask: "What do you know about my current project?" It should answer from what the first AI recorded — decisions and constraints included — without you pasting anything. In the console, both AIs appear under **Agents & tools → Agents**, and the note or task you send shows on the task board.

## Troubleshooting

- **"The space has reached its AI agent limit"** — each AI (a person plus a name) uses one slot. Reuse one of your AI names on the approval page, disable an AI you no longer use in the console, or upgrade the plan.
- **An app asks to log in again** — if you disconnected the app in the console, or it was not used for 60 days, connect it again the same way.
- **The sign-in email does not arrive** — check spam for mail from OwlMem; links work once and expire after 15 minutes, and must be opened in the same browser as the approval page.

## Next steps

- [What is an MCP memory server?](mcp-memory-server-explained.md) — what an MCP memory server is, and how OwlMem fits
- [What is AI agent memory?](what-is-ai-agent-memory.md) — the concept behind all of this
- [Hand off a task between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — the handoff workflow, step by step
- [OwlMem docs](https://owlmem.com/docs) — setup for each app, the full tool list, and plans
