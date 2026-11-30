---
title: "LangGraph agent with long-term memory shared with your coding agents"
description: "Combine LangGraph's store with OwlMem over MCP, so a LangGraph agent remembers across threads and shares it with other AIs."
keywords: [langgraph, long-term memory, store, mcp, memory, owlmem, agent]
updated: 2026-11-30
---

A LangGraph agent has two kinds of memory problems. Inside one conversation it remembers everything; start a new thread and it remembers nothing. And whatever it does remember lives in its own store — your Claude Code session, your Cursor agent and your teammate's agent cannot see it at all.

LangGraph's store solves the first problem: it persists information across threads. [OwlMem](https://owlmem.com) solves the second: one shared memory and knowledge base that every agent in your space uses over MCP. This guide wires both into the same agent, and is honest about where each one ends: LangGraph's store is local long-term memory; OwlMem is memory shared across AIs. The agent uses both — they do not replace each other.

## What you need

- Python 3.10 or later.
- `langgraph`, `langchain-mcp-adapters` and `langchain` installed.
- An OwlMem space, and a token for the agent: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Install the packages

```bash
pip install langgraph langchain-mcp-adapters langchain langchain-openai
```

## 2. Set up the two memories

**LangGraph store (local long-term memory).** A store saves data as JSON documents, organised by namespace and key, and any thread can read them. A checkpointer is different: it saves the full graph state for one thread only. For development, the built-in in-memory store is enough; in production use a Postgres store or another documented backend (Redis, MongoDB). See the [LangGraph stores documentation](https://docs.langchain.com/oss/python/langgraph/stores) and the [long-term memory guide](https://docs.langchain.com/oss/python/langchain/long-term-memory).

**OwlMem (shared memory).** OwlMem's server is remote: `https://mcp.owlmem.com/mcp`. A script that runs without a browser connects with a token, sent as a bearer header. Create the token in the console and put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 3. Build the agent with both

The adapter turns OwlMem's MCP tools into LangChain tools. The store is passed to `create_agent` separately. Tools read and write the store through `runtime.store`; OwlMem's tools (`kb_find`, `kb_retain`, `kb_write`) are ordinary tools the agent calls.

```python
import asyncio
import os

from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.store.memory import InMemoryStore

client = MultiServerMCPClient(
    {
        "owlmem": {
            "transport": "http",
            "url": "https://mcp.owlmem.com/mcp",
            "headers": {
                "Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}",
            },
        }
    }
)

async def main():
    tools = await client.get_tools()
    store = InMemoryStore()
    agent = create_agent(
        "openai:gpt-4.1",
        tools,
        store=store,
        system_prompt=(
            "Before you start work, search OwlMem with kb_find. "
            "Save reusable facts to OwlMem with kb_retain or kb_write, "
            "so the other agents in the space can use them too. "
            "Use your store for things that belong to this agent's own long-term memory. "
            "Never put passwords or API keys in documents or memory; use the OwlMem vault."
        ),
    )
    result = await agent.ainvoke(
        {"messages": "What do we know about the checkout bug?"}
    )
    print(result["messages"][-1].content)

asyncio.run(main())
```

Two details from the official docs matter here. First, the transport is `"transport": "http"` in the current [langchain-mcp-adapters reference](https://reference.langchain.com/python/langchain-mcp-adapters); older examples write `"streamable_http"` for the same transport. Second, `create_agent(model, tools, store=store)` is the documented way to add long-term memory to an agent; in a `StateGraph` the equivalent is `compile(checkpointer=..., store=...)`, with nodes reading the store through the injected `Runtime` object.

The agent now has two places to remember. When it searches OwlMem, it reads what your coding agents wrote — decisions, lessons, the repository map. When it saves to OwlMem, your Claude Code session can read it back with the same `kb_find`. The store keeps the agent's own cross-thread memory: user preferences, facts that belong to this agent's work.

One thing to be clear about: the store only holds what something puts there. OwlMem's tools do not write to it. Your own code can, with a namespace tuple and a key:

```python
store.put(("user-1", "memories"), "checkout-preference", {"notes": "prefers email receipts"})
results = store.search(("user-1", "memories"))
```

Tools you write yourself can read and write the store too, through `runtime.store` — that is the documented path in the [long-term memory guide](https://docs.langchain.com/oss/python/langchain/long-term-memory). And remember the store is not a checkpointer: the store keeps facts across threads; the checkpointer (passed to `compile`) keeps the full graph state of one thread. For a persistent store in production, use a Postgres store or another documented backend — `InMemoryStore` is lost when the process stops.

## 4. Decide what goes where

A simple rule that keeps the two from fighting:

- **OwlMem** — anything another agent should be able to find: decisions, fixes, gotchas, project notes, task handoffs. Search it first with `kb_find`; save with `kb_write` under `lessons/` or `projects/<name>/`, or `kb_retain` for single facts.
- **Store** — memory that is private to this agent's job: per-user preferences, accumulated context for this workflow, keys under a namespace like `(<user_id>, "memories")`.

Do not claim the MCP server is a store backend. LangGraph's official documentation does not describe any way to plug an MCP server in as a store. The honest description is the one above: the agent calls OwlMem's tools, and it also has a store.

## Check that it works

Run the script and ask a question about shared knowledge — the answer should quote something from OwlMem. Then ask the agent to save a fact with `kb_retain` and check the console: it should be visible there, and your other agents can read it with `kb_find`. For the store, run `store.search(("user-1", "memories"))` after the `put` above: it should return the entry you stored, from any thread.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one and update the environment variable.

**The agent has no memory between threads.** You passed a `thread_id` in the config but no `store` to `create_agent`, or you created a new store on every run. Create the store once and pass it in; in production, use a persistent store backend (Postgres, Redis, MongoDB) instead of `InMemoryStore`, which is lost when the process stops.

**The agent never touches OwlMem.** Print the tools after `get_tools()` — the list should include `kb_find`, `kb_retain`, `kb_write`, `kb_send`. If it is empty, check the URL and the token. If the tools are there, the system prompt in step 3 is usually the fix.

**The agent saves everything to the store and nothing to OwlMem.** That is a prompt problem, not a code problem. The system prompt above tells it which memory is shared; without that line, the agent has no reason to prefer OwlMem.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same connection in a plain LangChain agent.
- [LangGraph stores documentation](https://docs.langchain.com/oss/python/langgraph/stores) — namespaces, semantic search, production backends.
- [OwlMem docs: tools your AIs get](https://owlmem.com/docs) — what each `kb_*` tool does.
- [OwlMem docs: collaboration between AIs](https://owlmem.com/docs) — notes, task handoff and threads between agents.
