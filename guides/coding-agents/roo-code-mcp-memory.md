---
title: "Roo Code MCP Memory with OwlMem"
description: "Set up Roo Code MCP memory with OwlMem: give Roo Code shared memory that lasts across sessions and tools."
keywords: [roo-code, mcp, memory, owlmem]
updated: 2026-11-30
---

Roo Code is a strong coding agent, but each chat starts with a blank slate. It does not remember what you decided, what failed last time, or what another AI already learned. You retype the same context, and the same errors return.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. Roo Code reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. Connect Roo Code to OwlMem once, and it can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

One thing to know up front: Roo Code's docs do not describe a browser sign-in step for MCP servers. So for OwlMem, you connect with a token instead of a browser sign-in. Roo Code only documents the `${env:VAR}` placeholder in the arguments of a local (stdio) server, not in request headers — so the token travels through the `mcp-remote` bridge, which runs the remote OwlMem server as a local command. The token comes from the OwlMem console, and you keep it in an environment variable so it never lands in a file you share. Roo Code also supports a native streamable-http connection with headers, so you can connect directly to the OwlMem server without the mcp-remote bridge if you prefer.

## Connect Roo Code to OwlMem

1. **Create an OwlMem token.** Open the OwlMem console at [owlmem.com/app](https://owlmem.com/app), go to **Agents & tools → Connect an AI**, and create a token. It starts with `om_`. Copy it somewhere safe. Never paste it into a chat.
2. **Put the token in an environment variable.** Set `OWLMEM_TOKEN` in your shell or system settings, with the token as its value. Roo Code can read environment variables in its config, so the secret stays out of the file.
3. **Open Roo Code's MCP settings.** In the Roo Code pane, click the MCP icon in the top navigation, scroll down, and click **Edit Global MCP** to open `mcp_settings.json` (for every workspace), or **Edit Project MCP** to open `.roo/mcp.json` in your project root. A project file is shared with your team through git, and it wins over the global file when both name the same server.
4. **Add OwlMem through the mcp-remote bridge.** Add this entry under `mcpServers`:

```json
{
  "mcpServers": {
    "owlmem": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.owlmem.com/mcp", "--header", "Authorization: Bearer ${env:OWLMEM_TOKEN}"],
      "env": { "OWLMEM_TOKEN": "om_…" },
      "disabled": false
    }
  }
}
```

This runs OwlMem as a local (stdio) server: `mcp-remote` connects to the remote OwlMem server and passes your token in the header. The `${env:OWLMEM_TOKEN}` text in `args` is replaced with the value of your environment variable when the server starts. Put your real token in place of `om_…`, or set `OWLMEM_TOKEN` in your shell (step 2) and remove the `env` line so the secret never lands in the file. Never put the literal token in `.roo/mcp.json` — that file is shared with your team through git.

5. **Switch the server on.** In the MCP settings view, make sure **Enable MCP Servers** is checked, and that the `owlmem` server is switched on.
6. **Tell Roo Code how to use OwlMem.** Add these rules to Roo Code's custom instructions:

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

7. **Start a new session.** MCP servers load when a session starts, so the new server only appears in a fresh chat.

![OwlMem docs page](../../images/owlmem-docs.png)

## Check that it works

In a new Roo Code chat, ask: "What tools do you have from OwlMem?" Roo Code should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Then try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask Roo Code to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **The server fails to start.** Check Node.js is installed (`mcp-remote` runs through `npx`), and check the `OWLMEM_TOKEN` variable is set (step 2).
- **Server not responding.** Check your network connection, and check the server is switched on in the MCP panel.
- **Permission errors, or a 401.** Check the token. The `OWLMEM_TOKEN` variable must exist in the environment Roo Code runs in, and the token must be current. A revoked or mistyped token fails. Create a new one in the console if you are unsure.
- **A tool is not available.** Confirm the server actually provides that tool, and that you have not switched the tool off in the server's settings.
- **Slow responses.** Raise the network timeout for the `owlmem` server. The default is 60 seconds, and it can go up to 3600 seconds.
- **No tools appear.** Start a new session. Servers load at session start.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Set up a team of AI agents](../use-cases/ai-agent-team-setup.md) — how the same memory works in other agents.
- [Agents handing off tasks to each other](https://owlmem.com/teamwork) — leave work for another agent with `kb_send`.
- [Approve vault access for AI agents](../use-cases/vault-approvals-for-ai-agents.md) — use the vault instead of pasting secrets.
- [OwlMem memory](https://owlmem.com/memory) — what shared memory holds and how it works.

Roo Code's MCP setup is covered in [Roo Code's MCP docs](https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
