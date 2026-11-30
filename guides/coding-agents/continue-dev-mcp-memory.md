---
title: "Continue MCP Memory with OwlMem"
description: "Set up Continue MCP memory with OwlMem: shared memory for Continue, over one remote MCP server."
keywords: [continue, mcp, memory, owlmem]
updated: 2026-11-30
---

Continue helps you write and change code in your editor. But it has no memory of its own. Each chat starts fresh. It does not know the decisions behind the code, what broke last time, or what another AI already learned. You end up repeating the same background, and the same mistakes return.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. Continue reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. Connect Continue to OwlMem once, and it can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

One thing to know up front: Continue's docs do not describe a browser sign-in step for MCP servers. So for OwlMem, you connect with a token instead of a browser sign-in. The token comes from the OwlMem console.

## Connect Continue to OwlMem

1. **Create an OwlMem token.** Open the OwlMem console at [owlmem.com/app](https://owlmem.com/app), go to **Agents & tools → Connect an AI**, and create a token. It starts with `om_`. Copy it somewhere safe. Never paste it into a chat.
2. **Add OwlMem as a remote MCP server.** Create a folder called `.continue/mcpServers` at the top level of your workspace, and add a file called `owlmem.yaml` to it with these contents:

```yaml
name: OwlMem MCP Server
version: 0.0.1
schema: v1
mcpServers:
  - name: owlmem
    type: streamable-http
    url: https://mcp.owlmem.com/mcp
    requestOptions:
      headers:
        Authorization: "Bearer ${{ secrets.OWLMEM_TOKEN }}"
```

A standalone file in `.continue/mcpServers/` needs the `name`, `version`, and `schema` lines at the top. The `${{ secrets.OWLMEM_TOKEN }}` text reads the token from Continue's stored secrets, so the secret stays out of the file. If you would rather keep the server for every project, add the same `mcpServers` entry to `~/.continue/config.yaml` instead.
3. **Switch Continue to agent mode.** MCP servers only work in agent mode. Find the mode switch in the Continue panel and choose **agent**.
4. **Tell Continue how to use OwlMem.** Add these rules to a file in `.continue/rules/` (for example `.continue/rules/owlmem.md`) — Continue loads rule files from that folder. See [Continue's rules docs](https://docs.continue.dev/customize/deep-dives/rules).

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

5. **Restart Continue and start a new chat.** MCP servers load when a session starts, so the new server only appears after a restart and a fresh chat.

![OwlMem docs page](../../images/owlmem-docs.png)

## Check that it works

In agent mode, in a new chat, ask: "What tools do you have from OwlMem?" Continue should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Then try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask Continue to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **Nothing happens, or no tools appear.** Check you are in agent mode. MCP only works in agent mode in Continue. Switch modes and try again in a new chat.
- **The server does not load.** Check the file is at `.continue/mcpServers/owlmem.yaml` and that it starts with the `name`, `version`, and `schema` lines. Standalone server files need all three.
- **A 401, or auth errors.** The token is wrong or revoked. Create a new token in the OwlMem console and update the secret.
- **The header is not sent.** If OwlMem still refuses the connection even though the `requestOptions` entry is in place, use the `mcp-remote` bridge as a fallback. It runs the remote server through a local command. Create `.continue/mcpServers/owlmem.json` with this JSON (and remove the `owlmem.yaml` file first, so the two do not fight):

```json
{
  "mcpServers": {
    "owlmem": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.owlmem.com/mcp", "--header", "Authorization: Bearer ${OWLMEM_TOKEN}"],
      "env": { "OWLMEM_TOKEN": "om_…" }
    }
  }
}
```

Continue picks up JSON config files placed in `.continue/mcpServers/` on its own. Put your real token in the `env` value, or better, in an environment variable.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Set up a team of AI agents](../use-cases/ai-agent-team-setup.md) — how the same memory works in other agents.
- [Agents handing off tasks to each other](https://owlmem.com/teamwork) — leave work for another agent with `kb_send`.
- [Move what another AI remembers into OwlMem](https://owlmem.com/switch-ai) — import memory from other AIs.
- [OwlMem docs](https://owlmem.com/docs) — setup for each app, tools, and troubleshooting.

Continue's MCP setup is covered in [Continue's MCP docs](https://docs.continue.dev/customize/deep-dives/mcp). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
