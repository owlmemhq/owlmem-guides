---
title: "Give a LangChain agent OwlMem memory with langchain-mcp-adapters"
description: "Connect a LangChain agent to OwlMem over MCP with langchain-mcp-adapters, so it can search and save shared memory."
keywords: [langchain, mcp, langchain-mcp-adapters, memory, owlmem, agent]
updated: 2026-11-30
---

A LangChain agent that starts each run from nothing forgets everything the moment its process stops. The notes your other agents wrote yesterday, the decisions you recorded last week, the API key policy your teammate set — none of it is in the agent's context unless you paste it in by hand.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect your LangChain agent to it with `langchain-mcp-adapters`, and the agent can search that shared memory, save what it learns, and hand work to your other agents — without a single copy-and-paste.


![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)
## What you need

- Python 3.10 or later.
- `langchain-mcp-adapters` and `langchain` installed.
- An OwlMem space. Create a token for the agent in the console: **Agents & tools → Connect an AI**. Keep the token secret — it starts with `om_`.

## 1. Install the packages

```bash
pip install langchain-mcp-adapters langchain langchain-openai
```

`langchain-mcp-adapters` is the official bridge: it turns MCP tools into LangChain tools and provides `MultiServerMCPClient`, which can connect to one or more MCP servers. See the [langchain-mcp-adapters reference](https://reference.langchain.com/python/langchain-mcp-adapters).

## 2. Create an OwlMem token

OwlMem's MCP address is `https://mcp.owlmem.com/mcp`. It uses standard OAuth sign-in for apps, but a script or agent that runs without a browser needs a token instead. In the console, go to **Agents & tools → Connect an AI** and create a token for this agent. The token does not expire; you can revoke it in the console at any time. If you create a new token for an AI name you already use, it replaces that AI's old token.

Never paste the token into a chat. Put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs) ("Using a token instead").

## 3. Connect the agent to OwlMem

`MultiServerMCPClient` connects with `"transport": "streamable_http"` and OwlMem's MCP address. Authentication is a `headers` field: the adapter passes these headers with every HTTP request, which is how the bearer token reaches OwlMem.

```python
import asyncio
import os

from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import create_agent

client = MultiServerMCPClient(
    {
        "owlmem": {
            "transport": "streamable_http",
            "url": "https://mcp.owlmem.com/mcp",
            "headers": {
                "Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}",
            },
        }
    }
)

async def main():
    tools = await client.get_tools()
    agent = create_agent("openai:gpt-4.1", tools)
    result = await agent.ainvoke(
        {"messages": "Search OwlMem for our API key policy, then summarise it."}
    )
    print(result["messages"][-1].content)

asyncio.run(main())
```

`get_tools()` returns OwlMem's tools as LangChain tools: `kb_find` searches documents, files and memory at once; `kb_retain` stores a fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space; `kb_inbox` lists the agent's unread notes and open tasks. The full tool list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get".

`create_agent` is the current LangChain v1 way to build an agent. Older examples use `langgraph.prebuilt.create_react_agent`; prefer `create_agent`.

## 4. Teach the agent how to use the memory

An agent with tools still needs to know when to use them. Add a short system prompt, in your own words:

```python
agent = create_agent(
    "openai:gpt-4.1",
    tools,
    system_prompt=(
        "Before you start work, search OwlMem with kb_find. "
        "When you learn something reusable — a fix, a decision, a gotcha — "
        "save it with kb_write under lessons/ or kb_retain. "
        "Never put passwords or API keys in documents or memory; use the OwlMem vault."
    ),
)
```

This mirrors the "Team memory" rules on the [docs page](https://owlmem.com/docs). The same wording works in a standing instruction file if your agent runs in a loop.

![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)

## Check that it works

Run the script. The agent should call `kb_find` with your question, and its answer should quote something from your OwlMem space — a page title, a stored fact. If your space is new, `kb_find` returns nothing; that still proves the connection works. Then ask it to save a fact with `kb_retain` and check the console: the memory should appear.

You can also confirm the tools loaded before the agent runs:

```python
tools = await client.get_tools()
print([tool.name for tool in tools])
```

The list should include `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send` and `kb_inbox`. If it is empty, the client could not connect to OwlMem — check the URL and the token.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one in the console and update the environment variable.

**The agent never calls the OwlMem tools.** Make sure the tools were actually loaded: print `tools` after `get_tools()` — it should list `kb_find`, `kb_retain` and the rest. If the list is empty, the client could not connect to OwlMem; check the URL and that the token is set. If the tools are there but the agent ignores them, the system prompt in step 4 is usually the fix: agents use tools they are told to use.

**Each tool call opens a new session.** By default, `MultiServerMCPClient` opens a new session for each tool call and closes it afterwards. For a long-running agent, hold one session open with `async with client.session("owlmem") as session:` and load the tools from that session.

**LangGraph instead of LangChain.** The same client works: after `get_tools()`, bind the tools to your model with `model.bind_tools(tools)` and add a `ToolNode(tools)` to your graph. See the LangGraph article in this folder for the memory side.

## Next steps

- [Give a LangGraph agent long-term memory shared with your coding agents](langgraph-long-term-memory-mcp.md) — how LangGraph's store and OwlMem's shared memory fit together.
- [OwlMem docs](https://owlmem.com/docs) — what each `kb_*` tool does, and the vault: end-to-end encrypted secrets, approved per use.
- [langchain-mcp-adapters reference](https://reference.langchain.com/python/langchain-mcp-adapters) — transports, headers, sessions.
