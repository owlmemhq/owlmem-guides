---
title: "Give Open WebUI a shared memory with the OwlMem MCP server"
description: "Connect Open WebUI to the OwlMem MCP server so your local and cloud models share one memory across every AI tool."
keywords: [open webui, mcp, memory, owlmem, ollama, mcpo]
updated: 2026-11-30
---

Open WebUI is where many people run their local models, but its chats are an island. A fact you teach a model there stays there. Your coding assistant never sees it, your desktop chat app never sees it, and next week's conversation in Open WebUI itself starts from zero again.

[OwlMem](https://owlmem.com) is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). Open WebUI has supported MCP natively since v0.6.31, so connecting the two takes a few minutes: after that, the models in Open WebUI — local ones served by Ollama included — can search what your other AIs saved, store new facts and pages, and hand tasks to each other.

## What OwlMem adds to Open WebUI

OwlMem keeps two kinds of memory, both shared by every connected AI:

- **A knowledge base**: longer Markdown pages — how a system works, a decision and why, a project record. Every change is kept, so a page can be diffed and reverted.
- **Facts memory**: short facts an AI can recall by meaning — a version, a preference, who owns what. Facts that change can keep only their current value, or expire on their own.

Agents in one OwlMem space can also leave each other notes, hand off tasks and discuss them in threads, and there is an end-to-end encrypted vault for secrets that you approve per use. We can't see your conversations: an AI saves something only when it calls a save tool, and it is stored as written. See the [OwlMem docs](https://owlmem.com/docs) for the full picture.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

Once connected, models in Open WebUI get tools such as `kb_find` (search documents, files and memory at once), `kb_retain` (store a fact), `kb_write` (save or update a page), `kb_read`, and `kb_send` / `kb_inbox` / `kb_task_update` for notes and task handoff between agents.

## Before you start

- **Open WebUI v0.6.31 or newer.** Native MCP support arrived in v0.6.31; older versions need the mcpo proxy route described at the end.
- **Admin access.** MCP servers can only be added by administrators, by design. Regular users then connect their own accounts to the server an admin registered.
- **`WEBUI_SECRET_KEY` set and stable.** Open WebUI encrypts stored OAuth client info and session tokens with a key derived from it. If the key changes on container restart, the tokens become undecryptable and every OAuth connection has to be re-authorised. Set it in your Docker config and keep it.
- **An OwlMem account.** Your first space is free, and sign-in is by email link — there is no password.
- **A model with reliable tool calling.** MCP connects Open WebUI to the tools; it does not improve the model's ability to use them. A weak model may ignore tools or send wrong arguments even with a perfect connection.

The OwlMem MCP server address is:

```text
https://mcp.owlmem.com/mcp
```

OwlMem speaks Streamable HTTP — the one transport Open WebUI's native MCP support uses — and supports OAuth 2.1 with dynamic client registration, which is exactly Open WebUI's **OAuth 2.1** auth mode.

## Add OwlMem as an external tool server

![The OwlMem docs page](../../images/owlmem-docs.png)

1. Open **Settings > Integrations** (admin section).
2. Under **External Tool Servers**, click **+ Add Connection**. The Integrations page holds several sections, so make sure it is that one.
3. Set **Type** to **MCP (Streamable HTTP)**. This matters: entering MCP-style configuration into an **OpenAPI** connection can crash the UI or leave it loading forever.
4. Enter the **Server URL**: `https://mcp.owlmem.com/mcp`.
5. In **Auth**, select **OAuth 2.1**. This mode uses dynamic client registration, so there is no client ID or secret to paste — Open WebUI registers itself with OwlMem. Leave **OAuth Resource Parameter** on **Automatic** and **OAuth Scopes** on **Use discovered scopes** unless sign-in fails and an error points at them.
6. Click **Register Client**, then **Save**. If prompted, restart Open WebUI.
7. Optionally, scope the connection with **Access** so only the right users or groups can use it.

If you want to check the authorization setup before anyone signs in, the verify button beside the URL reads **Check OAuth Discovery**. A green "OAuth discovery successful" means the authorization server was found; it lists no tools and calls none, so it says nothing about whether tool calls will work.

## Connect your account and use it

Registering the server is the admin's job; connecting an account is each user's. The first time someone enables the OwlMem tool from the **+** menu in a chat, Open WebUI sends them to OwlMem to sign in and click **Allow**, and the access they grant is stored against their account alone — nobody else inherits it. An admin can also start the same flow from the connection itself: reopen it under **Settings > Integrations** and use **Authorize OAuth** (it appears once a client is registered and the connection has been saved).

Two details from Open WebUI's docs are worth knowing. The authorization is bound to the account and browser session that started it, so finish it in the same browser, signed in as the same person. And OAuth 2.1 tools cannot be set as default tools — each user enables OwlMem per chat from the **+** menu.

## Use a token instead of OAuth

If you run a single-user instance and prefer a static credential, create a token in the OwlMem console under **Agents & tools → Connect an AI** (tokens start with `om_`), then set **Auth** to **Bearer** and paste the token into the **Key** field. You must populate the Key field: selecting Bearer without a key sends an empty Authorization header, which many servers reject immediately. A token acts as one named AI for everyone who uses the connection, whereas OAuth 2.1 gives each user their own OwlMem identity — prefer OAuth on multi-user instances.

## Older Open WebUI, or stdio servers: the mcpo proxy

Before v0.6.31, and for MCP servers that only run locally over stdio, Open WebUI provides **mcpo**, an MCP-to-OpenAPI proxy. It wraps an MCP server in standard HTTP endpoints that Open WebUI adds as an OpenAPI tool server:

```bash
uvx mcpo --port 8000 -- your_mcp_server_command
```

For OwlMem you don't need this on a current Open WebUI — the native Streamable HTTP connection above is simpler — but mcpo is the documented route for local stdio servers, and it also supports OAuth 2.1 with dynamic client registration for streamable-http servers ([mcpo README](https://github.com/open-webui/mcpo)). See Open WebUI's [MCP support page](https://docs.openwebui.com/features/extensibility/plugin/tools/openapi-servers/mcp/) for the proxy setup.

## Check that it works

1. Open a chat with a tool-capable model, click **+ > Tools**, and enable the OwlMem tool. Complete the OwlMem sign-in if this is your first time.
2. Say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
3. Start a new chat, enable OwlMem again, and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
4. Stronger test: ask a different connected AI — your coding assistant, say — the same question. If it answers from the fact Open WebUI saved, the shared memory works end to end.

## Troubleshooting

- **External Tool Servers section is greyed out**: `ENABLE_TOOL_SERVERS` is set to `False`. Turn it back on.
- **UI crashes or loads forever after adding the server**: the connection was probably created with **Type** set to **OpenAPI** instead of **MCP (Streamable HTTP)**. Disable the connection under **Settings > Integrations** and re-add it with the correct type.
- **"Error decrypting tokens" after a restart**: `WEBUI_SECRET_KEY` changed or was never set. Set a stable value; affected OAuth connections then need one re-authorisation.
- **Connection rejected immediately with Bearer auth**: the **Key** field is empty, so an empty Authorization header was sent. Fill in the OwlMem token, or switch to **OAuth 2.1**.
- **Sign-in lands back on Open WebUI with an error notification**: the authorization must be finished in the same browser, signed in as the same person, at the address in `WEBUI_URL`. Enable the tool again to retry.
- **The model ignores the tools**: this is a model problem, not a connection problem. Try a stronger model with reliable native tool calling — with Ollama, pick a model that lists tool support.
- **401 Unauthorized from OwlMem**: with OAuth, reconnect the account; with a token, it was revoked or mistyped. Creating a new token for an AI name you already use replaces that AI's old token at once.

## Next steps

- [Local models with one shared memory](./local-llm-shared-memory.md) — Ollama and llama.cpp models sharing memory with your cloud agents.
- [LibreChat + OwlMem](./librechat-mcp-memory.md) — the same space from another chat app.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [Open WebUI MCP docs](https://docs.openwebui.com/features/extensibility/mcp/), [Open WebUI MCP support (mcpo)](https://docs.openwebui.com/features/extensibility/plugin/tools/openapi-servers/mcp/), [mcpo README](https://github.com/open-webui/mcpo), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
