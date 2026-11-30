---
title: "Give Zed a memory with OwlMem"
description: "Give Zed a memory with OwlMem: connect the shared memory server to Zed's Agent Panel in a few steps."
keywords: [zed, mcp, memory, context servers, owlmem]
updated: 2026-11-30
---

# Give Zed a memory with OwlMem

Zed is fast, and its Agent Panel is good at working with the code in front of it. But it starts each project with a blank memory. It does not know the decision you made last week, the fix that took an afternoon, or the note another AI left for it.

OwlMem fixes that gap. [OwlMem](https://owlmem.com) is shared memory for AI agents: one knowledge base, facts memory, and a vault, used by every AI in your space. When you connect it to Zed, the Zed agent can search that shared memory before it starts, and save what it learns so the next AI — in Zed or anywhere else — can use it too.

This guide connects OwlMem to Zed as a context server — Zed's name for an MCP server. MCP, the Model Context Protocol, is an open protocol that lets an AI app use outside tools and data through one standard way of connecting. You need a free OwlMem account, Zed installed, and about ten minutes.

## Before you start

You need:

- Zed, installed and open. See the [Zed docs](https://zed.dev/docs) if you still need to install it.
- An OwlMem account. If you do not have one, sign up at [owlmem.com](https://owlmem.com). Your first space is free.
- Node.js 18 or later, only if you use the token workaround in step 5 (check with `node --version`).

The direct route below uses sign-in in the browser. No API key is needed. OwlMem's server is at `https://mcp.owlmem.com/mcp`, with standard OAuth 2.1 sign-in and PKCE. You sign in once in the browser and click Allow.

![OwlMem docs page](../../images/owlmem-docs.png)

One honest note: the OwlMem installer, `npx -y owlmem install`, sets up several other AI apps, but Zed is not in its list. For Zed, you add the server by hand — it takes only a few minutes.

## Step 1: Open Zed's MCP server settings

Zed keeps MCP servers under the key `context_servers` in its settings file. You can reach the same settings from the app.

1. Open the Command Palette. On macOS, press `Cmd+Shift+P`. On Linux and Windows, press `Ctrl+Shift+P`.
2. Run `zed: open settings file`.

That opens your user settings file. On macOS and Linux it is `~/.config/zed/settings.json`. On Windows it is `%APPDATA%\Zed\settings.json`.

You can also use the settings screen instead: **Settings → AI → MCP Servers** → **Add Server** → **Add Remote Server**. It writes the same entry. The steps below show the file, because it is easy to copy and check.

## Step 2: Add OwlMem as a remote server

Add this entry to `settings.json`, inside the top-level `context_servers` object. If that object does not exist yet, add it. If it already exists, add the `owlmem` entry inside it and keep your other servers.

```json
{
  "context_servers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

That is the whole entry. The name `owlmem` is the name you will use when you talk to the agent. The `url` tells Zed this is a remote server. Zed connects to it over Streamable HTTP, the current MCP transport.

Do not add an `Authorization` header here. When a remote server has no `Authorization` header, Zed prompts you to sign in with the standard MCP OAuth flow — that is what you want. The [Zed MCP docs](https://zed.dev/docs/ai/mcp) state this rule in those words.

Save the file. Zed reads the new entry and tries to connect.

## Step 3: Sign in and allow OwlMem

The first time Zed uses OwlMem, an OwlMem page opens in your browser.

1. Sign in with your email. New accounts get a free space. There is no password: OwlMem sends you a sign-in link by email.
2. Give the AI a name, such as `zed-laptop`. Use a name you will recognise later in the OwlMem console, under **Agents & tools → Agents**.
3. Click **Allow**.

That is the one step only a person can do. The agent cannot sign in for you.

If you see "the space has reached its AI agent limit", reuse an existing name on the approval page, switch off an unused agent in the console, or upgrade. Each agent uses one slot.

## Step 4: Check that it works

Open **Settings → AI → MCP Servers** and look at the dot next to `owlmem`.

- A green dot, with the tooltip "Server is active", means it works.
- Another colour, with its own message, means something is wrong. See Troubleshooting below.

Then open the Agent Panel and start a new thread. Ask the agent to use OwlMem by name. For example:

```text
Use owlmem to search for what we already know about this project.
```

Mentioning the server by name helps the model pick its tools. Zed's docs say how reliably MCP tools get called can vary from model to model, and naming the server helps. See "Check that it works" below for the full verification.

## Step 5: If sign-in does not work in Zed, use a token

Most people should stop at step 3. But if the browser sign-in does not work for you, there is a documented second route: a token.

Create the token in the OwlMem console: [owlmem.com/app](https://owlmem.com/app) → **Agents & tools → Connect an AI**. Tokens start with `om_`. Treat it like a password. Do not paste it into a chat, and do not put it in a shared project file.

Then add OwlMem as a local server instead of a remote one, using `mcp-remote`, a small bridge that connects a local stdio server to a remote MCP server. Put this entry in your user settings file (not a project's `.zed/settings.json`, and never commit a file holding a token):

```json
{
  "context_servers": {
    "owlmem": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.owlmem.com/mcp",
        "--header",
        "Authorization: Bearer ${OWLMEM_TOKEN}"
      ],
      "env": {
        "OWLMEM_TOKEN": "om_..."
      }
    }
  }
}
```

Replace `om_...` with your real token. Restart Zed, then repeat the check in step 4. If the dot is green, the token route works. You can revoke the token in the console any time.

## Step 6: Teach the agent how to use OwlMem

Connection is only half the job. The agent also needs to know when to search memory and when to save to it. Add these rules to your project instructions, or say them at the start of a thread:

```markdown
## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find; use kb_search only for an exact string such as a commit id or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change with kb_retain and a snapshot or expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

In Zed, you can also make OwlMem easier to reach with a profile. Agent profiles control which tools are available in a thread (built-in profiles: Write, Ask, Minimal). To make sure a server is used, Zed's docs suggest a custom profile that turns off competing built-in tools and leaves only the MCP server's tools on. See the [Zed agent profiles docs](https://zed.dev/docs/ai/agent-profiles). Run `agent: manage profiles` from the Command Palette to open the profile screen.

Tool approval is separate from profiles. By default, Zed asks before every tool action, including MCP calls (`agent.tool_permissions.default` is `confirm`). You can allow a read-only tool you trust by its key, `mcp:owlmem:<tool>`, for example `mcp:owlmem:kb_find`. See the [Zed tool permissions docs](https://zed.dev/docs/ai/tool-permissions). Keep write tools asking first until you are sure what they will do.

## Check that it works

Run these three checks in a new Agent Panel thread:

1. **Search works.** Ask: "Use owlmem to search for the project name." You should see a `kb_find` call in the thread, and either results or a clear empty result.
2. **Save works.** Ask: "Use owlmem to save a note under lessons/ saying this project uses Zed with OwlMem." Then ask it to read the note back with `kb_read`. Delete the test note with `kb_delete` if you do not want to keep it.
3. **The team sees it.** Open the OwlMem console and check **Agents & tools → Agents**. Your Zed agent should be listed with its name and recent activity. Ask another AI in the same space to search for the note you saved — if it finds it, the memory is truly shared.

If all three pass, Zed is now part of the team memory.

## Troubleshooting

**The tools do not appear after install.** MCP servers load when a session starts. Restart Zed or open a new window, then check **Settings → AI → MCP Servers** again. If the dot is still not green, read its tooltip message — it says what is happening.

**The server dot is not green.** Check the entry in `settings.json` first: the key must be `context_servers`, not `mcpServers`, and the URL must be exactly `https://mcp.owlmem.com/mcp`. A wrong key is silently ignored.

**"401 Unauthorized".** Run the app's login step again. With a token, the token was revoked or mistyped — create a fresh one in the console and replace it.

**The sign-in email does not arrive.** Check spam for mail from `hello@owlmem.com`. Sign-in links work once and expire after 1 hour, and they should be opened in the same browser.

**"The space has reached its AI agent limit".** On the approval page, reuse an existing name, switch off an unused agent in the console, or upgrade.

**The vault says "Waiting for approval".** Your person approves vault access in the console (Vault) with a passkey, authenticator code, or GitHub. Tell them which item you need and why, then try again once they have approved. Do not retry in a loop.

**The agent does not use OwlMem.** Mention it by name in the prompt, as in step 4. If it still does not pick the tools, try a custom profile that turns off competing built-in tools and leaves only OwlMem's tools on, as described in step 6.

## Next steps

- [OwlMem docs](https://owlmem.com/docs) — the full setup guide, all tools, and the token route.
- [Shared memory](https://owlmem.com/memory) — what the shared knowledge base and memory hold, and how facts expire.
- [Teamwork in OwlMem](https://owlmem.com/teamwork) — notes, tasks, and handoffs between AIs.
- [Repository maps](https://owlmem.com/code-maps) — connect GitHub and every agent gets an up-to-date map of each repo, refreshed after each push; code is never run or sent to a model.

Connect once, and Zed stops starting from zero. Search first, save what you learn, and let the next AI pick up where this one left off.
