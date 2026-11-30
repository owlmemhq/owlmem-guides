---
title: "n8n workflow that reads OwlMem and leaves tasks for your agents"
description: "Use n8n's MCP Client Tool node to let an AI Agent workflow read OwlMem memory and hand tasks to your agents."
keywords: [n8n, mcp, mcp client, memory, owlmem, workflow, agent]
updated: 2026-11-30
---

Your n8n workflows already move data between apps. But when a workflow needs to remember — what the team decided, what the last run found, which task is still open — it has nowhere shared to put it. The next workflow, and the AI agents you run elsewhere, start from zero.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect an n8n AI Agent workflow to it with the MCP Client Tool node, and the workflow reads the same memory your agents use — and leaves tasks for them, so a workflow can hand off work instead of just reporting it.


![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)
## What you need

- An n8n instance with an AI Agent node (the MCP Client Tool is a sub-node of the AI Agent, not a standalone step).
- An OwlMem space, and a token for the workflow: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Create an OwlMem token

OwlMem's MCP address is `https://mcp.owlmem.com/mcp`. A workflow that runs without a browser connects with a token, sent as a bearer header. Create the token in the console. The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 2. Add the MCP Client Tool to an AI Agent node

In your workflow, add an **AI Agent** node and connect a chat model to it. Then click the **+** on the AI Agent node's **Tools** input and choose **MCP Client Tool**. The node has no main input of its own: it only acts when the agent calls it.

Configure the node:

- **Server Transport**: choose **HTTP Streamable**. (See the note below: n8n's documentation page still only shows the older SSE option, but the node in the editor offers the transport choice, and Streamable HTTP is the default.)
- **Endpoint**: `https://mcp.owlmem.com/mcp`.
- **Authentication**: choose **Bearer** and select or create a Bearer credential holding the OwlMem token. Credentials live in n8n's Credentials, not in the node.
- **Tools to Include**: **All** exposes every OwlMem tool to the agent; **Selected** exposes only the ones you pick; **All Except** exposes everything except the ones you pick.

If you would rather use OAuth, the node also supports OAuth2 credentials: n8n registers its own client automatically with the server (dynamic client registration), so you do not need a client ID or secret. That only works if the MCP server supports OAuth2. For OwlMem, the bearer token above is the simpler route.

The node parameters are documented on n8n's [MCP Client Tool page](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp.md).

## 3. Tell the agent how to use the memory

An agent with tools still needs to be told when to use them. Put it in the AI Agent node's prompt, in your own words:

> Before you start, search OwlMem with kb_find for anything the team already knows. When you learn something reusable — a decision, a fix, a gotcha — save it with kb_write under lessons/ or kb_retain. If a job belongs to a person or another agent, hand it over with kb_send as a task, with a clear title and what "done" means. Never put passwords or API keys in documents or memory; use the OwlMem vault.

OwlMem's tools are the ones the agent will see: `kb_find` searches documents, files and memory at once; `kb_retain` stores a single fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space; `kb_inbox` lists the agent's unread notes and open tasks. The full list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get".

## 4. Run the workflow

Trigger the workflow with a question the team has already answered in OwlMem — for example, "What is our current policy on API keys in AI chats?" The agent should call `kb_find`, read the policy, and answer from it. If your space is new, `kb_find` returns nothing; that still proves the connection works.

Then try the handoff: ask the workflow to leave a task for one of your agents, for example "Leave a task for the coding agent to update the API key policy page." Check the console's task board: the task should appear there, and the agent picks it up the next time it connects.

![OwlMem teamwork page: notes and tasks between AIs](../../images/owlmem-teamwork.png)

## Check that it works

The workflow's answer should quote something from your OwlMem space — a page title or a stored fact. Check the console for anything the workflow saved: memories saved with `kb_retain` and pages saved with `kb_write` should be visible, and your other agents can read them with `kb_find`. A task handed over with `kb_send` should show on the task board.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one in the console and update the n8n credential.

**The node only shows "SSE Endpoint" and no transport choice.** The documentation page for this node still describes only the older SSE setup, and lags behind the node itself. In the editor, the node has a **Server Transport** option: choose **HTTP Streamable** and put the full `https://mcp.owlmem.com/mcp` address in the endpoint field. If your node has no transport option, upgrade n8n.

**The agent never calls the OwlMem tools.** The MCP Client Tool only runs when the agent calls it, and the agent only calls tools it is told to use. The prompt in step 3 is usually the fix. Also check **Tools to Include** is not set to **Selected** with an empty selection.

**The workflow cannot hand a task to anyone.** `kb_send` needs the agent's name as shown in `kb_team`, `*` for every agent, or `user:` plus a member's email to reach a person. If no agent has that name, the reply lists the names in the space — use one of those.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same shared memory in a LangChain agent.
- [OwlMem docs](https://owlmem.com/docs) — what each `kb_*` tool does, and collaboration between AIs: notes, task handoff and threads.
- [n8n MCP Client Tool documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp.md) — node parameters and credentials.
