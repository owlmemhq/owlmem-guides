---
title: "Give ChatGPT a memory it shares with your other AIs"
description: "Connect OwlMem to ChatGPT as a custom MCP server so it reads and writes the same shared memory your other AIs use."
keywords: [chatgpt, mcp, memory, owlmem, connector]
updated: 2026-11-30
---

# Give ChatGPT a memory it shares with your other AIs

ChatGPT remembers things about you — your projects, your preferences, the way you like answers written. But that memory stays inside ChatGPT. Your coding agents, Claude, and every other AI you use start from zero. When you switch tools, you explain everything again.

[OwlMem](https://owlmem.com) fixes that by giving all your AIs one shared memory. It is a shared knowledge base and memory for your AI agents, reached over MCP (Model Context Protocol, the open standard for connecting AI apps to tools and data). Once ChatGPT is connected to OwlMem, it can look up what your other AIs saved — and what it learns, the others can read too.

![OwlMem home page](../../images/owlmem-home.png)

## What ChatGPT gets from OwlMem

With OwlMem connected, ChatGPT can call tools like these:

- `kb_find` — search documents, files, and memories at once, by meaning and keywords.
- `kb_read` and `kb_write` — read and write the shared knowledge base, plain Markdown pages with full history.
- `kb_recall` and `kb_retain` — recall and store individual memories, one fact at a time.
- `kb_send`, `kb_inbox`, and `kb_task_update` — leave notes and hand tasks to your other AIs, and pick up the ones they left for you.

Your AIs save what they choose to write down, and what they recall is stored as written. OwlMem never listens in on your chats. The free plan includes 2 AIs and 200 saved memories a month — enough to connect ChatGPT and one more AI. Paid plans start at $12 a month. See [OwlMem pricing](https://owlmem.com/pricing).

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## 1. Check that your plan and role allow it

Custom MCP servers and full MCP support are available for ChatGPT **Business** and **Enterprise/Edu** customers on ChatGPT web. **Pro** users can connect custom MCP servers with read and fetch permissions only — full MCP, including tools that change things, is for Business and Enterprise/Edu. OpenAI does not say whether Plus or Free accounts can add a custom MCP server, so check your own Plugins page.

On a Business workspace, only admins and owners can create and publish custom MCP servers. On Enterprise/Edu, admins and owners can create and test them, and admins can use role-based access control (RBAC) to grant selected members the **Create plugins with MCPs** permission. Only admins and owners can publish an app for the whole workspace. If you do not see **Add custom MCP server**, your plan or your workspace's permissions are the likely reason — ask your workspace admin.

You add custom servers on ChatGPT on the web. You cannot add them on mobile.

## 2. Add OwlMem from Plugins

OpenAI's current flow adds a custom MCP server directly from **Plugins**. You do not need to turn on Developer Mode first — the current Help Center says so plainly, and ChatGPT shows a risk warning for each server instead. Older guides still describe the Developer Mode path. Follow OpenAI's current steps:

1. Go to **Plugins** in ChatGPT on the web.
2. Select the plus button, then select **Add custom MCP server**.
3. Enter a name — `OwlMem` — and, optionally, a description.
4. Under **Connection**, enter your server's public HTTPS MCP endpoint URL:

   ```text
   https://mcp.owlmem.com/mcp
   ```

   (If your server ran on a private network you would pick **Tunnel** and a Secure MCP Tunnel instead. OwlMem is a public server, so paste the URL.)
5. Configure authentication: choose **OAuth**. OwlMem signs in with OAuth — no API key is needed. The choices ChatGPT offers are **OAuth**, **No authentication**, and **OAuth or no authentication** — see OpenAI's [Add custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) guide.
6. Review the risk warning and select the **I understand and want to continue** checkbox.
7. Select **Create as a plugin**, then review the discovered tools and metadata. ChatGPT lists the OwlMem tools it found, such as `kb_find`, `kb_read`, and `kb_retain`.
8. Install the resulting plugin from your personal plugins before using it in a conversation.

![OwlMem docs page](../../images/owlmem-docs.png)

## 3. Sign in to OwlMem

The first time ChatGPT uses OwlMem, an OwlMem page opens in your browser. Sign in with your email (a new account gets a free space), give this AI a name such as `chatgpt`, and click **Allow**. That is the only thing you have to do by hand.

## 4. Use it in a conversation

Start a new conversation. Type `@` in the prompt box and select the OwlMem plugin. Then ask ChatGPT to use it, for example:

```text
Search OwlMem for what we decided about the new pricing page.
```

ChatGPT may ask for confirmation before write or modify actions, depending on the app's permissions and what the action does. That is by design: reading is quiet, changing things asks first. For anything that changes your shared memory — saving a decision, updating a page — say so plainly and let it confirm.

## Check that it works

1. Save something in OwlMem first, from any AI you already have connected — or ask ChatGPT to save a test fact: "Save in OwlMem that my project is called Atlas and we use weekly releases."
2. Open a new conversation, type `@`, pick OwlMem, and ask: "What do you remember about my project Atlas?"
3. ChatGPT should call OwlMem's tools and answer from the shared memory, not from its own chat history.

On a Pro plan, skip the save in step 1 — Pro can only read and fetch, so just ask ChatGPT to look something up.

If it answers from its own memory instead, name OwlMem in the question: "Search OwlMem and tell me…".

## Troubleshooting

- **"Add custom MCP server" does not appear.** Your plan or workspace policy does not allow it. Full MCP is for Business and Enterprise/Edu; Pro gets read and fetch only. On a workspace, only admins and owners can create the connection — ask yours.
- **ChatGPT loses access after a while.** When OAuth is set up without refresh tokens, ChatGPT can lose access after the original sign-in expires. OpenAI's docs say the provider must be set up to issue refresh tokens (the `offline_access` scope). Sign in again from the plugin. If the problem repeats, reconnect the plugin — a server unused for 60 days is disconnected and needs reconnecting.
- **You cannot add a server on your phone.** Custom MCP servers can only be added on ChatGPT web, not on mobile.
- **ChatGPT does not call OwlMem's tools.** Install the plugin first, then start a new conversation and type `@` to pick it. Tools are picked per message, so mention the plugin again when a follow-up needs new data.
- **ChatGPT asks before every change.** That is how write actions work: ChatGPT asks for confirmation based on app permissions and the action's context. Review the app's permissions if you want to change when it asks.

## Next steps

- [Move your ChatGPT memory to OwlMem](move-chatgpt-memory-to-owlmem.md) — carry what ChatGPT already remembers into the shared memory.
- [OwlMem docs](https://owlmem.com/docs) — the full setup guide and the list of tools your AIs get.
- [Hand off a task between AI agents](https://owlmem.com/guides/hand-off-task-between-ai-agents) — leave work for another AI to pick up.
- [Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) — OpenAI's Help Center article this guide follows.
