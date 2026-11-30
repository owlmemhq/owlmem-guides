---
title: "Give an OpenAI Agents SDK agent OwlMem as a remote MCP server"
description: "Connect the OpenAI Agents SDK to OwlMem over Streamable HTTP so your agent remembers across runs."
keywords: [openai agents sdk, mcp, memory, owlmem, python, typescript]
updated: 2026-11-30
---

# Give an OpenAI Agents SDK agent OwlMem as a remote MCP server

An agent built with the OpenAI Agents SDK starts every run blank. It has the tools you give it and the instructions you write — and nothing it learned last time. Give it a database and it still forgets, because the memory is not wired into the agent itself.

[OwlMem](https://owlmem.com) is a shared knowledge base and memory for AI agents, reached over MCP (Model Context Protocol). Point the Agents SDK at OwlMem as a remote MCP server and your agent can search what your other AIs saved, store what it learns, and pick up next time where it stopped.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## How the SDK connects to MCP

The Agents SDK supports three kinds of MCP servers:

- **Streamable HTTP MCP servers** — your code connects to a server over HTTP, local or remote. This is the one to use for OwlMem.
- **Hosted MCP server tools** — you hand a public server to OpenAI's Responses API, and OpenAI calls it for the model.
- **Stdio MCP servers** — your code starts a local server process.

The SDK also has an `MCPServerSse` class for the older Server-Sent Events transport, but SSE has been deprecated by the MCP project. Prefer Streamable HTTP for new integrations.

OwlMem speaks Streamable HTTP at `https://mcp.owlmem.com/mcp` and signs in with OAuth. For a script or an agent process that cannot do the browser sign-in, use a token instead: create one in the console under **Agents & tools → Connect an AI**, and send it as a bearer token. Tokens start with `om_`. Keep the token in an environment variable, never in the code.

## 1. Python: connect with MCPServerStreamableHttp

Install the SDK:

```bash
pip install openai-agents
```

Then hand the server to your agent:

```python
import asyncio
import os
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp


async def main() -> None:
    async with MCPServerStreamableHttp(
        name="owlmem",
        params={
            "url": "https://mcp.owlmem.com/mcp",
            "headers": {"Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}"},
        },
    ) as server:
        agent = Agent(
            name="Assistant",
            instructions=(
                "Search OwlMem with kb_find before answering, "
                "and save reusable facts with kb_retain."
            ),
            mcp_servers=[server],
        )
        result = await Runner.run(
            agent, "What did we decide about the new pricing page?"
        )
        print(result.final_output)


asyncio.run(main())
```

`MCPServerStreamableHttp` takes the URL and the headers inside `params`, and it is an async context manager: the connection opens on entry and closes on exit. The Python SDK has no built-in OAuth flow — the [Python MCP guide](https://openai.github.io/openai-agents-python/mcp/) shows header authentication only — so the `Authorization` header is how you authenticate. You can tune the tools the model sees with `tool_filter`, cache the tool list with `cache_tools_list`, and require approval for sensitive calls with `require_approval`.

## 2. TypeScript: the same server, the same memory

Install the SDK:

```bash
npm install @openai/agents
```

Then connect:

```typescript
import { Agent, run, MCPServerStreamableHttp } from '@openai/agents';

const owlmem = new MCPServerStreamableHttp({
  name: 'owlmem',
  url: 'https://mcp.owlmem.com/mcp',
  requestInit: { headers: { Authorization: `Bearer ${process.env.OWLMEM_TOKEN}` } },
});
await owlmem.connect();

const agent = new Agent({
  name: 'Assistant',
  instructions:
    'Search OwlMem with kb_find before answering, and save reusable facts with kb_retain.',
  mcpServers: [owlmem],
});

const result = await run(agent, 'What did we decide about the new pricing page?');
console.log(result.finalOutput);
await owlmem.close();
```

The TypeScript class takes the URL in `url` and the headers in `requestInit`, the `fetch` options for every request. `connect()` opens the session and `close()` ends it. For per-user OAuth instead of a shared token, the SDK supports an `authProvider` option — see the [TypeScript MCP guide](https://openai.github.io/openai-agents-js/guides/mcp/).

## 3. Or let the Responses API call it for you

If your agent runs through the Responses API rather than in your own process, use a hosted MCP tool instead of a local connection. In Python that is `HostedMCPTool`; in TypeScript, `hostedMcpTool`. You give it the server URL and an access token — the `om_` token from the console — and OpenAI calls the server on the model's behalf. This only works for publicly reachable servers — OwlMem qualifies. The trade-off is control: with a local `MCPServerStreamableHttp` you manage the connection, filters, and approvals in your own code; with a hosted tool, the API does.

## Check that it works

1. Before handing the server to an agent, list its tools to confirm the handshake: in Python, `await server.list_tools()` inside the `async with` block should return OwlMem's tools — `kb_find`, `kb_read`, `kb_write`, `kb_recall`, `kb_retain`, and the rest.
2. Run the script. The agent should call `kb_find` and answer from the shared memory, not from its instructions alone.
3. Ask it to save something — "Save in OwlMem that this project uses weekly releases" — then run the script again in a new process and ask what it remembers. A new process with no memory of its own should still answer, because the memory lives in OwlMem.

![OwlMem docs page](../../images/owlmem-docs.png)

## Troubleshooting

- **"401 Unauthorized".** The token was revoked or mistyped. Tokens start with `om_`. Create a new one in the console under **Agents & tools → Connect an AI** and update your environment variable.
- **The connection fails.** Check the URL is exactly `https://mcp.owlmem.com/mcp` and that `OWLMEM_TOKEN` is set in the process environment. A token in the code instead of the environment is a leak waiting to happen — keep it out.
- **The agent never calls the tools.** Check the server connected first with `list_tools()`. If the list comes back empty, the handshake failed — recheck the URL and the header. If the tools are there but the agent ignores them, say it in the instructions: "Search OwlMem with kb_find before answering."
- **You used SSE.** Do not use `MCPServerSse` for new integrations — the transport is deprecated. Use `MCPServerStreamableHttp`.
- **The model calls a write tool you did not want it to.** Use `tool_filter` (Python) or `toolFilter` (TypeScript) to hide write tools from an agent that should only read, or set `require_approval` so writes pause for a human.

## Next steps

- [Give Codex CLI a memory that lasts between sessions](codex-cli-mcp-memory.md) — the same memory, for a coding agent in the terminal.
- [AGENTS.md vs a shared memory](agents-md-vs-shared-memory.md) — what belongs in the repo file and what belongs in OwlMem.
- [OpenAI Agents SDK MCP guide (Python)](https://openai.github.io/openai-agents-python/mcp/) — the official guide this article follows.
- [OpenAI Agents SDK MCP guide (TypeScript)](https://openai.github.io/openai-agents-js/guides/mcp/) — the same guide for TypeScript.
