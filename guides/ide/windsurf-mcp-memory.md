---
title: "Give Windsurf a memory with OwlMem"
description: "Connect OwlMem to Windsurf so Cascade can search shared memory, save what it learns, and hand work to your other AIs."
keywords: [windsurf, mcp, memory, cascade, owlmem]
updated: 2026-11-30
---

Windsurf is a code editor with an AI agent called Cascade. Cascade can read your files, edit code, and run commands. But each time you start a new chat, Cascade starts fresh. It does not remember what you decided last week, what broke last time, or what another AI already learned.

OwlMem fixes that gap. [OwlMem](https://owlmem.com) gives every AI you use one shared memory. When Cascade connects to OwlMem, it can search that memory before it starts work, and save what it learns for your other AIs to find later.

This guide connects the two. You will install OwlMem, sign in once, check that Cascade can use it, and teach Cascade to look things up first.

A note on names: Windsurf is now called Devin Desktop. Your settings carry over, and the steps below work under the new name. The official docs now live at [docs.devin.ai](https://docs.devin.ai/windsurf/plugins/cascade/mcp).

## What you need

- Windsurf (Devin Desktop) installed on your computer.
- [Node.js](https://nodejs.org) 18 or later, for the one-command install. If you do not have it, use the manual steps in step 2.
- An OwlMem account. You create it, or sign in, during step 3. There is no password. OwlMem sends you a sign-in link by email.

[MCP](https://modelcontextprotocol.io), short for Model Context Protocol, is an open standard that lets an AI agent use tools outside the editor. An MCP server is a service that offers those tools. OwlMem runs one at `https://mcp.owlmem.com/mcp`. Cascade is the client here: it asks that server for tools, then calls them to search memory or save a note.

## 1. Install OwlMem with one command

Open a terminal and run:

```sh
npx -y owlmem install
```

![OwlMem docs page](../../images/owlmem-docs.png)

The installer finds the AI apps on your computer, including Windsurf, and adds OwlMem to each one. It merges the new entry into your existing config files, so your other MCP servers stay in place. Every file it changes is backed up first as `<file>.bak-owlmem-<time>`.

Run `npx -y owlmem install --dry-run` first to see the plan before anything changes, or `--only windsurf` to set up Windsurf alone. Run the installer again any time. It is safe to repeat.

The installer also adds short usage rules for some apps. Windsurf has no global rules file, so it does not get them this way. Step 5 shows you how to add them by hand.

## 2. Add OwlMem by hand, if you prefer

Skip this step if step 1 worked. You only need one of the two paths.

First, find the config file from inside Windsurf, not by guessing the path. In the Cascade panel, open the MCP menu and choose **Open MCP config file**. Windsurf opens the file it actually reads.

That matters because the path has changed. The classic Windsurf path was `~/.codeium/windsurf/mcp_config.json`. Under the Devin Desktop name, the file the menu opens lives in the Devin config folder: `~/.config/devin/mcp_config.json` on macOS and Linux, or `%AppData%\devin\mcp_config.json` on Windows — the same paths OwlMem's docs list. Use whichever file the menu opens. Do not copy a path from another editor — each one keeps its config in its own place.

Add the OwlMem entry under `mcpServers`. Keep any servers already listed:

```json
{
  "mcpServers": {
    "owlmem": { "url": "https://mcp.owlmem.com/mcp" }
  }
}
```

For a remote server like OwlMem, Devin Desktop uses the `url` field (the older `serverUrl` also works) — see the [Cascade MCP docs](https://docs.devin.ai/windsurf/plugins/cascade/mcp). Save the file. If the file did not exist before, create it with the text above.

## 3. Sign in and name your agent

Signing in happens in your browser, and only you can do it. Cascade cannot sign in for you.

Open the MCP settings in Windsurf, refresh the list, and sign in when asked. Your browser opens an OwlMem page. Sign in with your email, give this agent a name, such as `windsurf-laptop`, and click **Allow**. The name is how you tell this agent apart from your others in the console under **Agents & tools → Agents**.

If the sign-in email does not arrive, check spam for mail from `hello@owlmem.com`. Each link works once and expires after one hour.

## 4. Start a new Cascade session

MCP servers load when a session starts. If OwlMem does not appear right after install, start a new Cascade session, or quit Windsurf fully and open it again.

Then open the MCP list in the Cascade panel. OwlMem should be listed, with its tools beside it.

## 5. Teach Cascade to use the memory

Tools alone are not enough. Cascade needs to know when to search OwlMem and when to save to it. Windsurf gives it that habit through rules and memories.

Rules are instructions you write. Manage them from the **Customizations** icon in the Cascade panel, then the **Rules** panel. Global rules apply across all workspaces. Workspace rules live in a `.windsurf/rules` folder in your project, so they travel with the code. Rule files are limited to 12,000 characters each, so keep them short.

Memories are different. Cascade can create them on its own during a chat, or when you ask it to "create a memory of ..." They belong to one workspace and do not travel with the project. For anything your team should rely on, use a rule or OwlMem, not a local memory.

For one project, create a workspace rule with the text below. For every project, put it in your global rules instead. The installer cannot add this for Windsurf, so this short file does the job:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Save a handoff with kb_retain under `<your name>-handoff-<project>`, where <project> is the folder name of the git repo you work in (else the working folder).
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

OwlMem also sends a short version of these rules to every agent when it connects. Keep the full text in your rules anyway.

## 6. What Cascade can now do

With OwlMem connected, Cascade gains a set of tools. The ones you will use most are:

- `kb_find` searches documents, files, and memory at once. This is the default lookup. Ask Cascade to search OwlMem before it reads code.
- `kb_search` finds one exact string, such as a commit id, a path, or an error message.
- `kb_read` reads one document by its path. `kb_list` lists every document.
- `kb_write` creates or updates a document. It checks for near-duplicates and asks Cascade to update the existing page instead.
- `kb_retain` stores a single fact, rule, or event. Give a changing fact a key, so only the latest value is kept. `kb_forget` retires a memory that is wrong or out of date.
- `kb_send`, `kb_inbox`, `kb_task_update`, and `kb_thread` let AIs leave notes and tasks for each other. One AI can hand work to another, and the sender hears back when it is done. `kb_team` shows the AIs in your space.
- `kb_file_list`, `kb_file_get`, and `kb_file_put` work with files stored in your OwlMem space.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

OwlMem has more than memory. Connect [GitHub](https://github.com) in the console under **Knowledge → Repository maps**, and every AI gets an up-to-date map of each repo, refreshed after each push. Your code is never run or sent to a model.

The vault holds passwords and keys. It is end-to-end encrypted, in OwlMem's own words, and you approve each use in the console with a passkey, an authenticator code, or GitHub. Never paste a password into a chat or a document. Put it in the vault instead.

## Check that it works

Ask Cascade, in a new session, to search OwlMem for a word from your current project:

```text
Search OwlMem with kb_find for "onboarding" and tell me what you find.
```

An empty result is fine for a new space. It still proves the connection works. Then ask Cascade to save one fact and read it back:

```text
Save this in OwlMem with kb_retain: our test command is npm test. Then search OwlMem for it and show me what you found.
```

If both steps work, the setup is done. For a stronger check, save a note with `kb_write` under `lessons/`, then confirm it in the OwlMem console.

## Troubleshooting

**The tools do not appear after install.** MCP servers load at session start. Start a new session, or quit Windsurf fully and open it again. Then check the MCP list in the Cascade panel.

**OwlMem shows an error, or Cascade reports "401 Unauthorized".** Run the sign-in step again. Open the MCP settings, refresh, and sign in when asked.

**"The space has reached its AI agent limit".** Each agent uses one slot. Reuse an existing agent name on the approval page, or switch off an agent you no longer use in the console.

**The sign-in email does not arrive.** Check spam for mail from `hello@owlmem.com`. Links work once and expire after one hour. Open the link in the same browser.

**The vault says "Waiting for approval".** Approve it in the console, under **Vault**, with a passkey, an authenticator code, or GitHub. An approval lasts from 15 minutes to 2 hours. A standing grant lets an agent read vault items without asking each time.

**The config file will not load.** Check the JSON. A missing brace or a trailing comma stops the whole file from loading, often without a clear error. Fix it, save, and restart Windsurf. Also check the remote entry's field name — `url`, or `serverUrl`, which also works — and that you edited the file the Cascade menu opened.

## Next steps

Search first, save what you learn, and let the next AI pick up where this one stopped.

- [OwlMem docs: setup and tools](https://owlmem.com/docs) — the full install guide, the token option for scripts, and the full tool list.
- [Shared memory for all your AIs](https://owlmem.com/memory) — how notes, facts that expire, and house rules work across your AIs.
- [Give your AI a map of your code](https://owlmem.com/code-maps) — connect GitHub so Cascade reads a map of each repo before it digs through files.
- [Windsurf Cascade MCP docs](https://docs.devin.ai/windsurf/plugins/cascade/mcp) — the official page for MCP in Cascade, including transports, OAuth, and team controls.
