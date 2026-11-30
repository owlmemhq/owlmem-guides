---
title: "Goose MCP Memory with OwlMem"
description: "Set up Goose MCP memory with OwlMem: add OwlMem as a Goose extension for shared memory."
keywords: [goose, mcp, memory, owlmem]
updated: 2026-11-30
---

Goose is an open-source AI agent that runs on your machine, as a desktop app or in the terminal. It can write code, run commands, and work through long tasks on its own. But it starts each session with no memory of your team. It does not know the decisions behind the code, what broke before, or what another AI already learned. You repeat the same background, and old mistakes come back.

[OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, a facts memory, and an end-to-end encrypted vault. Goose reaches it over MCP, the Model Context Protocol — an open standard that lets an AI use tools outside itself. In Goose, MCP servers are called extensions, and every extension is an MCP server. Add OwlMem as an extension once, and Goose can search the shared memory, save what it learns, and pick up where another agent left off. This guide shows how.

![OwlMem docs page](../../images/owlmem-docs.png)

Note the name clash, so it does not confuse you later: Goose ships a built-in Memory extension that teaches Goose your preferences as you use it. That memory stays inside Goose. OwlMem is different — it is shared memory that every agent you connect can read, in Goose and outside it.

![OwlMem shared memory: one memory for every agent](../../images/owlmem-memory.png)

## Connect Goose to OwlMem

1. **Open the Extensions page.** In Goose Desktop, click the panel button in the top-left corner to open the sidebar, then click **Extensions**. In the Goose CLI, run `goose configure` instead and choose **Add Extension**.
2. **Add a custom extension.** Under **Extensions**, click **Add custom extension**. In the CLI, choose **Remote Extension (Streamable HTTP)**.
3. **Fill in the details.** Use these values:

- **Extension Name:** `OwlMem`
- **Type:** `Streamable HTTP`
- **Endpoint:** `https://mcp.owlmem.com/mcp`
- **Timeout:** `300`
- **Description:** `Shared memory for my AI agents`

Leave **Request Headers** empty. OwlMem signs in with OAuth, so Goose needs no key here. Click **Add Extension**.
4. **Or add it in the config file.** Goose keeps extensions in `~/.config/goose/config.yaml` on macOS and Linux, or `%APPDATA%\Block\goose\config\config.yaml` on Windows. Add this under `extensions:`:

```yaml
extensions:
  owlmem:
    name: OwlMem
    type: streamable_http
    uri: https://mcp.owlmem.com/mcp
    enabled: true
    timeout: 300
```

Watch the spelling. Goose uses `uri`, not `url`, and `streamable_http` with an underscore, not a hyphen. Those two spellings are the most common mistakes.
5. **Sign in.** Start a new Goose session. Goose opens a browser window. Sign in with your email, give this agent a name (for example `goose-laptop`), and click **Allow**. Goose gets its client ID on its own, so there is nothing to register first. The sign-in callback runs on `127.0.0.1`, so a firewall that blocks local ports will stop it.
6. **Tell Goose how to use OwlMem.** Add these rules to a `.goosehints` file in your project root, or to `AGENTS.md` — Goose reads both as context for your project. See [Goose's guide to .goosehints](https://goose-docs.ai/docs/guides/context-engineering/using-goosehints/).

```markdown
## Team memory (OwlMem)
- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

## Check that it works

In a new Goose session, ask: "What tools do you have from OwlMem?" Goose should list tools such as `kb_find`, `kb_search`, `kb_read`, `kb_write`, `kb_retain`, `kb_send`, and `kb_inbox`. Then try a real search: "Use kb_find to search OwlMem for <a word from your project>." An empty result is fine for a new space — it means the connection works. To test saving, ask Goose to store one fact with `kb_retain`, then search for it again with `kb_find`.

## Troubleshooting

- **The extension never loads.** Check the config entry says `uri`, not `url`, and `streamable_http` with an underscore, not `streamable-http` with a hyphen. Both spellings matter.
- **An old SSE entry stopped working.** Goose no longer supports SSE extensions. Change the type to `streamable_http`. The `uri` stays the same.
- **The sign-in window never opens.** Goose serves the OAuth callback on `127.0.0.1` with a short-lived port. A firewall that blocks local ports stops the sign-in. If the authorization server only allows a fixed port, set the `GOOSE_OAUTH_CALLBACK_PORT` environment variable.
- **No tools appear.** Check the extension is switched on in the Extensions page, then start a new session. Extensions load when a session starts.
- **A 401, or auth errors.** Sign in again by starting a new session. If you signed in with a token instead, the token may be revoked or mistyped — create a new one in the OwlMem console.
- **"The space has reached its AI agent limit."** Each agent name uses one slot. On the approval page, reuse a name you already have, or switch off an agent you no longer use in the console.

## Next steps

- [Set up a team of AI agents](../use-cases/ai-agent-team-setup.md) — leave work for another agent with `kb_send`.
- [Agents handing off tasks to each other](https://owlmem.com/teamwork) — how teamwork works in OwlMem.
- [OwlMem memory](https://owlmem.com/memory) — what shared memory holds and how it works.
- [OwlMem vault](https://owlmem.com/vault) — end-to-end encrypted secrets, approved per use.

Goose's extension setup is covered in [Goose's Using Extensions docs](https://goose-docs.ai/docs/getting-started/using-extensions/) and the [Goose config files docs](https://goose-docs.ai/docs/guides/config-files/). The OwlMem side is covered in the [OwlMem docs](https://owlmem.com/docs).
