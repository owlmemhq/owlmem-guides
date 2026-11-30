---
title: "Microsoft Agent Framework agent with OwlMem memory over MCP"
description: "Connect a Microsoft Agent Framework agent to OwlMem as a remote MCP server, so it shares memory with your other AIs."
keywords: [microsoft agent framework, mcp, memory, owlmem, agent]
updated: 2026-11-30
---

A Microsoft Agent Framework agent that runs alone forgets everything between runs, and what it learns never reaches your other agents. Your Claude Code session, your LangChain agent and your teammate's agent each start from zero.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect your Agent Framework agent to it with `MCPStreamableHTTPTool`, and it reads the same memory your other agents use — and writes back to it.

One note before you start: this guide is for Microsoft Agent Framework, not AutoGen. AutoGen is archived and no longer maintained; Microsoft tells new users to start with Agent Framework instead, and offers a [migration guide from AutoGen](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/). If you have an old AutoGen setup, migrate it first — the article below is the replacement.


![owlmem.com home page: shared memory and teamwork for AI agents](../../images/owlmem-home.png)
## What you need

- Python 3.10 or later.
- `agent_framework` and `mcp` installed (`mcp>=2.2.0,<3` is needed for the MCP tools).
- An OwlMem space, and a token for the agent: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Install the packages

```bash
pip install agent_framework "mcp>=2.2.0,<3"
```

## 2. Create an OwlMem token

OwlMem's MCP address is `https://mcp.owlmem.com/mcp`. An agent that runs without a browser connects with a token, sent as a bearer header. Create the token in the console and put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 3. Connect the agent to OwlMem

`MCPStreamableHTTPTool` connects to a remote MCP server over Streamable HTTP. For a server that needs a token, pass the bearer token as a static header — the framework documents `static_headers` for fixed credentials (or `header_provider` if you need a fresh value on every run). See the Microsoft Learn page on [using MCP tools](https://learn.microsoft.com/en-us/agent-framework/agents/tools/local-mcp-tools).

```python
import asyncio
import os

from agent_framework import Agent, MCPStreamableHTTPTool
from agent_framework.openai import OpenAIChatClient

async def main():
    async with (
        MCPStreamableHTTPTool(
            name="owlmem",
            url="https://mcp.owlmem.com/mcp",
            static_headers={
                "Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}",
            },
        ) as mcp_server,
        Agent(
            client=OpenAIChatClient(),
            name="DocsAgent",
            instructions=(
                "Before you start work, search OwlMem with kb_find. "
                "When you learn something reusable, save it with kb_write "
                "under lessons/ or kb_retain, so the other agents can use it too. "
                "Never put passwords or API keys in documents or memory; "
                "use the OwlMem vault."
            ),
        ) as agent,
    ):
        result = await agent.run(
            "What is our current policy on API keys in AI chats?",
            tools=mcp_server,
        )
        print(result)

asyncio.run(main())
```

The agent gets OwlMem's tools through the `tools=` argument: `kb_find` searches documents, files and memory at once; `kb_retain` stores a single fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space. The full list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get". The default request timeout is 30 seconds.

If the token must change between runs — for example one token per user — use `header_provider` instead of `static_headers`: it is a function the framework calls on every run to get fresh headers. The static form above is right when the token is fixed. You can also pass a custom `httpx.AsyncClient` with `http_client=` if the server needs cookies or other client-level settings.

## 4. Run it

Run the script. The agent should call `kb_find`, read the policy page, and answer from it. If your space is new, `kb_find` returns nothing — that still proves the connection works. Then ask it to save a fact with `kb_retain` and check the console: the memory should be there for your other agents to read.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Check that it works

The answer should quote something from your OwlMem space — a page title or a stored fact. Check the console for anything the agent saved: memories saved with `kb_retain` and pages saved with `kb_write` should be visible, and your other agents can read them with `kb_find`.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one and update the environment variable.

**The agent never calls the OwlMem tools.** Check the tool is actually passed: `tools=mcp_server` must be in the `agent.run()` call, not only in the agent's construction. If the tools are passed but unused, the instructions in step 3 are usually the fix — agents use tools they are told to use.

**Connection times out.** The default request timeout is 30 seconds. Check the URL is exactly `https://mcp.owlmem.com/mcp` and the token is set; a wrong URL or a missing token is the usual cause.

**You are migrating from AutoGen.** The old AutoGen MCP classes (`McpWorkbench`, `StreamableHttpServerParams`) belong to an archived project and are not maintained. Move the connection to `MCPStreamableHTTPTool` as above, and follow the [migration guide from AutoGen](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/) for the rest of the agent.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same shared memory in a LangChain agent.
- [OwlMem docs](https://owlmem.com/docs) — what each `kb_*` tool does, and collaboration between AIs: notes, task handoff and threads.
- [Microsoft Learn: using MCP tools](https://learn.microsoft.com/en-us/agent-framework/agents/tools/local-mcp-tools) — stdio servers, header providers, custom HTTP clients.
