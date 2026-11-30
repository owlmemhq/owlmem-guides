---
title: "Switch AI tools without losing your memory"
description: "Move what ChatGPT, Claude or Grok Build remembers into OwlMem, connect your new AI, and it already knows your projects, preferences and house rules."
keywords: [switch ai, move memory, chatgpt to claude, cursor, owlmem, import memory]
updated: 2026-11-30
---

Every AI app keeps its own memory. What ChatGPT learned about you stays in ChatGPT, and every other AI starts from zero. So moving from one to another means explaining everything again: your projects, your preferences, your rules. Use more than one and each knows only what you told it — tell one something and the other never hears it.

OwlMem keeps your notes and memories outside any one AI, and every AI you connect reads the same copy. Move your memory into OwlMem once, and you can switch tools whenever you like without starting over.

![OwlMem switch AI page: move memory between AI tools without losing it](../../images/owlmem-switch-ai.png)

## Before you start

You need an OwlMem account. The free plan includes 2 AIs — enough for the old one and the new one — and 200 saved memories a month. Paid plans start at $12 a month. See [pricing](https://owlmem.com/pricing). You will connect both AIs to the same space, so keep both handy for the few minutes this takes.

## 1. Connect your old AI

Coding AIs like Claude Code and Codex: tell the AI to read https://mcp.owlmem.com and it installs itself — see [Claude Code's MCP docs](https://code.claude.com/docs/en/mcp-servers) and [Codex's MCP docs](https://learn.chatgpt.com/docs/extend/mcp?surface=cli). Claude on the web or desktop: add the address under Connectors — see [Claude's custom connector guide](https://claude.com/docs/connectors/custom/add-unlisted). ChatGPT: in Plugins, click the plus button and choose Add custom MCP server. Enter a name, paste `https://mcp.owlmem.com/mcp` and choose OAuth. You do not need Developer Mode. This works on ChatGPT Business and Enterprise/Edu on the web — see [Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). [Grok Build (formerly Cursor)](https://cursor.com): add it to `~/.cursor/mcp.json` — see the [MCP docs](https://cursor.com/docs/mcp). The address is the same everywhere: `https://mcp.owlmem.com/mcp`. Full steps for each app are in the [OwlMem docs](https://owlmem.com/docs).

## 2. Send it this sentence

Ask the old AI to save everything it remembers about you into OwlMem, one fact per memory:

```text
Connect to OwlMem (https://mcp.owlmem.com/mcp) if you haven't yet. Then save everything you remember about me and my work into OwlMem, one fact per memory, in my own words. Skip passwords and other secrets.
```

It saves your projects, preferences and house rules as memories your new AI can read. Skip passwords and other secrets — those belong in the vault, not in memory.

If your old AI cannot connect, use copy and paste instead: copy the sentence from the console (Agents & tools → Import & export → "Bring memories from another AI"), send it to the old AI, and paste its answer back.

## 3. Connect your new AI

Connect the new AI the same way — installer, connector or manual setup — and it already knows. Your projects, preferences and house rules are there in the shared memory, saved as written. OwlMem never listens in on your chats: your AIs save only what they choose to write down, and what they recall is stored as written.

After that, switch whenever you like:

- **One memory for every AI.** Every AI you connect reads and writes the same notes and memories.
- **Try a new AI without starting over.** Connect it and it already knows your projects, preferences and house rules.
- **Use several at once.** What one AI saves, the others find in one search, together with your documents and files.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## No lock-in: export everything, any time

One download from the console (Agents & tools → Import & export → Export everything) holds your whole knowledge base with its full history, every memory and your vault, still encrypted. Your notes are plain text files that open anywhere, and you can keep a copy of your knowledge base in your own GitHub. If you stop using OwlMem, you take everything with you.

## Check that it works

Ask the new AI about something only the old one knew — a project detail, a preference, a house rule — and check that it answers from the shared memory. Then ask it to save one new fact, and confirm the old AI can find it too. If both directions work, the memory has moved.

## Troubleshooting

- **The old AI cannot connect.** Use the copy-and-paste route: copy the sentence from the console (Agents & tools → Import & export → "Bring memories from another AI"), send it to the old AI and paste its answer back.
- **The new AI does not know something.** It only knows what was saved in OwlMem. Your old chats stay in the old app — OwlMem holds the memories you import and whatever your AIs choose to save. If a fact is missing, save it with `kb_retain`, one fact per memory.
- **The sign-in email does not arrive.** Check spam for mail from hello@owlmem.com. Sign-in links work once and expire after one hour.
- **You hit the free plan limits.** The free plan includes 2 AIs and 200 saved memories a month. If you need more, paid plans start at $12 a month.

## Next steps

- [Switch AIs without losing memory](https://owlmem.com/switch-ai) — the feature in one page.
- [Shared memory for all your AIs](https://owlmem.com/memory) — what the shared memory holds.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app.
- [Set up a small team of AI agents in one OwlMem space](ai-agent-team-setup.md) — keep the old and the new AI as a team instead of switching.
