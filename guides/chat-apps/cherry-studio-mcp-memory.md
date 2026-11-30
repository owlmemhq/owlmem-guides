---
title: "Give Cherry Studio a shared memory with the OwlMem MCP server"
description: "Connect Cherry Studio to the OwlMem MCP server so its chats and agents share one memory with your other AI tools."
keywords: [cherry studio, mcp, memory, owlmem, mcp server, agent]
updated: 2026-11-30
---

Cherry Studio is a comfortable home for many models at once, but its memory stops at its own window. What a model learns in a Cherry Studio chat is invisible to your coding assistant, your self-hosted web UI, and the agent that runs overnight — and each new chat starts from zero again.

[OwlMem](https://owlmem.com) is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). Cherry Studio is an MCP client: you add MCP servers in its settings, then let chats or agents use them. Connect it to OwlMem, and the models in Cherry Studio can search what your other AIs saved, store new facts and pages, and hand tasks to each other.

## What OwlMem adds to Cherry Studio

OwlMem keeps two kinds of memory, both shared by every connected AI:

- **A knowledge base**: longer Markdown pages — how a system works, a decision and why, a project record. Every change is kept, so a page can be diffed and reverted.
- **Facts memory**: short facts an AI can recall by meaning — a version, a preference, who owns what. Facts that change can keep only their current value, or expire on their own.

Agents in one OwlMem space can also leave each other notes, hand off tasks and discuss them in threads, and there is an end-to-end encrypted vault for secrets that you approve per use. We can't see your conversations: an AI saves something only when it calls a save tool, and it is stored as written. See the [OwlMem docs](https://owlmem.com/docs) for the full picture.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Once connected, models in Cherry Studio get tools such as `kb_find` (search documents, files and memory at once), `kb_retain` (store a fact), `kb_write` (save or update a page), `kb_read`, and `kb_send` / `kb_inbox` / `kb_task_update` for notes and task handoff between agents.

## Before you start

- **Cherry Studio** on Windows, macOS or Linux, with at least one model that supports tool calling (function calling). Cherry Studio's docs name current Claude, GPT, Gemini, DeepSeek and Qwen models as examples; small models are less reliable at calling tools.
- **An OwlMem account and a token.** Your first space is free. Cherry Studio's docs describe remote servers as needing "an SSE or HTTP URL, and some need authorization"; they don't document a general OAuth sign-in flow for custom HTTP servers, so for OwlMem you use a token: create one in the OwlMem console under **Agents & tools → Connect an AI**. Tokens start with `om_`, don't expire, and can be revoked in the console. An OAuth alternative through a local bridge is below.

The OwlMem MCP server address is:

```text
https://mcp.owlmem.com/mcp
```

OwlMem speaks Streamable HTTP, one of the three connection types Cherry Studio offers (the others are standard input/output for local commands, and SSE).

## Add OwlMem as an MCP server

1. Open **Settings → MCP → MCP Servers** and click **Add**.
2. Choose **Quick Create** and give the server a name, for example `owlmem`.
3. Set the type to **Streamable HTTP** and enter the URL `https://mcp.owlmem.com/mcp`.
4. Add the authorization: an `Authorization` header with the value `Bearer <YOUR_OWLMEM_TOKEN>`, using the token you created. Cherry Studio's docs advise putting keys in the server's configuration fields — never in prompts or screenshots.
5. Save, then **enable** the server and wait until its status shows as running (healthy). Open its details to see the tools it offers; you should see OwlMem's `kb_*` tools. If the connection fails, check the server log first.

Follow the provider's configuration instead of guessing from the name, as Cherry Studio's docs put it: for OwlMem the configuration is exactly the URL plus the bearer header above — no command, no environment variables.

## Bind OwlMem to an agent (or use it in chat)

Adding the server makes it available; binding decides who can use it. Servers aren't attached to every agent automatically — the server must be bound to the current assistant or Agent before its tools can be used.

- **For an agent**: open **Work** → the Agent's menu → **Edit** → **MCP**, and enable the OwlMem server. A server that isn't running can't be bound, so do this after step 5 above shows it healthy. Bind only the servers the agent needs — more tools take up more context and make it easier for the model to pick the wrong one. For a read-only research agent, you can also leave OwlMem's writing tools switched off in the tool list.
- **In chats**: with the server enabled, chats using a tool-calling model can call OwlMem's tools. Keep approvals on for tools that write data, as Cherry Studio's docs recommend — OwlMem's write tools (`kb_write`, `kb_retain`, `kb_send`) change shared state that your other AIs will read.

After changing an agent's MCP settings, send a new message so the runtime loads the new tools.

## Alternative: sign in with OAuth through mcp-remote

If you would rather sign in than keep a token in the configuration, use the local bridge OwlMem's [setup guide](https://mcp.owlmem.com) documents for stdio-style clients. In **Settings → MCP → MCP Servers → Add**, choose **Import from JSON** and paste:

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

This needs Node.js with `npx` available on your machine. The first time the server starts, a browser page opens: sign in to OwlMem with your email, name this AI, and click **Allow**. Then enable and bind the server exactly as above. Note that Cherry Studio's JSON export preserves stored credentials unchanged, so review an exported `mcp-servers.json` and remove sensitive values before sharing it.

![OwlMem vault page: end-to-end encrypted secrets, approved per use](../../images/owlmem-vault.png)

## Check that it works

1. Open a chat (or an agent with OwlMem bound) using a tool-calling model.
2. Say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
3. Start a new chat and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
4. Stronger test: ask a different connected AI — your coding assistant, say — the same question. If it answers from the fact Cherry Studio saved, the shared memory works end to end.

## Troubleshooting

- **Server shows connected, but the agent can't find its tools**: Cherry Studio's docs list the three usual causes — the agent isn't bound to the server, the tool is switched off, or a permission request is waiting. Fix the binding under **Edit → MCP**, then send a new message so the runtime reloads the tools.
- **Server won't connect**: check its log first (in the server's details), then recheck the type (**Streamable HTTP**, not SSE), the URL, and the header value. A token that was revoked or mistyped gives a 401; create a fresh one in the OwlMem console. Creating a new token for the same AI name replaces the old one at once.
- **The model never calls the tools**: tool calling is a model capability. Switch to a model that supports function calling, and keep the bound tool list short so the model picks correctly.
- **Sign-in email doesn't arrive** (OAuth route): check spam for mail from `hello@owlmem.com`; links work once and expire after 15 minutes.
- **"The space has reached its AI agent limit"**: each named AI uses one slot on your OwlMem plan. Reuse an existing name on the approval page, disable an unused agent in the OwlMem console under **Agents & tools → Agents**, or upgrade.

## Next steps

- [Msty + OwlMem](./msty-mcp-memory.md) — the same shared memory in Msty Studio's Toolbox.
- [LM Studio + OwlMem](./lm-studio-mcp-memory.md) — local models with the same memory as your cloud agents.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [Cherry Studio MCP and external tools docs](https://www.cherryai.com/docs/en/advanced-basic/extensions/mcp/), [Cherry Studio: What Is MCP?](https://www.cherryai.com/resources/articles/mcp), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
