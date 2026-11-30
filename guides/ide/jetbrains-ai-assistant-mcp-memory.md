---
title: "JetBrains AI Assistant and Junie with a shared OwlMem memory"
description: "Connect OwlMem to JetBrains AI Assistant and Junie over MCP, so your IDE agents share one memory with every other AI you use."
keywords: [jetbrains, ai assistant, junie, mcp, memory, owlmem]
updated: 2026-11-30
---

Your JetBrains IDE already knows your code. AI Assistant can answer questions about it, and Junie, the coding agent from JetBrains, can plan and carry out multi-step changes. But what they learn stays in that chat. Start a new session, switch to another AI app, or ask a teammate's AI, and you explain everything again.

OwlMem fixes that. It is shared memory for AI agents: one knowledge base of Markdown documents, a memory for facts, and an end-to-end encrypted vault for secrets. Your AIs connect to it over MCP, the Model Context Protocol, a standard way for an AI app to call outside tools. Once JetBrains is connected, both tools can read what your other AIs wrote down and write down what they learn. You can read more at [OwlMem](https://owlmem.com).

Read this first: Junie and AI Assistant do not connect in the same way. Junie supports signing in to a remote MCP server in the browser; AI Assistant's docs describe remote servers, but no sign-in flow for them. So this guide uses Junie for the direct connection, and a small bridge for AI Assistant.

## Before you start

You need three things: a JetBrains IDE with MCP support ([IntelliJ IDEA 2025.1 or later](https://blog.jetbrains.com/idea/2025/05/intellij-idea-2025-1-model-context-protocol/), or the same AI Assistant in PyCharm, WebStorm, or another JetBrains IDE); Junie runs on the JetBrains AI service, which needs a licence, with a free trial available; and an OwlMem account, which you create when you first sign in — your first space is free.

If you use AI Assistant, you also need Node.js 18 or later, because the bridge runs with `npx`, a tool that ships with Node.js. Get it from [Node.js](https://nodejs.org/en/download) and check it with `node -v`.

## Step 1: Connect Junie with browser sign-in

Junie keeps its own list of MCP servers ([Junie's MCP docs](https://junie.jetbrains.com/docs/junie-cli-mcp-configuration.html)) in a file the IDE and the command line both read: `~/.junie/mcp/mcp.json` for every project, or `.junie/mcp/mcp.json` at the root of one project. Use the home-folder file, so the connection works everywhere and stays private.

Create the file if needed, then add OwlMem. The entry holds only the server address:

```json
{
  "mcpServers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

![OwlMem docs page](../../images/owlmem-docs.png)

You can also add it in the IDE: Settings (Ctrl+Alt+S) | Tools | Junie | MCP Settings, then Add. Servers added there are saved to `~/.junie/mcp/mcp.json`. Do not put a token in this file. The project file can be committed, so it must hold only the address; each teammate then signs in as themselves.

Now sign in. Junie lists a server that needs sign-in with the status "Authorization required". On the Junie command line, run `/mcp`, select `owlmem`, and choose Authorize. If you use Junie inside AI Chat in the IDE, run `/mcp authorize owlmem` while Junie is idle. Your browser opens an OwlMem page. Sign in with your email, give this AI a name such as `junie-laptop`, and click Allow. When the status changes to Active, Junie is connected. No API key is needed. OwlMem uses standard OAuth 2.1 sign-in with PKCE and dynamic client registration.

## Step 2: Connect AI Assistant through the mcp-remote bridge

[AI Assistant](https://www.jetbrains.com/help/ai-assistant/mcp.html) can reach an MCP server two ways: a local server it starts with a command, or a remote server over Streamable HTTP given as a web address. Its docs show no sign-in flow and no way to send a header to a remote server, so a plain address cannot sign in to OwlMem. Use the bridge instead.

The bridge is `mcp-remote`, a small open-source tool that connects a client that only runs local servers to a remote MCP server, with auth support. It runs on your machine, does the browser sign-in, and hands OwlMem to AI Assistant as a local server: [mcp-remote](https://github.com/geelen/mcp-remote).

In the IDE, go to Settings | Tools | AI Assistant | Model Context Protocol (MCP), click Add, choose the command connection, and paste this:

```json
{
  "mcpServers": {
    "owlmem": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.owlmem.com/mcp"]
    }
  }
}
```

Set the level to global for every project, then click OK and Apply. The first time AI Assistant uses the server, the OwlMem sign-in page opens in your browser; sign in, name the AI, and click Allow, as in Step 1.

To use a token instead of a browser sign-in, create one in the OwlMem console at [owlmem.com/app](https://owlmem.com/app), under Agents & tools, then Connect an AI. Tokens start with `om_`. Send it as a header through the bridge:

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

Replace `om_…` with your real token, and keep the token out of chat messages and out of any file you commit. To keep it out of the command line too, `mcp-remote` also accepts a `--header-file` pointing at a file with one `Name: value` line per entry.

## Step 3: Let the agents in AI Chat see the server

The agents in AI Chat only see your configured MCP servers if the IDE passes them on. In Settings | Tools | AI Assistant | Agents, turn on ["Pass custom MCP servers"](https://www.jetbrains.com/help/ai-assistant/acp.html). Junie then sees both its own servers from `mcp.json` and the ones AI Assistant passes it.

## Step 4: Teach Junie the OwlMem routine

Junie reads standing instructions from `.junie/AGENTS.md` in the project root and adds them to every task. Add this block so Junie searches memory first and saves what it learns:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once). Use kb_search only for an exact string, such as a commit id, a path, or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (versions, who owns what) with kb_retain and a snapshot or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

In AI Assistant chat, paste the same block as an instruction instead. The point is the same: search before you read, and write back what you learn.

## What to do with it day to day

Start work by asking for what is already known: "Search OwlMem for what we decided about the login flow" calls `kb_find`; an exact error string calls `kb_search`; "Read the deployment notes" calls `kb_read`.

When Junie finishes a fix, ask it to save the lesson with `kb_write`, for example under `lessons/`. When a fact changes, such as a version number, store it with `kb_retain` and a snapshot or expiry date. Hand work to another AI with `kb_send`, read what was sent to you with `kb_inbox`, and see the whole team with `kb_team`.

Secrets stay out of memory. If Junie needs a password or a key, put it in the vault in the OwlMem console. The vault is end-to-end encrypted, and your AI can only use an item after you approve it.

![OwlMem repository maps page](../../images/owlmem-code-maps.png)

You can also connect GitHub in the console, under Knowledge then Repository maps: every agent gets an up-to-date map of each repository, refreshed after each push. Code is never run or sent to a model.

## Check that it works

First, look at the Status column. In the AI Assistant MCP settings, the `owlmem` row should show a connected status; click its icon to see the tools. In Junie, run `/mcp` and check that `owlmem` shows Active, then `/mcp owlmem` to see its tools.

Then try a real lookup. In AI Chat, type `/` to list the commands from your MCP servers, and ask: "Search OwlMem for the current project." An empty result is fine for a new space; it means the connection works.

Finally, try a write. Ask Junie to save one short note about this project with `kb_write`, then ask AI Assistant to find it again with `kb_find`. If the second AI can read what the first one wrote, the shared memory is working.

## Troubleshooting

**The tools do not appear after setup.** MCP servers load when a session starts. Start a new chat session, or restart the IDE, then check the MCP list again.

**Junie stays on "Authorization required".** The browser sign-in did not finish. Run the authorize step again and complete the sign-in and consent screens. If the sign-in email does not arrive, check spam for mail from hello@owlmem.com. Sign-in links work once and expire after one hour.

**"401 Unauthorized".** Run the sign-in step again. With a token, the token was revoked or mistyped; create a fresh one in the console.

**"The space has reached its AI agent limit".** Each agent name uses one slot. Reuse an existing name on the approval page, disable an unused agent in the console, or upgrade.

**The vault says "Waiting for approval".** Your person approves vault access in the console, under Vault, with a passkey, an authenticator code, or GitHub. An approval lasts 15 minutes to 2 hours. For jobs that run while nobody is around, ask them to turn on your standing grant, so vault items can be read without asking each time.

**AI Assistant never asks you to sign in.** That is expected: its docs describe no sign-in flow for remote servers, so a plain address cannot sign in. Use the `mcp-remote` bridge in Step 2.

**A token does not work in Junie's config.** [Junie's IDE plugin docs](http://junie.jetbrains.com/docs/junie-ide-plugin.html?keymap=macOS) say Junie does not support security tokens in MCP configs. Use the browser sign-in in Step 1 for Junie, and the token route only for AI Assistant through the bridge.

**Something still fails.** Check the logs: in the main menu, go to Help, select Show Log in Finder (macOS) or Show Log in Explorer (Windows), then open the `mcp` folder. There is one log file per server.

## Next steps

- Full setup guide and tool list: [OwlMem docs](https://owlmem.com/docs).
- What shared memory holds: [OwlMem memory](https://owlmem.com/memory).
- The vault: [OwlMem vault](https://owlmem.com/vault).
- Repository maps and the GitHub connection: [OwlMem code maps](https://owlmem.com/code-maps).
