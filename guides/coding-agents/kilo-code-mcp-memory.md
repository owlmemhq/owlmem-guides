---
title: "Kilo Code MCP Memory with OwlMem"
description: "Set up Kilo Code MCP memory with OwlMem: shared memory for Kilo Code, over one remote MCP server."
keywords: [kilo-code, mcp, memory, owlmem]
updated: 2026-11-30
---

Kilo Code can write code, run commands, and work through long tasks. But it starts each session knowing nothing about your project or your team. It does not know what you decided, what broke before, or what another AI already learned. So you explain the same things again, and old mistakes come back.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. Kilo Code reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. Connect Kilo Code to OwlMem once, and it can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem repository maps: an up-to-date map of each repo for every agent](../../images/owlmem-code-maps.png)

## Connect Kilo Code to OwlMem

OwlMem has a one-command installer, `npx -y owlmem install`, but it does not set up Kilo Code. So add the server by hand. It takes about two minutes.

1. **Open Kilo Code's MCP settings.** In the editor, open **Settings → MCP** and click **Add Server**. Or edit the config file by hand: the global file is `~/.config/kilo/kilo.json`, and the project file is `./kilo.json` or `./.kilo/kilo.json`. A project file wins over the global file when both name the same server.
2. **Add OwlMem as a remote server.** Kilo Code keeps its servers under the `mcp` key — note that it is `mcp`, not `mcpServers`. Add this entry:

```json
{
  "mcp": {
    "owlmem": {
      "type": "remote",
      "url": "https://mcp.owlmem.com/mcp",
      "enabled": true
    }
  }
}
```

Kilo Code tries Streamable HTTP first, then falls back to SSE on its own, so you do not pick a transport here.

3. **Sign in.** In the terminal, run:

```sh
kilo mcp auth
```

Then finish the sign-in in the browser: sign in with your email, give this agent a name (for example `kilo-laptop`), and click **Allow**. No keys to copy. You can check the server is there with `kilo mcp list`.
4. **If the browser sign-in does not appear,** use a token instead. Create one in the OwlMem console at [owlmem.com/app](https://owlmem.com/app), under **Agents & tools → Connect an AI**. Then add it as a header on the server entry:

```json
{
  "mcp": {
    "owlmem": {
      "type": "remote",
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {
        "Authorization": "Bearer {env:OWLMEM_TOKEN}"
      },
      "enabled": true
    }
  }
}
```

Put the token in an `OWLMEM_TOKEN` environment variable rather than pasting it into the file. Tokens start with `om_`; revoke one in the console when you no longer need it.
5. **Tell Kilo Code how to use OwlMem.** Add these rules to `AGENTS.md` in your project root — Kilo Code reads it for project instructions. See [Kilo Code's AGENTS.md docs](https://kilo.ai/docs/customize/agents-md).

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

6. **Start a new session.** MCP servers load when a session starts, so the new server only appears in a fresh chat.

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

## Check that it works

Run `kilo mcp list` and confirm `owlmem` is listed and enabled. Then, in a new Kilo Code chat, ask: "What tools do you have from OwlMem?" Kilo Code should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask Kilo Code to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **The server never appears.** Check the entry is under the `mcp` key. Kilo Code's current format does not use `mcpServers`, and an entry under the old key is ignored.
- **Sign-in fails, or a 401.** Run `kilo mcp auth` again and finish the sign-in in the browser. If you use a token, it may be revoked or mistyped — create a new one in the console.
- **No tools appear.** Start a new session. Servers load at session start.
- **Everything feels slow, or the model runs out of context.** MCP servers add to the model's context, and OwlMem adds many tools. Switch off servers you do not need in **Settings → Agent Behaviour → MCP Servers**.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Set up a team of AI agents](../use-cases/ai-agent-team-setup.md) — the same memory, read by another agent.
- [Approve vault access for AI agents](../use-cases/vault-approvals-for-ai-agents.md) — use the vault instead of pasting secrets.
- [How OwlMem saves tokens](https://owlmem.com/save-tokens) — seven ways to keep token use down.
- [OwlMem memory](https://owlmem.com/memory) — what shared memory holds and how it works.

Kilo Code's MCP setup is covered in [Kilo Code's MCP docs](https://kilo.ai/docs/automate/mcp/using-in-kilo-code) and the [Kilo CLI MCP docs](https://kilo.ai/docs/automate/mcp/using-in-cli). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
