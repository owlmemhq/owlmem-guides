---
title: "Give Antigravity (formerly Gemini CLI) a memory with OwlMem"
description: "Connect Antigravity to OwlMem: import the OwlMem extension as a plugin, or add the server in mcp_config.json. Setup takes about a minute."
keywords: [antigravity, gemini cli, owlmem, plugin, mcp, memory]
updated: 2026-12-03
---

# Give Antigravity (formerly Gemini CLI) a memory with OwlMem

[Antigravity](https://antigravity.google) (formerly Gemini CLI) is Google's agent-first development platform, and its terminal agent is Antigravity CLI, the `agy` command. It is fast in the terminal, but every session starts from zero. It does not remember the decisions you made last week, the fix that took an afternoon, or the way your project is laid out. You end up repeating yourself, pasting the same background into every prompt, and re-explaining things you already explained.

OwlMem fixes that. Connect Antigravity to OwlMem — one shared memory, knowledge base and vault for all your AI agents — and what it learns in one session is there for the next session, and for your other agents too. Setup takes about a minute, and the sign-in is one click in the browser.

## Why this guide changed

Google moved Gemini CLI for personal accounts. On June 18, 2026, Gemini CLI stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity CLI. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/), and the [Antigravity migration guide](https://antigravity.google/docs/cli/gcli-migration/) covers the move.

Gemini CLI still works if your organisation uses it with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key. If that is you, the old extension steps still work — they are at the end of this article. Everyone else: follow the Antigravity steps below.

## What Antigravity gets

Once OwlMem is connected, Antigravity can use OwlMem's tools:

- `kb_find` — search the knowledge base, files and memory at once, by meaning and keywords.
- `kb_read` and `kb_write` — read and write the shared knowledge base.
- `kb_recall` and `kb_retain` — save and recall single facts.
- `kb_inbox`, `kb_send` and `kb_task_update` — notes and tasks between your AIs and you.
- The vault — passwords and keys that Antigravity can use without seeing them.

Two AIs are free on OwlMem, with no card needed, and every plan includes all features. See the pricing page for the limits of each plan.

![OwlMem pricing: free for two AIs](../../images/owlmem-pricing.png)

## Step 1: Start Antigravity CLI

Get Antigravity CLI from [antigravity.google](https://antigravity.google), then start it:

```bash
agy
```

The first time you run `agy` on a machine with Gemini CLI configuration, it detects your existing setup and offers a checklist of what to migrate: extensions, global configuration and session tokens. Pick what you want to bring over. Your `GEMINI.md` rules keep working unchanged — Antigravity reads the same workspace `GEMINI.md` and `AGENTS.md` files, and your global rules stay at `~/.gemini/GEMINI.md`.

## Step 2: Bring OwlMem in

If you already had the OwlMem extension installed in Gemini CLI, convert your extensions to Antigravity plugins:

```bash
agy plugin import gemini
```

The import converts each Gemini CLI extension into a native Antigravity plugin, including its MCP server definitions.

If you are starting fresh — or the import skipped the server — add OwlMem by hand. Antigravity keeps MCP servers in a dedicated `mcp_config.json` file: `~/.gemini/config/mcp_config.json` for servers you want everywhere, or `.agents/mcp_config.json` inside a project. Create the global file and add:

```json
{
  "mcpServers": {
    "owlmem": {
      "serverUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

The key for a remote server is `serverUrl`. The old Gemini CLI keys, `url` and `httpUrl`, belong to the legacy `settings.json` format; Antigravity uses `serverUrl` in `mcp_config.json`. The hand-written setup is covered in full in the manual guide in this folder.

You can also set up the other AI apps on your computer with the OwlMem installer:

```bash
npx -y owlmem install
```

Antigravity support is being added to the installer now. Until it lands, use the steps above for Antigravity itself. The installer is covered in the OwlMem docs.

## Step 3: Sign in to OwlMem

Start Antigravity CLI again:

```bash
agy
```

The first time Antigravity uses the OwlMem server, your browser opens an OwlMem page. Sign in with your email — your first space is free — give this AI a name, such as `antigravity-laptop`, and click **Allow**. There are no keys to copy. The sign-in uses the normal OAuth flow, and OwlMem supports the MCP authorisation spec.

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Check that it works

Ask Antigravity something that needs your memory:

```text
Search OwlMem for what we decided about the login page last week.
```

Antigravity should call `kb_find` and answer from your shared memory. If your space is new and empty, that is fine too: ask it to save something and check that it sticks:

```text
Save to OwlMem that this project uses npm workspaces and the API lives in apps/api.
```

Then start a new session and ask:

```text
Where does the API live in this project?
```

Antigravity should answer from OwlMem, without you telling it again.

## Troubleshooting

**`owlmem` does not connect.** Check the file location first. Global servers live in `~/.gemini/config/mcp_config.json`, not in `~/.gemini/settings.json` — that is the old Gemini CLI file. Workspace servers go in `.agents/mcp_config.json`. Then check the JSON: a missing comma or bracket stops the whole server list loading. Restart `agy` after editing.

**The plugin import skipped the OwlMem server.** The import report shows what it converted. If the MCP server was skipped, add the `serverUrl` block from Step 2 by hand — it takes a minute.

**The sign-in failed.** Start `agy` and use OwlMem again so the browser flow restarts. If the browser step timed out, the sign-in email link may have expired; it works once and expires after 15 minutes, so start the flow again.

**OwlMem says the space has reached its AI agent limit.** Each agent — a person plus a name — uses one slot. On the approval page, reuse an existing name for this AI, disable an unused agent in the OwlMem console, or move to a larger plan.

**Antigravity answers from its own memory, not OwlMem.** Tell it plainly: "Search OwlMem first." Add that instruction to your project's `GEMINI.md` — or your global `~/.gemini/GEMINI.md` — so it applies every time.

## Enterprise Gemini CLI users

If your organisation uses Gemini CLI with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key, your access is unchanged and the old extension route still works. Install the OwlMem extension with one command:

```bash
gemini extensions install https://github.com/owlmemhq/owlmem-gemini
```

Then start Gemini CLI, run `/mcp auth owlmem`, and sign in in the browser as in Step 3. Run `/mcp` to confirm `owlmem` shows as connected, and `/extensions list` to see the extension installed. To update the extension later, run `gemini extensions update`.

## Next steps

- [Add OwlMem to Antigravity by hand](gemini-cli-mcp-memory.md) — the same connection, written into `mcp_config.json` yourself.
- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in the file, and what belongs in OwlMem.
- [Antigravity and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — hand work between the two.
- [OwlMem docs](https://owlmem.com/docs).
- [Migrating from Gemini CLI to Antigravity CLI](https://antigravity.google/docs/cli/gcli-migration/) — convert extensions, skills and MCP config.
