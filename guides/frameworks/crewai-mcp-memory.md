---
title: "CrewAI crew reading and writing OwlMem memory over MCP"
description: "Connect a CrewAI crew to OwlMem as an MCP server, so its agents share memory with your other AIs."
keywords: [crewai, mcp, memory, owlmem, crew, agent]
updated: 2026-11-30
---

A CrewAI crew is good at dividing work: a researcher, a writer, a reviewer, each with a role. But the crew's memory is its own. When the crew finishes, what it learned stays inside the run. Your Claude Code session, your LangChain agent and your teammate's agent start from zero again.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory and an end-to-end encrypted vault that every agent in your space uses over MCP. Connect your crew to it as an MCP server, and the crew's agents read the same memory your other agents use — and write back to it, so the next agent starts where the crew stopped.

## What you need

- Python 3.10 or later, and CrewAI installed.
- The `mcp` library (CrewAI's MCP integration requires it).
- An OwlMem space, and a token for the crew: create it in the console under **Agents & tools → Connect an AI**. Keep it secret — it starts with `om_`.

## 1. Create an OwlMem token

OwlMem's server is remote: `https://mcp.owlmem.com/mcp`. A crew that runs without a browser connects with a token, sent as a bearer header. Create the token in the console and put it in an environment variable:

```bash
export OWLMEM_TOKEN="om_..."
```

The token does not expire; revoke it in the console when you no longer need it. This is the token route documented at [owlmem.com/docs](https://owlmem.com/docs).

## 2. Attach OwlMem to an agent

CrewAI's documented way to add an MCP server to an agent is the `mcps` field, with `MCPServerHTTP` for a remote server. `streamable` defaults to `True`, so this is a Streamable HTTP connection. See the CrewAI documentation on [MCP servers as tools](https://docs.crewai.com/v1.15.40/en/mcp/overview).

```python
import os

from crewai import Agent
from crewai.mcp import MCPServerHTTP

analyst = Agent(
    role="Research Analyst",
    goal="Answer questions from the team's shared memory",
    backstory="You are the crew's researcher. You check OwlMem before you start, and you save what you learn there.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.owlmem.com/mcp",
            headers={"Authorization": f"Bearer {os.environ['OWLMEM_TOKEN']}"},
        )
    ],
)
```

Authentication is through `headers` — the documented way for this server type. CrewAI's documentation does not describe an OAuth flow for MCP servers, so use the bearer token.

If you need several MCP servers at once, or you want to manage the connection yourself, CrewAI also documents `MCPServerAdapter` from `crewai-tools`, which takes a list of server parameter dictionaries and aggregates their tools:

```python
from crewai_tools import MCPServerAdapter

server_params_list = [
    {"url": "https://mcp.owlmem.com/mcp", "transport": "streamable-http"},
]
with MCPServerAdapter(server_params_list) as tools:
    analyst = Agent(role="Research Analyst", goal="...", backstory="...",
                    tools=tools)
```

The documented server-parameter format for the adapter shows `url` and `transport` only, so for a token-protected server like OwlMem, prefer the `mcps` + `MCPServerHTTP` route above, which documents `headers`. Note the adapter only integrates MCP tools — prompts and resources are not directly integrated — and tool names get a server prefix to avoid clashes.

## 3. Give the crew a memory habit

A crew that can call `kb_find` still needs to be told to do it. Put it in the agent's backstory or the task description, in your own words:

> Before you start, search OwlMem with kb_find for anything the team already knows. When you learn something reusable — a decision, a fix, a gotcha — save it with kb_write under lessons/ or kb_retain. Never put passwords or API keys in documents or memory; use the OwlMem vault.

OwlMem's tools are the ones the agent will see: `kb_find` searches documents, files and memory at once; `kb_retain` stores a single fact; `kb_write` creates or updates a knowledge-base page; `kb_send` leaves a note or hands a task to another agent in the space. The full list is on the [docs page](https://owlmem.com/docs) under "Tools your AIs get".

## 4. Run the crew

```python
from crewai import Crew, Task

task = Task(
    description="What is our current policy on API keys in AI chats? Summarise it from OwlMem.",
    expected_output="A short summary, quoting the policy page.",
    agent=analyst,
)

crew = Crew(agents=[analyst], tasks=[task])
result = crew.kickoff()
print(result)
```

The agent should call `kb_find`, read the policy, and answer from it. If your space is new, `kb_find` returns nothing — that still proves the connection works. Ask the crew to save a fact with `kb_retain` afterwards, and check the console: the memory should be there for your other agents to read.

## Check that it works

Run the crew. The output should quote something from your OwlMem space — a page title or a stored fact. Then check the console for anything the crew saved: memories saved with `kb_retain` and pages saved with `kb_write` should be visible, and your other agents can read them with `kb_find`.

## Troubleshooting

**`401 Unauthorized`.** The token was revoked or mistyped. Tokens start with `om_`. Create a fresh one and update the environment variable.

**The agent never calls the OwlMem tools.** First check the tools are actually attached: a failed connection is only logged as a warning and the agent carries on with the tools it already has. Check your logs for a connection warning. The connection timeout is 30 seconds by default. If the tools are attached but unused, the backstory in step 3 is usually the fix.

**The import `from crewai.mcp import MCPServerHTTP` fails.** The class name and parameters come from CrewAI's documentation, but the import line itself was not shown in the documentation page I checked. If your CrewAI version lays it out differently, check the installed package (`python -c "import crewai.mcp"`) and the version's documentation, and use the import path your version provides.

**The crew saves nothing to OwlMem.** That is a prompt problem, not a code problem. The backstory above tells the agent which memory is shared; without that line, the agent has no reason to write back.

## Next steps

- [Give a LangChain agent OwlMem memory with langchain-mcp-adapters](langchain-mcp-adapters-owlmem.md) — the same shared memory in a LangChain agent.
- [OwlMem docs: tools your AIs get](https://owlmem.com/docs) — what each `kb_*` tool does.
- [OwlMem docs: collaboration between AIs](https://owlmem.com/docs) — notes, task handoff and threads between agents.
- [CrewAI MCP documentation](https://docs.crewai.com/v1.15.40/en/mcp/overview) — multiple servers, tool filters, timeouts.
