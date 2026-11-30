---
title: "Claude Agent SDK agent with OwlMem as a remote MCP server"
description: "Give a Claude Agent SDK agent OwlMem memory over MCP, so it shares notes and tasks with your other AIs."
keywords: [claude agent sdk, mcp, memory, owlmem, agent]
updated: 2026-11-30
---

A Claude Agent SDK agent that runs alone forgets everything between runs, and what it learns never reaches your other agents. Your Claude Code session, your LangChain agent and your teammate's agent each start from zero.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect your Agent SDK agent to it as a remote MCP server, and it reads the same memory your other agents use — and writes back to it.


![OwlMem docs page: connecting your AIs](../../images/owlmem-docs.png)
## What you need

- The Claude Agent SDK for TypeScript (`@anthropic-ai/claude-agent-sdk`) or Python (`claude_agent_sdk`).
- An OwlMem space, and a token for the agent: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Create an OwlMem token

OwlMem's MCP address is `https://mcp.owlmem.com/mcp`. An agent that runs without a browser connects with a token, sent as a bearer header. Create the token in the console and put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 2. Connect the agent to OwlMem

Pass the server in `options.mcpServers` (TypeScript) or `ClaudeAgentOptions(mcp_servers=...)` (Python). A remote server uses `"type": "http"` for the Streamable HTTP transport, with the URL and a `headers` field for the bearer token. In `.mcp.json` and other JSON config files, `"streamable-http"` is accepted as an alias for `"http"`, but the SDK's config type declares only `"http"`, so use `"http"` in code. See the [Claude Agent SDK MCP documentation](https://code.claude.com/docs/en/agent-sdk/mcp).

TypeScript:

```ts
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Search my OwlMem memory for the API key policy.",
  options: {
    mcpServers: {
      owlmem: {
        type: "http",
        url: "https://mcp.owlmem.com/mcp",
        headers: {
          Authorization: `Bearer ${process.env.OWLMEM_TOKEN}`
        }
      }
    },
    allowedTools: ["mcp__owlmem__*"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

Python:

```python
import asyncio
import os
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "owlmem": {
                "type": "http",
                "url": "https://mcp.owlmem.com/mcp",
                "headers": {"Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}"},
            }
        },
        allowed_tools=["mcp__owlmem__*"],
    )

    async for message in query(
        prompt="Search my OwlMem memory for the API key policy.",
        options=options,
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)

asyncio.run(main())
```

Two details matter. First, **tools must be explicitly allowed**: without `allowedTools`, Claude can see the tools but cannot call them. OwlMem's tools are named `mcp__<server-name>__<tool-name>` — the server key `owlmem` makes `kb_find` into `mcp__owlmem__kb_find` — so `mcp__owlmem__*` allows all of them. Second, the SDK does not run an interactive OAuth flow: if a server returns an authorisation challenge and no token is available, its status is `needs-auth` or `failed`. That is why the token goes in `headers` here; if you prefer OAuth, complete the flow in your own app first and put the access token in `headers`, or sign in once in an interactive Claude Code session on the same machine.

The agent gets OwlMem's tools through the connection: `kb_find` searches documents, files and memory at once; `kb_retain` stores a single fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space. The full list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get".

## 3. Teach the agent how to use the memory

An agent with tools still needs to be told when to use them. Put it in the prompt or in the agent's instructions, in your own words:

> Before you start work, search OwlMem with kb_find. When you learn something reusable — a fix, a decision, a gotcha — save it with kb_write under lessons/ or kb_retain. Never put passwords or API keys in documents or memory; use the OwlMem vault.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Check that it works

Run the script. The agent should call `mcp__owlmem__kb_find` and answer from your OwlMem space. You can check the server's status in the system `init` message (`message.mcp_servers` in TypeScript, `message.data.get("mcp_servers")` in Python): each server reports `pending`, `connected`, `failed`, `needs-auth` or `disabled`. Then ask the agent to save a fact with `kb_retain` and check the console: the memory should be there for your other agents to read.

## Troubleshooting

**Server status `needs-auth` or `failed`.** The SDK cannot sign you in. Make sure the `headers` field carries a valid token (`Authorization: Bearer om_...`), and that the token has not been revoked in the console.

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one and update the environment variable.

**The agent sees the tools but never calls them.** You forgot `allowedTools` (TypeScript) or `allowed_tools` (Python). Without it, Claude can list the tools but cannot call them. Add `"mcp__owlmem__*"` as in step 2.

**Connection times out.** The default connect timeout is 30 seconds (`MCP_TIMEOUT`). Check the URL is exactly `https://mcp.owlmem.com/mcp` and the token is set.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same shared memory in a LangChain agent.
- [OwlMem docs](https://owlmem.com/docs) — what each `kb_*` tool does, and collaboration between AIs: notes, task handoff and threads.
- [Claude Agent SDK MCP documentation](https://code.claude.com/docs/en/agent-sdk/mcp) — server types, `.mcp.json`, status checks.
