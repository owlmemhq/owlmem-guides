---
title: "Keep facts across Claude Projects and chats"
description: "Claude Projects keep knowledge inside one project. OwlMem keeps it across all of them — here's how to stop re-explaining yourself in every chat."
keywords: [claude projects, memory, claude.ai, owlmem, chats]
updated: 2026-11-30
---

# Keep facts across Claude Projects and chats

Claude Projects are a good idea. You create a project for one area of work, upload its files as project knowledge, write custom instructions once, and every chat inside that project follows them. No more pasting the same brief into every conversation.

But a project is a container, and containers have walls. The knowledge and instructions in one project stay in that project. Start a chat outside it, or create a second project, and Claude knows nothing about the first. A fact you established in one project — a decision, a price, a preference — does not travel. Claude does remember things on its own — it can search your past chats and build memory from them — but each project keeps its own memory, and that memory never leaves claude.ai. You end up re-explaining yourself in every new project, just in a tidier box.

This guide keeps facts across your projects and chats with OwlMem, a shared memory that Claude reaches through a custom connector. The project keeps its own files and instructions; OwlMem holds the facts that span projects. It assumes you have a Claude account; if you have not connected OwlMem yet, start with [Add OwlMem to claude.ai as a custom connector](claude-ai-custom-connector.md).

![OwlMem home page](../../images/owlmem-home.png)

## How Projects remember — and where they stop

A Project on claude.ai is a self-contained workspace. It bundles three things: a set of chats, a set of uploaded files called project knowledge, and a set of written rules called project instructions. You create one at [claude.ai/projects](https://claude.ai/projects) with **New project**, give it a name and a description, upload reference documents to its knowledge, and click **Set project instructions** to tell Claude how to work. See [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) in Anthropic's help center. For the full reference, see the help center article on [Projects](https://support.claude.com/en/articles/9519177).

Two things make Projects useful:

- **Instructions apply to every chat in the project.** Write once that Claude should answer in a certain tone, use only the files in the project, or say when it cannot find something, and every new chat inside the project follows them.
- **Knowledge is available in every chat in the project.** Upload a style guide, a price list, or a codebase note, and Claude can reference it in any conversation there.

And one limit matters for this guide: **chats in the same project do not share context with each other.** If you want Claude to know something in every future chat, add it to the project knowledge or the instructions instead of only mentioning it in one conversation. The same wall stands between projects: what you put in one project is not in another. A new project starts with its own empty memory, and a chat outside any project cannot see a project's memory — even though Claude's own account memory may carry a fact across.

That is the gap OwlMem fills. It is not another project. It is one shared memory that sits beside your projects, and Claude can reach it from any chat in any project — as long as the connector is turned on.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Step 1: Connect OwlMem once

Add OwlMem as a custom connector, if you have not already. In the [Connectors directory](https://claude.ai/customize/connectors), click **Add**, then **Add custom connector**, name it `OwlMem`, and paste the URL:

```text
https://mcp.owlmem.com/mcp
```

Choose **Sign in now**, click **Connect**, sign in to OwlMem, and click **Allow**. Connectors you add on the web also work in Claude Desktop and the mobile apps. On the Free plan you can add one custom connector; on Team and Enterprise plans, an Owner adds it for the organization. See [Add OwlMem to claude.ai as a custom connector](claude-ai-custom-connector.md) for the full steps.

Through the connector, Claude gets the OwlMem tools: `kb_find` to search documents, files, and memory at once; `kb_retain` to store a fact; `kb_write` to save a page in the knowledge base; and the rest of the tool list at [owlmem.com/docs](https://owlmem.com/docs). Searching and reading are unlimited on every plan. The free plan covers two AI agents.

## Step 2: Save the facts that span projects

Decide what belongs in OwlMem and what belongs in the project. A good split:

- **In the project:** the files for that project, and the instructions for how Claude should work in it. These are specific to one area of work.
- **In OwlMem:** the facts that more than one project needs. A decision that affects several projects. A price or a version that changes. A preference — tone, format, language — that you want everywhere. A fix or a gotcha that another project will hit too.

Save a fact from any chat. With the connector turned on, tell Claude:

```text
Remember this in OwlMem: our support email is support@example.com, and replies should promise an answer within one business day.
```

Claude stores it with `kb_retain`. Give facts that change an end date, or store a changing value with a key so only the latest value is kept; a price or a version then retires on its own instead of misleading Claude months later. Longer notes — how something works, or a fix that took a while — go in as a page with `kb_write` under `lessons/` or `projects/<name>/`.

Never put passwords or API keys in a chat, in a project, or in memory. Put them in the OwlMem vault instead: it is end-to-end encrypted, and your AI uses a secret only after you approve it.

## Step 3: Make every project chat search first

A fact in OwlMem only helps if Claude looks for it. Add one line to each project's instructions so every chat in that project searches before it answers. Open the project, click **Set project instructions**, and add:

```text
Before answering, search OwlMem with kb_find for relevant facts, decisions, and notes. If a fact is not in OwlMem or in this project's knowledge, say so instead of guessing.
```

Now every new chat in the project starts by checking the shared memory. The project's own files still apply — Claude uses them for that project's work — but the facts that span projects come from OwlMem.

Do the same in a chat outside any project: turn the connector on with the **+** button → **Connectors**, and say "Search OwlMem first, then answer." Connectors are per-conversation, so turn it on in each new chat where you need it.

## Check that it works

Save a fact in one project's chat, with the connector on — a decision, a preference, a small fact only you know. Then open a different project, start a new chat, turn the connector on, and ask about it. If Claude answers from OwlMem, the fact crossed the wall between projects.

Then test the other direction. Ask Claude in the second project to save a new fact to OwlMem. Go back to the first project and ask about it there. If it finds it, the memory flows both ways.

A final check: open a chat outside any project, turn the connector on, and ask the same question. If Claude finds the fact there too, your memory is no longer tied to any single project or chat.

## Troubleshooting

**Claude does not find the fact.** Check that the connector is turned on in this chat — connectors are per-conversation, and a new chat starts with them off. Then check that the fact was actually saved: search OwlMem with `kb_find` using different words, and with `kb_search` for an exact string. If it is not there, save it now with `kb_retain`.

**Claude answers from the project files instead of OwlMem.** That is fine when the project files have the answer. If the fact lives only in OwlMem, make sure the project's instructions include the "search OwlMem first" line from step 3. Instructions apply to every chat in the project, so one edit fixes all of them.

**A fact is out of date.** Memory can go stale. Update it with `kb_retain` — for a changing value, store it with a key so only the latest value is kept — or retire it when it is wrong. Do not leave a stale fact in place; it will mislead the next chat that finds it.

**The connector is missing on a Team or Enterprise plan.** Members cannot add custom connectors themselves; an Owner adds it for the organization. Ask an Owner to add OwlMem in **Organization settings → Connectors**, then connect with your own account.

**You already used your one custom connector on the Free plan.** The Free plan allows one custom connector. Remove one you no longer use, or upgrade, to add OwlMem.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. On the approval page, reuse an existing AI name, disable an AI you no longer use in the OwlMem console, or upgrade your plan.

## Next steps

- [Add OwlMem to claude.ai as a custom connector](claude-ai-custom-connector.md) — the setup this guide builds on, with per-tool approvals.
- [Claude Desktop with OwlMem](claude-desktop-mcp-memory.md) — the same connector on the desktop.
- [CLAUDE.md vs a shared memory](claude-md-vs-shared-memory.md) — what belongs in instructions and what belongs in memory, for Claude Code.
- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — the same shared memory in the terminal.
- [OwlMem docs](https://owlmem.com/docs) — the tool list, the vault, skills, and plans.
