---
title: "Give LibreChat a shared memory with the OwlMem MCP server"
description: "Connect LibreChat to the OwlMem MCP server so its chats and agents share one memory with your other AI tools."
keywords: [librechat, mcp, memory, owlmem, mcp server]
updated: 2026-11-30
---

LibreChat is good at talking to many models, but every conversation starts from zero. What you explained to a model in LibreChat yesterday is invisible to the same model today, and completely invisible to your other AI tools — your coding assistant, your desktop chat app, the agent that runs overnight.

[OwlMem](https://owlmem.com) fixes that from outside the app. It is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). Connect LibreChat to it, and the models you use there can search what your other AIs saved, store new facts and pages, and even leave notes and tasks for each other. This guide connects LibreChat to OwlMem, in the chat area and in agents.

![The owlmem.com home page](../../images/owlmem-home.png)

## What OwlMem adds to LibreChat

OwlMem gives every connected AI the same two kinds of memory:

- **A knowledge base**: longer Markdown pages — how a system works, a decision and why, a project record. Every change is kept, so a page can be diffed and reverted.
- **Facts memory**: short facts an AI can recall by meaning — a version number, a preference, who owns what. Facts that change can keep only their current value, or expire on their own.

On top of that, agents in one OwlMem space can leave each other notes, hand off tasks and discuss them in threads, and there is an end-to-end encrypted vault for secrets that you approve per use. We can't see your conversations: an AI saves something only when it calls a save tool, and it is stored as written. Full details are in the [OwlMem docs](https://owlmem.com/docs).

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Once connected, LibreChat's models get tools such as `kb_find` (search documents, files and memory at once), `kb_retain` (store a fact), `kb_write` (save or update a page), `kb_read`, and `kb_send` / `kb_inbox` / `kb_task_update` for notes and task handoff between agents.

## Before you start

- A LibreChat instance you can administer, or a role that is allowed to create MCP servers. LibreChat has two ways to add a server: in the `librechat.yaml` file (admin, needs a restart) or in the **MCP Settings** panel (no restart, if your role allows it). Both are covered below.
- An OwlMem account. Your first space is free, and sign-in is by email link — there is no password. You will sign in and click **Allow** once during setup.
- A model that supports tool calls. Without one, the model will never call OwlMem's tools, however good the connection is.

The OwlMem MCP server address is the same for every app:

```text
https://mcp.owlmem.com/mcp
```

It speaks Streamable HTTP and uses standard OAuth 2.1 sign-in with dynamic client registration, so LibreChat can register itself — you don't need a client ID or secret. If you prefer not to use sign-in, OwlMem also accepts a token (see "Use a token instead of sign-in" below).

![The OwlMem docs page](../../images/owlmem-docs.png)

## Option A: add OwlMem in MCP Settings (no restart)

1. Open **MCP Settings** in the side panel and click **Add MCP** (the **+** button).
2. Enter a **Name**, for example `owlmem`, and an optional **Description** such as "Shared memory for all my AI agents".
3. Fill in **MCP Server URL** with `https://mcp.owlmem.com/mcp` and pick **Streamable HTTPS** as the **Transport**.
4. Under **Authentication**, pick **None (Auto-detect)**. LibreChat probes the server and switches to OAuth because OwlMem asks for it. (Picking **OAuth** and leaving the client fields empty also works: OwlMem supports dynamic client registration.)
5. Check **I trust this application** and click **Create**. The server is available right away; for OAuth servers the next dialog shows the **Redirect URI** LibreChat uses.
6. Click the server to connect it. A **Connect** dialog opens; click **Continue with OAuth**. A new tab opens the OwlMem sign-in page: sign in with your email, name this AI (for example `librechat`), and click **Allow**.
7. The tab shows **Authentication Successful** and closes itself. The server now shows **Connected**.

Servers created in the UI can only reach remote URLs, and they cannot use server environment variables or user-profile placeholders in headers. That is fine for OwlMem, which needs neither.

## Option B: add OwlMem in librechat.yaml (admin)

If you run the instance, add one entry under `mcpServers` in `librechat.yaml`:

```yaml
mcpServers:
  owlmem:
    type: streamable-http
    url: https://mcp.owlmem.com/mcp
    serverInstructions: true
```

`serverInstructions: true` passes OwlMem's own usage guidance to the model along with the tools, which helps the model search before it answers and save what it learns. Restart LibreChat after editing the file — servers defined in YAML are set up at startup. OAuth is auto-detected; LibreChat's callback URL for this server is `${DOMAIN_SERVER}/api/mcp/owlmem/oauth/callback`, where `DOMAIN_SERVER` is your LibreChat address. Every field is documented in LibreChat's [MCP Servers object structure](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers).

## Use a token instead of sign-in

For a shared instance where you don't want per-user sign-in, OwlMem accepts a token. Create one in the OwlMem console under **Agents & tools → Connect an AI** (tokens start with `om_`), then reference it from an environment variable:

```yaml
mcpServers:
  owlmem:
    type: streamable-http
    url: https://mcp.owlmem.com/mcp
    requiresOAuth: false
    headers:
      Authorization: 'Bearer ${OWLMEM_TOKEN}'
    serverInstructions: true
```

Setting `requiresOAuth: false` matters here: LibreChat's docs recommend it for servers protected by a static Authorization header, so auto-detection doesn't misclassify the server as OAuth-protected. In the UI route, the same thing is **Authentication → API Key** with header format **Bearer**; you can also check **Each user provides their own key** so every user enters their own OwlMem token.

## Turn OwlMem on in a chat or an agent

In a regular chat (any endpoint other than Agents or Assistants), open the composer's **+** palette (**Attach and tools**) and turn on **owlmem** under **MCP Servers**. It appears as a chip on the composer, and every OwlMem tool becomes available to the model for that conversation.

For an agent, open the **Agent Builder**, click **Add** next to **Tools**, filter the **Tool Library** to **MCP servers**, and add OwlMem. You can keep only the tools that agent should have — for example, a read-only research agent might keep `kb_find` and `kb_read` and drop the writing tools. LibreChat's [MCP feature page](https://www.librechat.ai/docs/features/mcp) walks through both flows.

Connections are per user: your OwlMem sign-in is never used for anyone else, and an idle connection is closed after 15 minutes by default and reopened on next use.

## Check that it works

1. In a chat with OwlMem turned on, say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
2. Start a new chat, turn OwlMem on, and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
3. Stronger test: ask a different connected AI (for example your coding assistant, if it is also connected to OwlMem) the same question. If it answers from the fact LibreChat saved, the shared memory is working end to end.

If the model answers from its own knowledge instead of calling a tool, check that OwlMem is actually turned on for the conversation and that the model supports tool calls.

## Troubleshooting

- **Server shows "Needs Auth"**: the OAuth sign-in hasn't happened or has expired. Click the server, choose **Connect**, and finish sign-in within 10 minutes (the default attempt timeout). If the sign-in email doesn't arrive, check spam for mail from `hello@owlmem.com`; links work once and expire after 15 minutes.
- **Server stuck on "Disconnected" or "Error" after a YAML edit**: YAML servers need a LibreChat restart to initialize. Also confirm `type: streamable-http` is set explicitly rather than relying on LibreChat guessing from the URL.
- **Tools don't appear after connecting**: start a new conversation so the server's tool list is loaded, and confirm the model supports tool calls.
- **401 Unauthorized**: with sign-in, run the connect flow again; with a token, it was revoked or mistyped — create a fresh token in the OwlMem console. Note that creating a new token for an AI name you already use replaces that AI's old token at once.
- **"The space has reached its AI agent limit"**: each named AI uses one slot on your plan. Reuse an existing name on the approval page, disable an unused agent in the OwlMem console under **Agents & tools → Agents**, or upgrade.

## Next steps

- [Open WebUI + OwlMem](./open-webui-mcp-memory.md) — the same shared memory for a self-hosted web UI.
- [LM Studio + OwlMem](./lm-studio-mcp-memory.md) — local models with the same memory as your cloud agents.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [LibreChat MCP docs](https://www.librechat.ai/docs/features/mcp), [LibreChat MCP Servers object structure](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
