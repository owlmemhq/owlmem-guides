---
title: "OpenCode MCP Memory with OwlMem"
description: "Set up OpenCode MCP memory with OwlMem: shared memory for OpenCode, over one remote MCP server."
keywords: [opencode, mcp, memory, owlmem]
updated: 2026-11-30
---

OpenCode is a terminal-based AI coding agent. It can write code, run commands, and work through long tasks. But it starts each session knowing nothing about your team. It does not know what you decided, what broke before, or what another AI already learned. You repeat the same background, and old mistakes come back.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. OpenCode reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. Connect OpenCode to OwlMem once, and it can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem repository maps: an up-to-date map of each repo for every agent](../../images/owlmem-code-maps.png)

## Connect OpenCode to OwlMem

1. **Add the server.** In the project that should use it, run:

```sh
opencode mcp add owlmem --url https://mcp.owlmem.com/mcp
```

The command writes the server to the project config. Add `--global` to make it available in every project:

```sh
opencode mcp add owlmem --global --url https://mcp.owlmem.com/mcp
```

2. **Check the connection.** Run:

```sh
opencode mcp list
```

If the list shows `needs authentication` next to `owlmem`, sign in as in the next step. A connected server shows as `connected`.
3. **Sign in.** Open OpenCode, run `/mcps`, select `owlmem`, and sign in in the browser. Or run this in the terminal:

```sh
opencode mcp auth owlmem
```

Remote servers use OAuth by default. OpenCode finds the authorization server, signs in with PKCE, and refreshes the token on its own. Sign in with your email, give this agent a name (for example `opencode-laptop`), and click **Allow**. No keys to copy.
4. **Or configure it by hand.** In `opencode.jsonc`, give the server a unique name under `mcp.servers`. Note that OpenCode's current version puts server names under `mcp.servers`, not directly under `mcp`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "owlmem": {
        "type": "remote",
        "url": "https://mcp.owlmem.com/mcp"
      }
    }
  }
}
```

Do not set `"oauth": false`. That turns OAuth off, and it is only for servers that take an API key in a header instead.
5. **Tell OpenCode how to use OwlMem.** Add these rules to your project's agent instructions file:

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

6. **Start a new session.** MCP servers connect when a session starts, so the new server only appears in a fresh session.

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

## Check that it works

Run `opencode mcp list`. You should see:

```text
✓ owlmem  connected
```

Then, in a new OpenCode session, ask: "What tools do you have from OwlMem?" OpenCode should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask OpenCode to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **The list shows `needs authentication`.** Open OpenCode, run `/mcps`, select `owlmem`, and sign in. Or run `opencode mcp auth owlmem` in the terminal.
- **Signing in over SSH, or on a remote server.** The browser cannot reach OpenCode after you sign in, and shows a page that does not load. Copy that page's URL from the address bar and paste it into the sign-in prompt in OpenCode.
- **You need to sign in again, or switch accounts.** Remove the stored sign-in first, then sign in again:

```sh
opencode mcp logout owlmem
```

- **The connection fails against an older server.** Set `"protocol": "legacy"` on the server entry in `opencode.jsonc`. OpenCode probes for the newest protocol version first and falls back on its own, but the probe can fail against some servers.
- **A 401, or auth errors.** Sign in again. If you signed in with a token instead, the token may be revoked or mistyped — create a new one in the OwlMem console.
- **No tools appear.** Start a new session. Servers connect at session start.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Share memory between two coding agents](share-memory-cursor-claude-code.md) — the same memory, read by another agent.
- [Persistent memory for MCP clients](persistent-memory-mcp-clients.md) — how the same memory works in other MCP clients.
- [How OwlMem saves tokens](https://owlmem.com/save-tokens) — seven ways to keep token use down.
- [OwlMem docs](https://owlmem.com/docs) — setup for each app, tools, and troubleshooting.

OpenCode's MCP setup is covered in [OpenCode's MCP docs](https://dev.opencode.ai/docs/mcp-servers). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
