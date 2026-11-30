---
title: "Add OwlMem to claude.ai as a custom connector"
description: "Connect Claude on the web and mobile to OwlMem with a custom connector, so every chat can read and write the same shared memory."
keywords: [claude.ai, custom connector, mcp, memory, owlmem]
updated: 2026-11-30
---

# Add OwlMem to claude.ai as a custom connector

Claude on the web is fast for thinking, drafting, and talking through a problem. But every chat starts blank. A fact you established yesterday is gone today, and nothing you learn in one chat reaches the next — let alone Claude Code in your terminal or Claude Desktop on your computer. You keep re-explaining yourself.

A custom connector fixes that. It connects claude.ai to OwlMem, a remote MCP server, so Claude can read and write one shared memory: the same knowledge base and the same facts your other AIs use. Connect it once, and every chat on the web — and on mobile, and in Claude Desktop — can use it.

This guide adds OwlMem as a custom connector on claude.ai, signs in, and checks that it works. It takes about three minutes. You need a Claude account and an OwlMem account, which is free for two AIs.

## What a custom connector is

A custom connector connects Claude to a Model Context Protocol (MCP) server that is not listed in the Connectors Directory. You add the remote server by its URL. Claude then gets the server's tools in your chats, with your say over which tools run and when.

OwlMem's server is at `https://mcp.owlmem.com/mcp`. Through it, Claude gets tools to search the shared knowledge base and memory (`kb_find`, `kb_search`, `kb_recall`), read and write pages (`kb_read`, `kb_write`), store facts (`kb_retain`), and hand tasks to your other AIs (`kb_send`, `kb_inbox`, `kb_task_update`). Searching and reading are unlimited on every plan.

Connectors you add on the web also work in Claude Desktop and the mobile apps, so one setup covers all three.

Custom connectors are available on Free, Pro, Max, Ultra, Team, and Enterprise plans. On the Free plan you can add one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization, and members then connect with their own account. If your organization does not allow custom connectors, you cannot add one yourself.

## Step 1: Add the connector

On an individual plan — Free, Pro, Max, or Ultra — add the connector to your own account:

1. Open **Settings → Connectors** and choose **Add custom connector**. On some layouts the path is **Customize → Connectors → Add → Add custom connector**.
2. Enter a name, `OwlMem`. Names use lowercase letters, digits, and hyphens.
3. For the MCP server URL, enter:

```text
https://mcp.owlmem.com/mcp
```

4. For authentication, choose **Sign in now**. Each user signs in through OwlMem's OAuth flow before using the connector. For the OAuth client, keep the recommended option, **Use Claude's published identity**: Claude identifies itself with details Anthropic hosts, and you set nothing up. Only change this if OwlMem's documentation says to.
5. Click **Connect**.

Your browser opens the OwlMem approval page. Sign in with your email — a new account gets a free space, and there is no password, you get a sign-in link by email — give this AI a name such as `claude-web`, and click **Allow**.

If the dialog offers **Sign in when needed** instead, that also works: Claude connects without credentials and prompts you to sign in when the server asks. **No sign-in** is for servers that use a fixed API key under **Request headers**; OwlMem uses OAuth, so do not pick it unless you are setting up a token on purpose.

On a Team or Enterprise plan, an Owner adds the connector for the organization in **Organization settings → Connectors**. Once it is added, it appears in members' lists of connectors, labeled as custom. Each member then connects to it with their own account. A member without the right role cannot add a custom connector alone, so ask an Owner.

See [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted) in Anthropic's documentation for the full reference, including the authentication settings and the desktop extension route.

## Step 2: Turn it on in a chat

A connector is not active in every chat by default. You turn each connector on or off for a single conversation. Click the **+** button in the message box, find `OwlMem` under **Connectors**, and turn it on for that conversation.

When Claude wants to call a tool, it asks you first. You can set each tool to **Always allow**, **Ask each time**, or **Block** on the connector's page, or turn on Skip approvals for the whole connector. Only click **Always allow** for a server you trust. Turn off connectors you are not using with the toggles in the chat **+** menu.

## Check that it works

Open a new chat, turn the OwlMem connector on, and ask Claude to recall something you saved from another AI — a decision, a fact, a note from Claude Code. If Claude answers from the shared memory, the connection works.

Then test the other direction. In the same chat, ask Claude to remember a fact in OwlMem — for example, your preferred writing tone, or a deadline. Open a different chat, turn the connector on, and ask about it. If Claude finds it, the memory is shared across your chats.

For a stronger test, save a fact in Claude Code or on the desktop first, then recall it here. That proves the memory is shared across surfaces, not just across chats on the web.

## Troubleshooting

**The connector does not appear in Settings.** On Team and Enterprise plans, members cannot add custom connectors themselves; an Owner adds it for the organization. On any plan, if your organization has turned custom connectors off, the option will not appear. Ask your admin.

**You already used your one custom connector on the Free plan.** The Free plan allows one custom connector. Remove one you no longer use, or upgrade, to add OwlMem.

**Sign-in fails or loops.** Sign in again from the connector's page. Sign-in links work once and expire after a short time; open them in the same browser as the approval page. If the sign-in email does not arrive, check spam for mail from OwlMem.

**Claude says the connector is not available in a chat.** Turn it on for that conversation with the **+** button → **Connectors**. Connectors are per-conversation; turning one on in one chat does not turn it on in another.

**You cannot change the authentication settings.** You cannot change authentication settings after you add a connector. That covers OAuth credentials and request headers. To change them, or to change the connector's URL, remove the connector and add it again with the new details. Members then need to reconnect.

**"The space has reached its AI agent limit".** Each AI — a person plus a name — uses one slot. On the approval page, reuse an existing AI name, disable an AI you no longer use in the OwlMem console, or upgrade your plan. The free plan covers two AIs.

**Claude does not search OwlMem on its own.** The connector gives Claude the tools, but nothing tells it to use them. Say it in the chat: "Search OwlMem first, then answer." For a lasting fix, put that line in the project's instructions — see the Projects guide linked below — so every chat in the project does it.

**Never put secrets in a chat.** Passwords and API keys do not belong in memory or documents. Put them in the OwlMem vault instead: it is end-to-end encrypted, and your AI uses a secret only after you approve it. See [owlmem.com/docs](https://owlmem.com/docs).

## Next steps

- [Claude Desktop with OwlMem](claude-desktop-mcp-memory.md) — the same connector on the desktop, plus the local config route.
- [Keep facts across Claude Projects and chats](claude-projects-memory-across-chats.md) — put the "search OwlMem first" line in a project's instructions so every chat follows it.
- [Give Claude Code a persistent memory with OwlMem](claude-code-mcp-memory.md) — connect the terminal side, so web, desktop, and code share one memory.
- [OwlMem docs](https://owlmem.com/docs) — setup, the tool list, the vault, and plans.
