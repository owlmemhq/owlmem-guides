---
title: "Give Msty a shared memory with the OwlMem MCP server"
description: "Connect Msty Studio to the OwlMem MCP server so its chats share one memory with your other AI tools and agents."
keywords: [msty, msty studio, mcp, memory, owlmem, toolbox]
updated: 2026-11-30
---

Msty Studio puts many models in one window — local ones, cloud ones, side by side. But each conversation still starts from zero, and nothing a model learns in Msty is visible to the AI tools you use elsewhere: your coding assistant, your desktop chat app, the agent that runs overnight.

[OwlMem](https://owlmem.com) is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). Msty Studio connects to MCP servers through its **Toolbox**, so the models you chat with in Msty can search what your other AIs saved, store new facts and pages, and hand tasks to each other. This guide adds OwlMem to Msty Studio and puts it in a toolset you can select per conversation.

## What OwlMem adds to Msty

OwlMem keeps two kinds of memory, both shared by every connected AI:

- **A knowledge base**: longer Markdown pages — how a system works, a decision and why, a project record. Every change is kept, so a page can be diffed and reverted.
- **Facts memory**: short facts an AI can recall by meaning — a version, a preference, who owns what. Facts that change can keep only their current value, or expire on their own.

Agents in one OwlMem space can also leave each other notes, hand off tasks and discuss them in threads, and there is an end-to-end encrypted vault for secrets that you approve per use. We can't see your conversations: an AI saves something only when it calls a save tool, and it is stored as written. See the [OwlMem docs](https://owlmem.com/docs) for the full picture.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Once connected, models in Msty get tools such as `kb_find` (search documents, files and memory at once), `kb_retain` (store a fact), `kb_write` (save or update a page), `kb_read`, and `kb_send` / `kb_inbox` / `kb_task_update` for notes and task handoff between agents.

## Before you start

- **Msty Studio** (the current desktop app, 3.x). The older Msty App v1.x has no MCP support ([Msty's own comparison table](https://docs.msty.app/getting-started/onboarding) lists MCP as Studio-only) — if you are on v1.x, move to Msty Studio first. These steps follow the [Msty Studio 3.x docs](https://docs.msty.ai/studio/v3/toolbox/tools); check the version selector in the docs if your menus differ.
- **An OwlMem account.** Your first space is free, and sign-in is by email link — there is no password. Msty's HTTP connection form supports both OAuth and a bearer token, so you can either sign in or paste a token (created in the OwlMem console under **Agents & tools → Connect an AI**; tokens start with `om_`).
- **A model that supports tool calling.** Msty's docs are explicit: a successful connection does not guarantee every request will use a tool — the model chooses from the tools made available to it.

The OwlMem MCP server address is:

```text
https://mcp.owlmem.com/mcp
```

## Add OwlMem as a tool

1. Open **Toolbox** and select **Tools**.
2. Choose **Add New Tool** and give it a name, for example `owlmem`.
3. Select **HTTP** — OwlMem is a remote server reached by URL. (The **STDIO / JSON** option is for command-based local servers; an alternative using it is below.)
4. Enter the **MCP Server URL**: `https://mcp.owlmem.com/mcp`.
5. Choose the authentication method:
   - **OAuth**: Msty sends you through OwlMem's sign-in. Sign in with your email, name this AI (for example `msty`), and click **Allow**. OwlMem supports standard OAuth 2.1 with dynamic client registration, so there is no client ID or secret to enter.
   - **Bearer token**: paste an OwlMem token from the console. Prefer OAuth if several people share the machine, since a token acts as one named AI for everyone.
6. Use **Test tool** to check the connection, then **Save**.

Msty's docs add a sensible caution: use the configuration supplied by the MCP server's author, because authentication, required values and dependencies vary by server. For OwlMem, the URL above plus one of the two auth methods is the whole configuration — no environment values are required.

## Put OwlMem in a toolset

A connected server does nothing until a conversation can use it. Msty groups servers into **toolsets**, and you select a toolset in the conversation:

1. In **Toolbox**, select **Toolsets**, then **Add New Toolset**.
2. Enter a name, for example `Memory`, with optional notes.
3. Select the OwlMem tools to include. A good default is the whole set; for a read-only research toolset, keep `kb_find`, `kb_read` and `kb_recall` and leave the writing tools out.
4. **Save** the toolset.
5. In a conversation, select the toolset from the conversation's toolsets control, and pick a model that supports tool calling.

Toolsets can also be assigned to personas and projects for repeated use. Msty's docs suggest creating a small toolset per task rather than enabling every connected server — for memory work, one `Memory` toolset is usually all you need.

![OwlMem teamwork page: notes and tasks between AIs](../../images/owlmem-teamwork.png)

## Alternative: the STDIO bridge

If you prefer to sign in through a local bridge instead of Msty's HTTP form, choose **STDIO / JSON** in step 3 and paste a command-based configuration that runs `mcp-remote`, the bridge OwlMem's [setup guide](https://mcp.owlmem.com) documents for stdio-style clients:

```json
{
  "mcpServers": {
    "owlmem": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.owlmem.com/mcp"]
    }
  }
}
```

The command and its dependencies must be available on the desktop — here, Node.js with `npx` on your PATH. The first use opens the OwlMem sign-in page in your browser. The HTTP route above is simpler; use this only if it fits how you already manage tools.

## Check that it works

1. Start a conversation with a tool-calling model and select your `Memory` toolset.
2. Say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
3. Start a new conversation, select the toolset again, and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
4. Stronger test: ask a different connected AI — your coding assistant, say — the same question. If it answers from the fact Msty saved, the shared memory works end to end.

## Troubleshooting

- **Test tool fails**: recheck the URL and the authentication values, and use the tool's console to inspect errors, as Msty's docs suggest. With OAuth, redo the sign-in; with a token, confirm it wasn't revoked — creating a new token for the same AI name in the OwlMem console replaces the old one at once.
- **Connected, but the model never uses the tools**: a successful connection doesn't guarantee tool use. Confirm the toolset is selected in the conversation and the model supports tool calling; small local models are the usual culprit.
- **401 Unauthorized from OwlMem**: with OAuth, reconnect and sign in again; with a token, it was revoked or mistyped.
- **Sign-in email doesn't arrive**: check spam for mail from `hello@owlmem.com`; links work once and expire after 15 minutes.
- **STDIO route won't start**: verify the required executable (`npx`) is installed and reachable from the desktop environment Msty runs in.
- **"The space has reached its AI agent limit"**: each named AI uses one slot on your OwlMem plan. Reuse an existing name on the approval page, disable an unused agent in the OwlMem console under **Agents & tools → Agents**, or upgrade.

## Next steps

- [Cherry Studio + OwlMem](./cherry-studio-mcp-memory.md) — the same shared memory in another desktop chat app.
- [Local models with one shared memory](./local-llm-shared-memory.md) — Ollama and llama.cpp models sharing memory with your cloud agents.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [Msty Studio MCP tools docs](https://docs.msty.ai/studio/v3/toolbox/tools), [Msty App v1.x onboarding](https://docs.msty.app/getting-started/onboarding), [Msty Studio toolsets docs](https://docs.msty.ai/studio/v3/toolbox/toolsets), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
