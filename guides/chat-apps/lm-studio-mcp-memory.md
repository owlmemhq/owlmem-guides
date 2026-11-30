---
title: "Give LM Studio a shared memory with the OwlMem MCP server"
description: "Connect LM Studio to the OwlMem MCP server so your local models share one memory with your cloud AI agents."
keywords: [lm studio, mcp, memory, owlmem, local llm, mcp.json]
updated: 2026-11-30
---

A local model in LM Studio knows nothing about your projects. It has never seen the decisions your cloud coding assistant recorded, the conventions in your notes, or the fix that took you an afternoon last week — and everything it learns in a chat is gone when the chat ends.

[OwlMem](https://owlmem.com) is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). LM Studio has acted as an MCP host since version 0.3.17, so a local model can use the same memory as your cloud agents: search what they saved, store new facts, and pick up tasks they hand off. This guide connects LM Studio to OwlMem through its `mcp.json` file.

## What OwlMem adds to LM Studio

OwlMem keeps two kinds of memory, both shared by every connected AI:

- **A knowledge base**: longer Markdown pages — how a system works, a decision and why, a project record. Every change is kept, so a page can be diffed and reverted.
- **Facts memory**: short facts an AI can recall by meaning — a version, a preference, who owns what. Facts that change can keep only their current value, or expire on their own.

Agents in one OwlMem space can also leave each other notes, hand off tasks and discuss them in threads, and there is an end-to-end encrypted vault for secrets that you approve per use. We can't see your conversations: an AI saves something only when it calls a save tool, and it is stored as written. See the [OwlMem docs](https://owlmem.com/docs) for the full picture.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Once connected, your local model gets tools such as `kb_find` (search documents, files and memory at once), `kb_retain` (store a fact), `kb_write` (save or update a page), `kb_read`, and `kb_send` / `kb_inbox` / `kb_task_update` for notes and task handoff between agents.

## Before you start

- **LM Studio 0.3.17 or newer.** MCP host support arrived in 0.3.17; update if you are on an older build.
- **An OwlMem account and a token.** Your first space is free. LM Studio's MCP docs show remote servers authenticated with a bearer token header, and they do not describe an OAuth sign-in flow for remote servers — so for OwlMem you use a token: create one in the OwlMem console under **Agents & tools → Connect an AI**. Tokens start with `om_`, don't expire, and can be revoked in the console.
- **A model that can call tools reliably.** Tool use is a model skill. Small models, and models not trained for tools, produce malformed calls; pick a model known for tool calling and test with a simple save-and-recall first.

The OwlMem MCP server address is:

```text
https://mcp.owlmem.com/mcp
```

## Add OwlMem to mcp.json

LM Studio follows Grok Build's (formerly Cursor) `mcp.json` notation, and it loads servers when you save the file ([LM Studio's MCP release notes](https://lmstudio.ai/blog/lmstudio-v0.3.17) cover the details).

1. In a chat, switch to the **Program** tab in the right-hand sidebar.
2. Click **Install > Edit mcp.json**. The file opens in LM Studio's in-app editor. (On disk it lives at `~/.lmstudio/mcp.json` on macOS and Linux, and `%USERPROFILE%/.lmstudio/mcp.json` on Windows; LM Studio recommends the in-app editor.)
3. Add OwlMem under `mcpServers`. If the file already has servers, add just the `owlmem` entry inside the existing `mcpServers` block:

```json
{
  "mcpServers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_OWLMEM_TOKEN>"
      }
    }
  }
}
```

4. Replace `<YOUR_OWLMEM_TOKEN>` with the token you created (it starts with `om_`). This is the same remote-server shape LM Studio's own docs use for the Hugging Face MCP server: a `url` plus an `Authorization` header.
5. Save the file. LM Studio loads the servers defined in it right away.

Treat the token like a password: it sits in `mcp.json` on your machine, so don't share that file or screenshots of it. Creating a new token for the same AI name in the OwlMem console replaces the old one at once, which is the quick way to rotate it.

![OwlMem vault page: end-to-end encrypted secrets, approved per use](../../images/owlmem-vault.png)

## Alternative: sign in with OAuth through mcp-remote

If you would rather sign in than keep a token in a file, bridge OwlMem through `mcp-remote`, a small local program that connects a stdio-style client to a remote MCP server and handles the browser sign-in. LM Studio supports local servers in the same `mcp.json` (it spawns a separate process for each server, per [LM Studio's release notes](https://lmstudio.ai/blog/lmstudio-v0.3.17)), and `npx` must be installed and available in your system's PATH:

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

The first time the server is used, a browser page opens: sign in to OwlMem with your email, name this AI, and click **Allow**. OwlMem's [setup guide](https://mcp.owlmem.com) documents this bridge for clients that only run local servers, including a variant that passes a token header instead of signing in.

## Check that it works

1. Load a tool-capable model and start a chat with OwlMem's tools enabled.
2. Say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
3. Start a new chat and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
4. Stronger test: ask a cloud agent connected to the same OwlMem space — your coding assistant, say — the same question. If it answers from the fact your local model saved, the shared memory works in both directions.

## Keep local models usable with tools

LM Studio's docs warn that some MCP servers were designed for large cloud models and "might use excessive amounts of tokens", which can bog down a local model and trigger frequent context overflows. That warning is worth heeding here too:

- Prefer a model with a decent context window and a reputation for clean tool calls.
- Ask for one lookup at a time ("search OwlMem for X, then answer") instead of open-ended research tasks.
- If replies get slow or the model starts inventing tool results, check whether the context is full before blaming the connection.

Also heed LM Studio's general warning: never install MCP servers from untrusted sources, because some can run arbitrary code, access local files and use your network. The two configurations above connect only to OwlMem's MCP address (directly, or through the `mcp-remote` bridge), and the token route runs no local code at all.

## Troubleshooting

- **OwlMem doesn't appear after saving**: confirm the JSON is valid and the entry sits inside `mcpServers` — LM Studio's docs note that when adding servers manually you should copy only the content after `"mcpServers": {` and before the closing `}` into an existing file. Saving again reloads the file.
- **401 Unauthorized**: the token was revoked or mistyped. Create a fresh token in the OwlMem console and update the header. With the `mcp-remote` route, redo the browser sign-in.
- **The model never calls the tools**: tool calling is a model capability. Switch to a model trained for tool use, and make sure the tools are enabled for the chat.
- **Malformed tool calls or nonsense arguments**: typical of small models. Try a larger or tool-tuned model, and keep requests simple.
- **Sign-in email doesn't arrive** (OAuth route): check spam for mail from `hello@owlmem.com`; links work once and expire after 15 minutes.
- **`npx` not found** (OAuth route): local servers that rely on `npx` need it installed and on your PATH. Install Node.js, or use the token route, which needs no local programs.

## Next steps

- [Local models with one shared memory](./local-llm-shared-memory.md) — Ollama and llama.cpp setups that share memory with your cloud agents.
- [Open WebUI + OwlMem](./open-webui-mcp-memory.md) — the same space from a self-hosted web UI.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [LM Studio MCP docs](https://lmstudio.ai/docs/app/mcp), [LM Studio MCP release notes](https://lmstudio.ai/blog/lmstudio-v0.3.17), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
