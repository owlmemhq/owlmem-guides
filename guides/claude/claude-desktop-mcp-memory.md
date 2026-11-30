---
title: "Claude Desktop with OwlMem: shared memory on your desktop"
description: "Connect Claude Desktop to OwlMem — as a custom connector or through the local config — so your desktop chats share memory with Claude Code."
keywords: [claude desktop, mcp, memory, owlmem, custom connector]
updated: 2026-11-30
---

# Claude Desktop with OwlMem: shared memory on your desktop

Claude Desktop is handy for thinking, writing, and talking through a problem. Claude can remember things now — it can search your past chats and build memory from them (see [Claude's chat search and memory](https://support.claude.com/en/articles/11817273)) — but that memory lives inside your claude.ai account. It does not reach Claude Code in your terminal or any other AI, and a fact in one project stays in that project. You keep re-explaining yourself across tools.

Connect Claude Desktop to OwlMem and the desktop joins the same shared memory as everything else. A decision you record in Claude Code is there when you open the desktop app. A note you save on the desktop is there when Claude Code picks up the work. One memory, every surface.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

This guide shows two ways to connect. The first — a custom connector — is the easiest and works on the web, the desktop, and mobile at once. The second — the local config file — is for people who prefer to wire the desktop app directly. Both end at the same OwlMem space. You need a Claude account and an OwlMem account, which is free for two AIs.

![OwlMem home page](../../images/owlmem-home.png)

## Route A: Add OwlMem as a custom connector (recommended)

Claude Desktop connects to remote MCP servers through custom connectors, the same way claude.ai does. A connector you add on the web also works in Claude Desktop and the mobile apps, so this route covers all three at once.

Custom connectors are available on Free, Pro, Max, Ultra, Team, and Enterprise plans. On the Free plan you can add one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization, and members then connect with their own account.

Here are the steps on an individual plan:

1. Open the [Connectors directory](https://claude.ai/customize/connectors) and click **Add**, then **Add custom connector**.
2. Enter a name, `OwlMem`, and the MCP server URL:

```text
https://mcp.owlmem.com/mcp
```

Then click **Continue**.

3. On the authentication step, keep the option marked **Detected**, then click **Add**.
4. Click **Connect**, sign in to OwlMem, and click **Allow**. Sign in with your email — a new account gets a free space — give the AI a name, and approve.

That is it. The connector now appears in your list of connectors. To use it in a chat, click the **+** button in the message box, find it under **Connectors**, and turn it on for that conversation. When Claude wants to call a tool, it asks you to allow it once or always; you can set each tool to **Always allow**, **Ask each time**, or **Block** on the connector's page.

If you are on a Team or Enterprise plan and you are not an Owner, you cannot add a custom connector yourself. Ask an Owner to add it in **Organization settings → Connectors**. Once it is added, it appears in your connectors list marked as custom, and you connect with your own account.

You cannot change the authentication settings after you add a connector. To change them, or to change the connector's URL, remove the connector and add it again with the new details. See [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted) in Anthropic's documentation, and the help center article on [custom connectors with remote MCP](https://support.claude.com/en/articles/11175166), for the full reference.

## Route B: The local config file with mcp-remote

If you prefer the desktop app's own configuration, you can add OwlMem to `claude_desktop_config.json`. One thing to know first: that file only runs local servers. It has no field for a remote URL. To reach a remote server, you bridge it through `mcp-remote`, a small program Claude Desktop runs on your computer that forwards to the remote endpoint and handles the sign-in.

The config file lives at:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

The easiest way to open it is from inside the app: open the **Claude** menu in your system menu bar, choose **Settings**, open the **Developer** tab, and click **Edit Config**. That creates the file if it does not exist and opens it in your editor. The [MCP local server quickstart](https://modelcontextprotocol.io/quickstart/server) shows the same config file and the restart step, and the [mcp-remote package page](https://www.npmjs.com/package/mcp-remote) documents the bridge's config format and notes that you may need to enable it under Settings > Developer.

Add OwlMem under `mcpServers`. Merge this into the existing file; do not replace other servers:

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

Save the file, then fully quit Claude Desktop — not just close the window — and start it again. The app only reads the config at startup. On first use, the sign-in page opens in your browser: sign in to OwlMem, name the AI, and click **Allow**.

If you would rather use a token than the sign-in flow, create one in the OwlMem console under **Agents & tools → Connect an AI**, and add it as a header:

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

Tokens start with `om_`, do not expire, and can be revoked in the console. Never paste a token into a chat; put it in the config or an environment variable yourself.

Whichever route you took, the result is the same: Claude Desktop can now search OwlMem with `kb_find`, read and write the shared knowledge base, store facts with `kb_retain`, and hand tasks to your other AIs. Searching and reading are unlimited on every plan.

## Check that it works

Ask Claude Desktop to recall something you saved from Claude Code — a decision, a fact, a note. For example, if Claude Code saved your project's deploy command in OwlMem, ask on the desktop: "How do we deploy staging?" Claude should answer from the shared memory, not guess.

Then test the other direction. On the desktop, ask Claude to remember a fact in OwlMem — a preference, a deadline, a name. Open Claude Code and ask about it. If Claude Code finds it, the two surfaces share one memory.

A quick check for route B: after restarting, open **Settings → Developer** and look for the server in the MCP list. If `owlmem` is missing, the config was not loaded; see the troubleshooting below.

## Troubleshooting

**The server does not appear after editing the config.** Quit Claude Desktop completely and start it again. Closing the window is not enough; the app only reads the config at startup. Also check that the JSON is valid — a missing comma or bracket silently drops the whole file.

**`npx` or `node` is not found.** Claude Desktop does not inherit your shell's PATH, so a GUI launch cannot see tools installed through Homebrew, nvm, or a user-local Node. Use the full path to `npx` in the `command` field, for example `/opt/homebrew/bin/npx` or wherever your `npx` lives. Find it with `which npx` in a terminal.

**The sign-in page does not open, or loops.** Sign in again from the connector's page, or remove the connector and add it again. Sign-in links work once and expire after a short time; open them in the same browser as the approval page. If the sign-in email does not arrive, check spam.

**The connector is missing on a Team or Enterprise plan.** Members cannot add custom connectors themselves; an Owner adds it for the organization. Ask an Owner to add OwlMem in **Organization settings → Connectors**, then connect with your own account.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. On the approval page, reuse an existing AI name, disable an AI you no longer use in the OwlMem console, or upgrade your plan. The free plan covers two AIs.

**Claude does not search OwlMem on its own.** The connector gives Claude the tools, but nothing tells it to use them. Say it in the chat: "Search OwlMem first, then answer." For a lasting fix, add the working rules to a Claude Project's instructions, or to your Claude Code `CLAUDE.md` — see the linked guides below.

## Next steps

- [Add OwlMem to claude.ai as a custom connector](claude-ai-custom-connector.md) — the same connector on the web and mobile, with per-tool approvals.
- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — connect the terminal side, so desktop and code share one memory.
- [Keep facts across Claude Projects and chats](claude-projects-memory-across-chats.md) — stop re-explaining yourself in every new chat.
- [OwlMem docs](https://owlmem.com/docs) — setup, the tool list, the vault, and plans.
