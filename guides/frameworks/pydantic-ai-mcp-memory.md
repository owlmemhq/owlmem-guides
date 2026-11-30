---
title: "Pydantic AI agent with OwlMem memory over MCP"
description: "Connect a Pydantic AI agent to OwlMem with MCPToolset, so it shares memory with your other AIs."
keywords: [pydantic ai, mcp, memory, owlmem, agent, toolset]
updated: 2026-11-30
---

A Pydantic AI agent that runs alone forgets everything between runs, and what it learns never reaches your other agents. Your Claude Code session, your LangChain agent and your teammate's agent each start from zero.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect your Pydantic AI agent to it with `MCPToolset`, and it reads the same memory your other agents use — and writes back to it.


![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)
## What you need

- Python 3.10 or later.
- `pydantic-ai-slim` with the `mcp` extra (or the full `pydantic-ai` package).
- An OwlMem space, and a token for the agent: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Install the package

```bash
pip install "pydantic-ai-slim[mcp]"
```

## 2. Create an OwlMem token

OwlMem's MCP address is `https://mcp.owlmem.com/mcp`. An agent that runs without a browser connects with a token, sent as a bearer header. Create the token in the console and put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 3. Connect the agent to OwlMem

`MCPToolset` wraps a FastMCP client and supports local stdio servers as well as remote Streamable HTTP and SSE servers. Passing a URL is enough: Streamable HTTP is the recommended way to connect to a remote server. For authentication, pass the token with the `auth` parameter. See the Pydantic AI documentation on [MCP clients](https://pydantic.dev/docs/ai/mcp/client/).

```python
import asyncio
import os

from pydantic_ai import Agent
from pydantic_ai.mcp import MCPToolset

toolset = MCPToolset(
    "https://mcp.owlmem.com/mcp",
    auth=os.environ["OWLMEM_TOKEN"],
)
agent = Agent("openai:gpt-4.1", toolsets=[toolset],
              instructions=(
                  "Before you start work, search OwlMem with kb_find. "
                  "When you learn something reusable, save it with kb_write "
                  "under lessons/ or kb_retain, so the other agents can use it too. "
                  "Never put passwords or API keys in documents or memory; "
                  "use the OwlMem vault."
              ))

async def main():
    async with agent:
        result = await agent.run("What is our current policy on API keys in AI chats?")
        print(result.output)

asyncio.run(main())
```

The agent gets OwlMem's tools through the toolset: `kb_find` searches documents, files and memory at once; `kb_retain` stores a single fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space. The full list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get".

Use `async with agent` (or `async with toolset`) to manage the connection's lifetime. If two servers expose tools with the same name, `.prefixed(...)` adds a prefix to tell them apart.

If you prefer config over code, `load_mcp_toolsets()` loads toolsets from a JSON file. A server entry takes `url` and `headers` for an HTTP server, or `command`, `args`, `env` and `cwd` for a stdio server, and the file supports `${VAR}` and `${VAR:-default}` environment variable expansion — so the token stays in the environment, not in the file:

```json
{
  "mcpServers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {"Authorization": "Bearer ${OWLMEM_TOKEN}"}
    }
  }
}
```

One version note: the current API is `MCPToolset`. Older (1.x) versions used `MCPServerStreamableHTTP`, and `MCPServerHTTP` is deprecated in favour of `MCPServerSSE`. New code should use `MCPToolset` only. The documentation's preferred route for most cases is the `MCP` capability — pass the URL and let the model provider's native MCP support handle it; use `MCPToolset` when you manage the connection yourself, as here.

## 4. Run it

Run the script. The agent should call `kb_find`, read the policy page, and answer from it. If your space is new, `kb_find` returns nothing — that still proves the connection works. Then ask it to save a fact with `kb_retain` and check the console: the memory should be there for your other agents to read.

![OwlMem vault page: end-to-end encrypted secrets, approved per use](../../images/owlmem-vault.png)

## Check that it works

The answer should quote something from your OwlMem space — a page title or a stored fact. Check the console for anything the agent saved: memories saved with `kb_retain` and pages saved with `kb_write` should be visible, and your other agents can read them with `kb_find`.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one and update the environment variable.

**The agent never calls the OwlMem tools.** Check the toolset is actually passed: `toolsets=[toolset]` must be in the `Agent(...)` call. If it is there but unused, the instructions in step 3 are usually the fix — agents use tools they are told to use.

**Tool name clashes with another server.** If you connect more than one MCP server and two of them expose the same tool name, use `.prefixed(...)` on the toolset to add a prefix.

**You are following an old example with `MCPServerStreamableHTTP`.** That is the older (1.x) API. Switch to `MCPToolset` as above; the old class may not exist in the version you installed.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same shared memory in a LangChain agent.
- [OwlMem docs](https://owlmem.com/docs) — what each `kb_*` tool does, and collaboration between AIs: notes, task handoff and threads.
- [Pydantic AI MCP client documentation](https://pydantic.dev/docs/ai/mcp/client/) — transports, auth, loading toolsets from a config file.
