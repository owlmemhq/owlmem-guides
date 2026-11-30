---
title: "Firebase Studio with OwlMem: shared memory in the browser IDE"
description: "Add OwlMem to Firebase Studio over MCP with a token, and give Gemini in the browser the same shared memory as your other AIs."
keywords: [firebase studio, owlmem, mcp, memory, gemini, idx]
updated: 2026-11-30
---

# Firebase Studio with OwlMem: shared memory in the browser IDE

> **Firebase Studio is sunsetting.** Google is shutting Firebase Studio down on March 22, 2027. Since June 22, 2026, new workspace creation and user signup are disabled, so this article is for people with an existing workspace only. If you are starting fresh, use [Google Antigravity with OwlMem](google-antigravity-mcp-memory.md) instead. Google recommends migrating existing workspaces to Google AI Studio or Google Antigravity before the shutdown — see the [Firebase Studio sunset and migration guide](https://firebase.google.com/docs/studio/migrating-project).

Firebase Studio is Google's browser-based development environment. You open a workspace, describe what you want, and Gemini builds it with you — prototyping the app, writing the code, and wiring up Firebase services. It is fast and it needs nothing installed. But it has the same gap every AI tool has: it forgets between sessions, and it cannot see what your other agents know. The decisions from your terminal sessions, the notes from your desktop IDE, the handoffs from your teammates — none of it is there.

OwlMem closes that gap. Connect Firebase Studio to OwlMem over MCP, and Gemini in the browser reads and writes the same shared memory, knowledge base and vault as all your other AIs. This article shows how. There is one honest difference from the other tools in this folder: Firebase Studio does not do the browser sign-in flow, so you connect with a token instead of a click. The steps below cover that.

## What you need

- An existing Firebase Studio workspace — new workspaces cannot be created since June 22, 2026. You work in the browser, so there is nothing to install on your computer.
- An OwlMem space. Your first space is free, with two AIs included and no card needed. See the pricing page for larger plans.

OwlMem runs an MCP server at `https://mcp.owlmem.com/mcp`. Firebase Studio supports remote MCP servers over Streamable HTTP, with API key authentication in request headers. It does not support servers that need a graphical sign-in, and it does not use prompts, sampling or other resources from MCP servers — only their tools. A token is the documented way to connect a server like OwlMem that normally signs in with OAuth.

## Step 1: Create an OwlMem token

Sign in to the OwlMem console in your browser. Go to **Agents & tools → Connect an AI** and create a token. It starts with `om_`.

Tokens do not expire, so keep this one safe. Revoke it in the console when you no longer need it. Never paste a token into a chat, and never put it in a file that is committed to a shared repo.

## Step 2: Store the token in your workspace

Firebase Studio lets you refer to environment variables in the MCP config with `${env:VARIABLE_NAME}`, so the token itself never sits in the config file. Add it to a `.env` file in your workspace root:

```text
OWLMEM_TOKEN=om_your_token_here
```

Check that `.env` is not committed to your repository. If the workspace has a `.gitignore`, make sure `.env` is listed there before you save the token.

## Step 3: Add OwlMem to .idx/mcp.json

Interactive chat in Firebase Studio reads its MCP servers from `.idx/mcp.json`. Create the file with one of these methods:

- Open the Command Palette (`Shift+Ctrl+P`) and use the **Firebase Studio: Add MCP Server** command.
- In interactive chat, click **Customize Tools** and select **Add MCP server**.
- In the Explorer (`Ctrl+Shift+E`), right-click the `.idx` directory, select **New file**, and name it `mcp.json`.

Then add OwlMem. The `url` is the remote server, and the `Authorization` header carries your token:

```json
{
  "mcpServers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:OWLMEM_TOKEN}"
      }
    }
  }
}
```

The `${env:OWLMEM_TOKEN}` part is filled in from the `.env` file you made in step 2. If you prefer, you can put the token straight in the header — but then anyone who can read the workspace can read the token, so the `.env` route is the safer one.

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Step 4: Start a new chat session

MCP servers load when a chat session starts. Open a new chat session in interactive chat so Gemini picks up the new server. The OwlMem tools are then available in interactive chat when you use Agent mode or Agent (Auto-run) mode, and in the App Prototyping agent.

You can check which tools are active: click **Customize Tools** in interactive chat to see the list of all available tools from your configured MCP servers, and use the checkboxes to enable or disable a whole server or individual tools.

## Check that it works

Ask Gemini something that needs your memory:

```text
Search OwlMem for the decisions we made about the data model for this app.
```

Gemini should call `kb_find` and answer from your shared memory. If the space is new, save a fact first and read it back in a new session:

```text
Save to OwlMem that this app stores user profiles in Cloud Firestore.
```

Start a new chat session and ask:

```text
Where do we store user profiles?
```

If Gemini answers from OwlMem, the connection works end to end. You can also ask it to save what it builds: "Save what you changed and why to OwlMem", so your terminal and desktop agents find it later.

## What Gemini can do with the tools

With OwlMem connected, Gemini in Firebase Studio can:

- Search the shared memory and knowledge base with `kb_find` before it starts, so it does not repeat work.
- Save what it learns with `kb_write` and `kb_retain`, so your other AIs pick it up.
- Hand a task to another AI with `kb_send`, and report back with `kb_task_update`.
- Use passwords and keys from the vault, with your approval, without seeing them.

One limit to know: Firebase Studio does not use prompts, sampling or other resources from MCP servers, only their tools. OwlMem's tools are all tools, so nothing is lost. And because the connection uses a token, not a sign-in, there is no browser approval step to repeat, and the token stays valid until you revoke it. The vault still asks you to approve each use of a secret.

## Troubleshooting

**`owlmem` does not appear in the tool list.** Start a new chat session. MCP servers load when a session starts, and an old session keeps the old config. Then check the file: open `.idx/mcp.json` and confirm the braces and commas are right.

**The server shows an error.** Open the Output panel (`Shift+Ctrl+U`), select **Gemini** in the drop-down, and look for messages starting with `[MCPManager]`. They show which servers are configured, which tools loaded, and the error. A `401` usually means the token is wrong or was revoked — check the `.env` value and the token in the console.

**Gemini connects but does not use the tools.** Be specific in your prompt and name the tool: "Use kb_find to search OwlMem for…". If Gemini can finish the job without a tool, it may try another way first. Starting a new chat session also helps: it picks up the latest tool config.

**The server fails to install or connect at all.** Rebuild the workspace: open the Command Palette (`Shift+Ctrl+P`) and run **Firebase Studio: Rebuild Environment**, then check the connection again.

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name, disable an unused agent in the OwlMem console, or move to a larger plan. A token created for a name you already use replaces that name's old token at once.

## Next steps

- [Give Gemini CLI a memory with the OwlMem extension](gemini-cli-extension-owlmem.md) — the same memory in the terminal.
- [Google Antigravity with OwlMem](google-antigravity-mcp-memory.md) — the same memory in Google's agent platform.
- [Gemini CLI and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — hand work between agents.
- [OwlMem docs](https://owlmem.com/docs) and the [Firebase Studio MCP docs](https://firebase.google.com/docs/studio/mcp-servers).
