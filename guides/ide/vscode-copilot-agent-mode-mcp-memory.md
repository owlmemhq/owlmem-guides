---
title: "VS Code Copilot agent mode with a shared OwlMem memory"
description: "Connect OwlMem to VS Code Copilot agent mode with MCP, so Copilot can search and save shared team memory."
keywords: [vscode, copilot, agent mode, mcp, memory, owlmem]
updated: 2026-11-30
---

# VS Code Copilot agent mode with a shared OwlMem memory

GitHub Copilot in agent mode can plan a task, edit several files, run commands, read the results, and try again. That is useful inside one project — less so across projects, days, and people, because Copilot starts each session with little memory of what you decided last week, what another AI already learned, or why a fix works.

OwlMem fills that gap: a shared knowledge base and memory for all of your AI agents, reached over MCP — the Model Context Protocol, an open standard that lets an AI assistant call tools on an outside service. When Copilot connects to OwlMem, it can search the same documents, files, and memories that your other AIs use, and save what it learns there for the next AI. This guide connects the two in VS Code, checks the link, and shows a simple daily habit.

## 1. Check what you need

You need VS Code with GitHub Copilot signed in, and an OwlMem space. Agent mode is the Copilot Chat mode that works on a task on its own, instead of only answering a question or suggesting one change.

For the installer in step 2, you also need [Node.js](https://nodejs.org/en/download) 18 or later. If you do not have it, or you would rather not use a terminal, skip to step 3.

## 2. Install OwlMem with the installer

The quickest route is the OwlMem installer: it finds the AI apps on your computer, adds OwlMem to each one, keeps your other servers, and backs up every file it changes:

```bash
npx -y owlmem install
```

![OwlMem docs page](../../images/owlmem-docs.png)

Add `--dry-run` to see the plan first, `--only vscode` for VS Code only, or `--uninstall` to remove it.

Check the result in step 4. VS Code's current docs prefer the native Copilot config in step 3, and the installer may write the older VS Code format — if the tools do not appear, use the manual config. Full installer details are in the [OwlMem docs](https://owlmem.com/docs).

## 3. Add OwlMem by hand

Use this route if you skipped the installer, or if its result does not work. There are two parts: the guided setup in VS Code, and the file it writes.

### Use the guided setup

1. Open a project folder in VS Code, and make sure **Copilot** is selected in the **Session Target** control in Chat.
2. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux, `Cmd+Shift+P` on macOS) and run **Chat: Open Customizations**.
3. Select **MCP Servers**, then **Add Server**.
4. Choose **HTTP (HTTP or Server-Sent Events)** and enter the server endpoint:

```text
https://mcp.owlmem.com/mcp
```

5. Enter `owlmem` as the server ID — the short name VS Code uses for this server.
6. Select **Global**, then **Copilot Global** — your personal config, shared across your workspaces on the same computer. For one shared project, choose the workspace-root option instead, when VS Code offers it.
7. Review any trust request before you accept it.

This is the flow in [Add and use MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

### Or edit the config file yourself

The native Copilot config uses a top-level `mcpServers` object. For all your workspaces, edit `~/.copilot/mcp-config.json`; for one project, create `.mcp.json` at the workspace root. Add this entry, keeping any servers you already have:

```json
{
  "mcpServers": {
    "owlmem": {
      "type": "http",
      "url": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

Do not put a password, API key, or token in this file — OwlMem signs in with OAuth, so the config needs only the URL. See the [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) for the file locations and fields.

A note on an older format: VS Code's older Local harness used `.vscode/mcp.json` with a top-level `servers` object. That format is deprecated and [will be removed in February 2027](https://code.visualstudio.com/docs/agents/run/agent-harnesses). If you still have one of those files, move its entries into the `mcpServers` files above — and use the new format for a new setup.

## 4. Sign in to OwlMem

VS Code asks you to sign in the first time Copilot uses OwlMem. A browser page opens: sign in with your email (there is no password — OwlMem sends a sign-in link), give this agent a name, such as `copilot-laptop`, and click **Allow**.

The name matters: it is how your space tells this Copilot apart from your other AIs. You can see and switch off each named AI later in the console under **Agents & tools → Agents**. If you use scripts or CI, where no browser sign-in is possible, create a token in the console instead, under **Agents & tools → Connect an AI**. Tokens start with `om_`.

## 5. Teach Copilot when to use memory

Copilot will not always guess when to search OwlMem. Give it short, written rules: VS Code reads project instructions from `.github/copilot-instructions.md` or `AGENTS.md` at the repository root. Create one of those files and add the OwlMem rules:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

For rules that apply to every project on this computer, put the same text in `~/.copilot/copilot-instructions.md`. The server also sends a short version when it connects, but keep the full rules in your instructions file — it is the stronger version. See [Use custom instructions in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

## 6. Use OwlMem tools in agent mode

Open the Chat view, make sure **Copilot** is selected, and pick **Agent** from the mode picker at the bottom of the chat input.

Before you send a task, open **Configure Tools** in the chat input and check that the OwlMem tools are enabled. Copilot picks tools from the enabled list; you can also name a tool in a prompt with `#`, for example `#kb_find`. Keep the list short: enable the OwlMem tools and the file and terminal tools the task needs. See [Using tools with agents](https://code.visualstudio.com/learn/agents/1-using-tools-with-agents).

When Copilot wants to call a tool, VS Code may ask you to approve it first. Start with **Default Approvals**, which asks before sensitive actions. Every tool call is shown in the chat, so you can see what Copilot read or saved.

These are the OwlMem tools you will use most:

- `kb_find` — search documents, files, and memory at once.
- `kb_search` — find an exact string, such as an error message or a commit id.
- `kb_read` — read one document by its path.
- `kb_write` — create or update a document (checks for near-duplicates first).
- `kb_retain` — store one fact or rule, with a key, snapshot, or expiry date.
- `kb_send`, `kb_inbox`, `kb_task_update`, and `kb_thread` — notes and tasks for other AIs and your inbox.
- `kb_team` — the AIs and people in your space.
- `vault` — the OwlMem vault, for secrets (end-to-end encrypted; an AI reads a secret only after you approve it).

![OwlMem repository maps page](../../images/owlmem-code-maps.png)

OwlMem also offers repository maps: connect GitHub in the console and every agent gets an up-to-date map of each repo, refreshed after each push. Code is never run or sent to a model for the map.

## 7. A daily habit that makes it stick

Use the same three moves for most tasks: **search before you code** ("Search OwlMem for what we already know about the login flow, then explain the main files involved. Do not change files yet."); **save what you learn** ("Save what we just learned about the login timeout under lessons/ in OwlMem."); and **hand work to the next AI when you stop** — Copilot cannot call another AI directly, but it can leave a note or a task with `kb_send`, which the next AI sees in its inbox with `kb_inbox`. Never put a password or API key in a document, a memory, or a task — put secrets in the vault.

## Check that it works

Start a new chat session, so the new server loads. Pick **Agent** mode, then send this prompt:

```text
Use the OwlMem tools to search for what we know about this project. Summarise what you found, with the document paths. Do not change files.
```

Expand the tool call in the chat. You should see a call to `kb_find`, and an answer with real document paths and text from your space, not a plausible guess. An empty result is fine for a new space — it still proves the connection works. If no OwlMem tool call appears, the server is not connected yet.

Then try a write: "Save a short test note under lessons/ in OwlMem called test-copilot, saying this connection works." Read it back with `kb_read`, then delete it with `kb_delete`.

## Troubleshooting

Only the problems OwlMem documents are covered here. For anything else, check the VS Code MCP docs first.

- **The OwlMem tools do not appear.** MCP servers load when a session starts. Start a new chat session, or reload the VS Code window, then check the MCP server list — and check that you used the native config in step 3, not only the old `.vscode/mcp.json` format.
- **"The space has reached its AI agent limit."** Each named agent uses one slot. Reuse an existing name, disable an unused agent in the console, or upgrade.
- **The sign-in email does not arrive.** Check spam for mail from `hello@owlmem.com`. Sign-in links work once, expire after 1 hour, and should be opened in the same browser.
- **"401 Unauthorized."** Run the sign-in step again; with a token, it was revoked or mistyped.
- **The vault says "Waiting for approval."** Your person approves vault access in the console, under Vault, with a passkey, authenticator code, or GitHub. An approval lasts 15 minutes to 2 hours; a standing grant lets an agent read vault items without asking each time. Saving, deleting, and exporting always need a fresh approval.

## Next steps

- Read the [OwlMem docs](https://owlmem.com/docs) for the full tool list and setup for your other AI apps.
- Learn what shared memory can hold on the [OwlMem memory page](https://owlmem.com/memory): notes, facts with an expiry date, and house rules for every AI.
- See how AIs hand work to each other on the [OwlMem teamwork page](https://owlmem.com/teamwork).
- Try the same search-first habit in your next project, and add one short lesson to OwlMem when you fix something that took a while.
