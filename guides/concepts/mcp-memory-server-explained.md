---
title: "What is an MCP memory server? Memory for AI apps, explained"
description: "An MCP memory server gives AI apps tools to store and recall information across sessions. How it works, the reference server, and hosted options."
keywords: [mcp memory server, mcp, memory server, ai memory, model context protocol]
updated: 2026-11-30
---

# What is an MCP memory server? Memory for AI apps, explained

Your AI app is smart inside a session and forgetful between them. Plugins and per-app memory features patch that one app at a time, each in its own format, none of them readable by your other tools. An MCP memory server takes a different approach: memory as a standard service that any AI app can connect to, the same way any browser can open any website.

This article explains what MCP is, what a memory server does with it, what the smallest possible memory server looks like, and what changes when the server is hosted for a whole team — which is what [OwlMem](https://owlmem.com) is.

## First, what is MCP?

[MCP](https://modelcontextprotocol.io) — the Model Context Protocol — is an open standard for connecting AI apps to external tools and data. Instead of every app inventing its own plugin system, an MCP *client* (Claude, ChatGPT, [Grok Build (formerly Cursor)](https://cursor.com), VS Code, Gemini CLI and many others) connects to MCP *servers*, and each server offers a set of *tools* the AI can call: read a file, query a database, search the web — or, in our case, remember something.

Two connection styles matter here:

- **Local (stdio) servers** run as a program on your own machine, started by the client. Nothing leaves the computer, and nothing is reachable from anywhere else.
- **Remote servers** live at a URL. The client connects over the internet and signs in, usually with OAuth — the same "click Allow" flow as logging into a website. The server is then reachable from every machine and app you sign in on.

## What a memory server does

An MCP memory server is a server whose tools store and recall information across sessions. The shape is always roughly the same:

1. The AI calls a *save* tool when it learns something worth keeping.
2. The server stores it — as a note, a fact, a node in a graph, whatever its design uses.
3. Later — next session, or a different app entirely — the AI calls a *search* or *recall* tool, and the server returns what matches.

Because the memory lives in the server and not in the app, it survives restarts, and any client connected to the same server sees the same memory. That one property — memory outside the app — is the whole idea.

## The reference server: the smallest possible version

The MCP project publishes a reference memory server (`@modelcontextprotocol/server-memory`) so developers can see the pattern in its simplest form. From its [official README](https://github.com/modelcontextprotocol/servers/tree/main/src/memory):

- It keeps a **knowledge graph in a local file**: entities (people, projects, things), relations between them, and observations — short facts attached to an entity.
- It offers **nine tools**, including `create_entities`, `add_observations`, `search_nodes` and `read_graph`.
- It runs on your own machine — over stdio by default, and it can also run as an HTTP server — is free and MIT-licensed, and needs no sign-in.

It is a genuinely good way to try the idea, and its limits are exactly the limits of "local and minimal": the graph lives in one file, search is by matching strings, and there are no users, no permissions and no history beyond what you arrange yourself by versioning the file. Run it as an HTTP server and other machines can reach it too — but anyone who can reach it can read and write the whole graph, because access control is yours to arrange.

## What a hosted memory server adds

![The OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

A hosted MCP memory server keeps the same tool shape and removes the one-machine limit. Using [OwlMem](https://owlmem.com/docs) as the example:

- **One address, every app.** Clients connect to `https://mcp.owlmem.com/mcp` and sign in with OAuth. The same memory is now in Claude, ChatGPT, Grok Build, Claude Code, Codex and every other client you connect — on every machine.
- **Identity and teamwork.** Each AI connects under its own name, and people join as members of a space. You can see which AI wrote what, switch an AI off, and set your own team rules for how memory is used.
- **More than facts.** Alongside short facts (`kb_retain`, with current-value keys and expiry dates so changing facts stay true), there is a knowledge base of Markdown pages for longer material, shared file storage, and one search (`kb_find`) across all of it.
- **History.** Every knowledge-base change is recorded: a full change history you can roll back and export. Retired memories can be restored from the console.
- **The things memory alone doesn't cover.** A hosted server can also carry what a team of agents needs around memory: notes and task handoffs between agents, a secrets vault with per-use approval, skills, and maps of your code repositories. The reference server deliberately does none of this.

The trade-off is the mirror image of the local server's: a hosted service is managed, so it cannot be self-hosted, and it is a subscription once you pass the free tier. OwlMem's [comparison page](https://owlmem.com/compare) states this plainly, alongside how it compares with the reference server and other memory tools.

## Which kind do you need?

- **One person, one machine, learning the idea** — the reference server is free, tiny and honest about what it is.
- **One person, several apps or machines** — you need the memory reachable from everywhere: a hosted server, or a local tool with a cloud tier.
- **A team of people and agents** — you need identities, permissions, history and shared rules, which is the hosted end of the scale.

## Try it

![The OwlMem docs page: setup for each app, the tool list, vault and plans](../../images/owlmem-docs.png)

1. For the local experiment, add the reference server to a client that supports stdio servers (from its README, for Claude Desktop):

   ```json
   {
     "mcpServers": {
       "memory": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-memory"]
       }
     }
   }
   ```

2. For the hosted version, run OwlMem's installer, which finds your AI apps and adds the server to each:

   ```bash
   npx -y owlmem install
   ```

   Then click **Allow** in each app as it connects. The [setup guide](https://mcp.owlmem.com/install) covers manual setup per app.
3. In one app, tell the AI a fact about your project and ask it to remember it.
4. Open a second app connected to the same server and ask what it knows.

## Check that it works

The second app should repeat the fact from step 3 — for the hosted server, without any file copying or syncing on your part. If you used the reference server, restart the first app instead: the fact should still be there, because it lives in the server's file, not in the conversation.

## Troubleshooting

- **The reference server "forgot" everything after an update** — its own README warns about this: by default the graph file sits inside the server's install folder, which package tools can delete when updating. Set `MEMORY_FILE_PATH` to a path you own, as the README describes.
- **A hosted server asks an app to log in again** — in OwlMem, that happens if the app was disconnected in the console or unused for 60 days; connect it again the same way (see the [docs](https://owlmem.com/docs)).
- **A client can't do the OAuth sign-in** — some tools can't. OwlMem's documented fallback is a token from the console sent as a bearer header, or bridging a stdio-only client with `mcp-remote`; both are covered in the [docs](https://owlmem.com/docs#using-a-token-instead).

## Next steps

- [What is AI agent memory?](what-is-ai-agent-memory.md) — the concept this server pattern serves
- [OwlMem vs Basic Memory, claude-mem and the MCP memory server](owlmem-vs-basic-memory-claude-mem.md) — the local options compared in detail
- [Share memory between Cursor and Claude Code](https://owlmem.com/guides/share-memory-cursor-claude-code) — two apps, one memory, step by step
- [What is OwlMem?](what-is-owlmem.md) — the hosted memory server in full
