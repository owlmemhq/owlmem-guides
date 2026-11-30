---
title: "Move your ChatGPT memory to OwlMem — and to any AI"
description: "Carry what ChatGPT remembers into OwlMem's shared memory, so every AI you use already knows it."
keywords: [chatgpt, memory, move, migrate, owlmem, switch ai]
updated: 2026-11-30
---

ChatGPT has learned a lot about you: your projects, your preferences, your house rules. But that memory belongs to ChatGPT. Move to Claude, Codex, or any other AI and you start from zero, explaining everything again.

[OwlMem](https://owlmem.com) keeps your notes and memories outside any one AI. Every AI you connect reads the same copy — so once your ChatGPT memory is in OwlMem, your next AI already knows it. This guide moves it over in a few minutes.

![Switch AIs without losing memory](../../images/owlmem-switch-ai.png)

## 1. Import what you already have

The fastest route is the console. In OwlMem, open **Agents & tools → Import & export**. There you can import your memories directly: paste plain text, upload an OwlMem memories file, or upload a `memories.json` file. If you have a file of memories from another tool, start here.

No file? The next two steps move the memories out of ChatGPT itself.

## 2. Send ChatGPT the sentence

First connect ChatGPT to OwlMem — see [Give ChatGPT a memory it shares with your other AIs](chatgpt-mcp-connector-memory.md). Then send ChatGPT this sentence:

```text
Connect to OwlMem (https://mcp.owlmem.com/mcp) if you haven't yet. Then save everything you remember about me and my work into OwlMem, one fact per memory, in my own words. Skip passwords and other secrets.
```

ChatGPT saves everything it remembers about you into OwlMem, one fact per memory, in your own words. That is the whole move: the memories land in the shared memory, and every AI you connect afterwards can look them up.

## 3. Or copy and paste, if ChatGPT cannot connect

If your ChatGPT plan or workspace cannot add a custom MCP server, you do not need a connection at all. Copy the sentence from **Agents & tools → Import & export → "Bring memories from another AI"**, send it to ChatGPT, and paste its answer back into OwlMem. The result is the same — the memories end up in the shared memory, one fact at a time.

Before you start, it helps to see what ChatGPT actually remembers. Open **Settings → Personalization → Memory**, or simply ask ChatGPT what it remembers about you. What you see there is what the sentence will move.

## What the ChatGPT export does — and does not — move

ChatGPT also offers a full data export: **Settings → Data controls → Export data**. It sends you a ZIP file with your conversations (a `conversations.json` file and other data). It can take up to 7 days to arrive, and the download link expires 24 hours after you receive it. Self-service export is available on Free, Go, Plus, and Pro plans and eligible Edu workspaces — not on Business, Enterprise, or Healthcare workspaces.

Do not rely on the export for your memories. OpenAI does not list saved memories among the export's contents, and OpenAI says that uploading exported conversations to another AI does not move saved memories. The export is a backup of your chats, not a memory move. Use the sentence in step 2, or the import in step 1 — those move the memories themselves.

## After the move: connect your new AI

Connect the AI you are moving to — Claude, Codex, or any other — and it already knows: your projects, your preferences, your house rules. The free OwlMem plan includes 2 AIs and 200 saved memories a month, enough for the old AI and the new one. Paid plans start at $12 a month. See [OwlMem pricing](https://owlmem.com/pricing).

And there is no lock-in the other way either. One download from the console (**Agents & tools → Import & export → Export everything**) holds your whole knowledge base with its full history, every memory, and your vault, still encrypted. You can also keep a copy of your knowledge base in your own GitHub.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## Check that it works

1. Connect your new AI to OwlMem.
2. Ask it: "What do you know about my project and my preferences?"
3. It should answer from the memories you just moved — the same facts ChatGPT knew, now coming from OwlMem. If it says it knows nothing, check that the new AI is signed into the same OwlMem space as the one you imported into.

## Troubleshooting

- **ChatGPT cannot connect to OwlMem.** Your plan or workspace may not allow custom MCP servers. Use the copy-and-paste route in step 3 — it needs no connection at all.
- **Only some memories moved.** ChatGPT saves what it remembers, in its own words. Ask it again, more narrowly: "Save everything you remember about my project Atlas into OwlMem, one fact per memory." Then check the import finished before you disconnect the old AI.
- **The export download link expired.** Links expire 24 hours after you receive them. Request a new export from **Settings → Data controls → Export data**.
- **Your new AI sees nothing.** Make sure it is signed into the same OwlMem space — the same email, the same space — and that OwlMem is connected there. A new space starts empty.
- **A password came along for the ride.** The sentence tells ChatGPT to skip passwords and other secrets. If one slipped in, delete that memory from the console and keep secrets in the OwlMem vault instead.

## Next steps

- [Give ChatGPT a memory it shares with your other AIs](chatgpt-mcp-connector-memory.md) — connect ChatGPT to OwlMem first.
- [One memory for Codex and Claude Code](codex-and-claude-code-same-memory.md) — share notes between two coding agents.
- [Move your ChatGPT memory to Claude, or any AI](https://owlmem.com/switch-ai) — the OwlMem page this guide follows.
- [OwlMem docs](https://owlmem.com/docs) — the full setup guide and the list of tools your AIs get.
