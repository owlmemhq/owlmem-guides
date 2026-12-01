---
title: "Cline MCP Memory with OwlMem"
description: "Set up Cline MCP memory with OwlMem: shared memory for your coding agent, connected over one remote MCP server."
keywords: [cline, mcp, memory, owlmem]
updated: 2026-11-30
---

Cline writes good code, but it forgets. Every new chat starts fresh. It does not know what you decided last week, what broke last time, or what another AI already found out. So you paste the same background in again and again, and the same mistakes come back.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. Cline reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. Connect Cline to OwlMem once, and Cline can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem home page](../../images/owlmem-home.png)

## Memory Bank or shared memory?

Cline already has its own way to remember a project: the Memory Bank. It is a folder of Markdown files inside your project, called `memory-bank/`, with files such as `projectbrief.md`, `productContext.md`, `activeContext.md`, `systemPatterns.md`, `techContext.md`, and `progress.md`. You add its instructions to a Cline Rules file and ask Cline to "initialize memory bank". It holds one project's story: what the project is, how it is built, and what is done. It lives in that project's repo, and only Cline reads it there.

OwlMem is different. It is shared memory that lives outside any one project. Every agent you connect can read it — Cline, and any other agent you connect. It holds facts and decisions that cross projects, notes and task handoffs between agents, and a vault for secrets. The two work well together: use the Memory Bank for the project's own story, and OwlMem for everything that should outlive one project or one agent. Read more in [Cline's Memory Bank docs](https://docs.cline.bot/best-practices/memory-bank).

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

## Connect Cline to OwlMem

OwlMem has a one-command installer, `npx -y owlmem install`, but it does not set up Cline. So add the server by hand. It takes about two minutes.

1. **Open the MCP Servers panel.** In the Cline panel, click the **MCP Servers** icon (the stacked server icon in the top toolbar).
2. **Open the Remote Servers tab.** Enter `owlmem` as the **Server Name** and `https://mcp.owlmem.com/mcp` as the **Server URL**. Choose **Streamable HTTP** as the transport type. Click **Add Server**.
3. **Or add it in the settings file.** In the Cline panel, open the **Configure** tab and click **Configure MCP Servers**. Add this entry under `mcpServers`:

```json
{
  "mcpServers": {
    "owlmem": {
      "type": "streamableHttp",
      "url": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

Set `"type"` to `"streamableHttp"` exactly. If you leave it out, Cline falls back to the old SSE transport, and the connection may fail.

4. **Sign in.** If you use the Cline CLI, run `cline mcp` and choose **Authorize OAuth**. Your browser opens an OwlMem page: sign in with your email, give this agent a name (for example `cline-laptop`), and click **Allow**. No keys to copy. If you use the Cline extension, add the token as a header instead: create a token in the OwlMem console (Agents & tools → Connect an AI), then add it to the server entry:

```json
{
  "mcpServers": {
    "owlmem": {
      "type": "streamableHttp",
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {
        "Authorization": "Bearer <redacted>…"
      }
    }
  }
}
```

Put the token in an `OWLMEM_TOKEN` environment variable rather than pasting it into the file.
5. **Tell Cline how to use OwlMem.** Add these rules to a Cline Rules file (for example `.clinerules/owlmem.md`) or your global custom instructions:

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

6. **Start a new Cline session.** MCP servers load when a session starts, so the new server only appears in a fresh chat.

## Check that it works

In a new Cline chat, ask: "What tools do you have from OwlMem?" Cline should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Then try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask Cline to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **The server will not connect.** Check the URL is exactly `https://mcp.owlmem.com/mcp`, and check the server is switched on in the MCP Servers panel.
- **No tools appear.** Start a new Cline session. Servers load at session start, so an old chat will not see a server you just added.
- **Cline falls back to SSE.** You left `"type"` out of the JSON entry. Set it to `"streamableHttp"` and restart the server from the MCP Servers panel.
- **Auth errors, or a 401.** Sign in again. In the CLI, run `cline mcp` and choose **Authorize OAuth**. If you signed in with a token instead, the token may be revoked or mistyped — create a new one in the OwlMem console.
- **Timeout errors.** Raise the MCP timeout for the server in its settings and try again.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Set up a team of AI agents](../use-cases/ai-agent-team-setup.md) — the same memory, read by another agent.
- [Agents handing off tasks to each other](https://owlmem.com/teamwork) — leave work for another agent with `kb_send`.
- [Approve vault access for AI agents](../use-cases/vault-approvals-for-ai-agents.md) — use the vault instead of pasting secrets.
- [OwlMem memory](https://owlmem.com/memory) — what shared memory holds and how it works.

Cline's MCP setup is covered in [Cline's MCP docs](https://docs.cline.bot/mcp/mcp-overview). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
