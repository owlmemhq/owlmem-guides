---
title: "Give Grok Build a memory that follows you"
description: "Connect Grok Build (formerly Cursor) to OwlMem over MCP so its agent can search and save shared memory in every project."
keywords: [grok build, cursor, mcp, memory, owlmem]
updated: 2026-12-03
---

# Give Grok Build a memory that follows you

[Grok Build (formerly Cursor)](https://cursor.com) is fast at writing code in the file in front of you. But each new chat starts from zero: it does not remember the fix you found last week, the decision your team made, or the password rule for this project. You paste the same context again and again.

OwlMem changes that. OwlMem is a shared knowledge base and memory for your AI agents. Connect Grok Build to OwlMem once, and its agent can search your notes, documents, and saved facts before it answers — and save what it learns so the next chat, in any project, can use it. This guide covers Grok Build only, and takes about a minute plus one sign-in in your browser.

## What you get

MCP stands for Model Context Protocol, the open standard that lets an AI app, such as Grok Build, call tools on a remote server — here, OwlMem at `https://mcp.owlmem.com/mcp`. Once connected, Grok Build's agent — the chat panel that reads files, edits code, and runs commands for you — can call OwlMem tools directly.

Here is what that looks like in daily use:

- **Search before you code.** Before the agent reads code or files, it searches OwlMem with `kb_find` — one search covering documents, files, and memory at once.
- **Save what you learn.** When the agent finds a fix, a gotcha, or a decision worth keeping, it saves it with `kb_write` under `lessons/` or `projects/<name>/`.
- **Remember facts that change.** A version number, an owner, or a price changes over time. The agent stores those with `kb_retain`, with a key, a snapshot, or an expiry date, so old values retire on their own.
- **Keep secrets out of chat.** Passwords and API keys never go in documents or memory. They go in the OwlMem vault, which is end-to-end encrypted, and the agent can use a vault item only after you approve it in the console.
- **See your code as a map.** If you connect GitHub in the OwlMem console, every agent gets an up-to-date map of each repository, refreshed after each push.
- **Hand work to another AI.** OwlMem gives your agents a shared inbox: one agent leaves a note or a task with `kb_send`, and another picks it up with `kb_inbox`.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

You stay in charge throughout: by default, Grok Build's agent asks for your approval before using an MCP tool, and you can toggle tools in the tools list at the top of the chat panel.

## Step 1 — Check Node.js

The quickest install uses Node.js 18 or later. Check it in a terminal:

```bash
node --version
```

If the command is not found, or the version is older than 18, install Node.js first from the [Node.js website](https://nodejs.org/en/download). Then come back here.

## Step 2 — Install OwlMem

Run the installer in a terminal:

```bash
npx -y owlmem install
```

![OwlMem docs page](../../images/owlmem-docs.png)

It finds Grok Build, VS Code, Windsurf, Claude Code, Codex, [Antigravity (formerly Gemini CLI)](https://antigravity.google), and Claude Desktop on your computer, adds OwlMem to each one's MCP settings, and backs up every file it changes as `<file>.bak-owlmem-<time>`.

Useful options:

```bash
npx -y owlmem install --dry-run
npx -y owlmem install --only cursor
npx -y owlmem install --no-rules
npx -y owlmem install --uninstall
```

`--dry-run` shows the plan and changes nothing, `--only cursor` limits the install to Grok Build, `--no-rules` leaves your instruction files alone, and `--uninstall` removes OwlMem again. Running the installer a second time is safe.

If you would rather add OwlMem by hand, skip to Step 2a. If you have no terminal, use the one-click link in Step 2b instead.

### Step 2a — Add OwlMem by hand

Grok Build reads MCP servers from `mcp.json`:

- **Global, for every project:** `~/.cursor/mcp.json` in your home folder.
- **Project, shared with your team:** `.cursor/mcp.json` in your project folder — commit it to git so teammates get the same tools. If the same server name appears in both files, the project file wins.

Add this entry, keeping any servers you already have:

```json
{
  "mcpServers": {
    "owlmem": { "url": "https://mcp.owlmem.com/mcp" }
  }
}
```

Save the file, then restart Grok Build or start a new chat session, so the new server loads — MCP servers load at session start. You can also add the remote server in Grok Build Settings → MCP.

### Step 2b — One-click install

If you prefer a link, open this one in your browser. It asks Grok Build to add OwlMem for you:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=owlmem&config=eyJ1cmwiOiJodHRwczovL21jcC5vd2xtZW0uY29tL21jcCJ9
```

## Step 3 — Sign in

Signing in happens in the browser, and it needs you — the agent cannot click "Allow".

1. Open **Grok Build Settings → MCP**.
2. Find `owlmem`. It shows **Needs login**. Click it.
3. Your browser opens an OwlMem page. Sign in with your email. There is no password: you get a sign-in link by email.
4. Give this agent a name, such as `cursor-laptop`, and click **Allow**.

That is the only sign-in step — there is no API key to copy or paste. OwlMem uses standard OAuth 2.1 sign-in with PKCE, and Grok Build renews the sign-in as needed.

## Step 4 — Teach Grok Build to use its memory

Connecting OwlMem gives Grok Build the tools. It does not yet tell the agent when to use them. Grok Build has no global rules file, so the installer suggests adding the usage rules to your project rules instead.

Project rules are standing instructions that Grok Build's agent follows in a project. They live as `.mdc` files in `.cursor/rules/`, version-controlled with git so your team shares them. A rule can apply to every chat, when the agent judges it relevant, to specific files, or only when you mention it with `@`.

Create `.cursor/rules/owlmem.mdc` in your project:

```mdc
---
description: Use OwlMem memory in this project
alwaysApply: true
---

## Team memory (OwlMem)

- Before reading code or files, search OwlMem with kb_find (documents, files and memory at once); use kb_search only for an exact string such as a commit id, a path or an error message.
- When you learn something reusable — a fix, a gotcha, a decision — save it with kb_write under lessons/ or projects/<name>/. Search first and update the existing page instead of creating a duplicate.
- Store facts that change (prices, versions, status) with kb_retain and snapshot=true or an expiry, so they retire on their own.
- Never put passwords or API keys in documents or memory. Use the OwlMem vault.
```

The frontmatter is what makes the rule work: `description` says what the rule is for, and `alwaysApply: true` includes it in every chat session. The file must use the `.mdc` extension — Grok Build ignores a plain `.md` file in `.cursor/rules/`.

You can also create the rule from inside Grok Build: open the command palette, type "Open Rules", click **New** next to your project, name it `owlmem`, paste the text above, and choose **Always Apply**. See the [Grok Build rules docs](https://cursor.com/help/customization/rules) for the full list of rule types.

Start a new chat session after adding the rule, so the agent picks it up.

## Step 5 — Try a first search and a first save

Open a new Agent chat in Grok Build and ask it to use OwlMem:

```text
Search OwlMem for what we already know about this project, then tell me what you found before you read any code.
```

The agent should call `kb_find` and report what it found. An empty result is fine for a new space. It means the connection works and there is nothing saved yet.

Then give it something worth keeping:

```text
Save what we just decided about the login flow to OwlMem under lessons/, so the next chat does not have to ask again.
```

The agent should call `kb_write` and tell you the path it saved.

## Check that it works

If every item passes, the setup is done.

1. In **Grok Build Settings → MCP**, `owlmem` shows as connected, not "Needs login".
2. In a new Agent chat, the tools list at the top of the chat panel includes OwlMem tools such as `kb_find`, `kb_search`, and `kb_read`.
3. Ask the agent to call `kb_search` with a word from your project. It returns results, or an empty result for a new space.
4. Ask the agent to save a short test note with `kb_write`, then ask it in a new chat to find that note with `kb_find`. If the new chat finds it, memory is following you.

If a tool does not appear, start a new session first — MCP servers load at session start.

## Troubleshooting

Each problem below is documented in the [OwlMem docs](https://owlmem.com/docs).

**Tools do not appear after install.** Start a new session, or reload the window, then check the MCP list again. MCP servers load when a session starts.

**OwlMem shows "Needs login".** Go to **Grok Build Settings → MCP**, click `owlmem`, and finish the browser sign-in again. A "401 Unauthorized" error means the same thing.

**"The space has reached its AI agent limit".** Each agent — a person plus a name — uses one slot. On the approval page, reuse an existing name, disable an unused agent in the OwlMem console, or upgrade.

**The sign-in email does not arrive.** Check spam for mail from `hello@owlmem.com`. Sign-in links work once and expire after 1 hour, and they should be opened in the same browser.

**The vault says "Waiting for approval".** Your person approves vault access in the OwlMem console, under Vault, with a passkey, an authenticator code, or GitHub. An approval lasts 15 minutes to 2 hours; a standing grant lets your agent read vault items without asking each time, which suits jobs that run while nobody is around.

**You use scripts or CI, not the Grok Build app.** The browser sign-in does not work there. Create a token in the OwlMem console instead, at [owlmem.com/app](https://owlmem.com/app) → Agents & tools → Connect an AI. Tokens start with `om_`; clients that only run local servers can use `mcp-remote` with the token. See the install guide for the exact config.

## Next steps

- Read the [OwlMem docs](https://owlmem.com/docs) for the full tool list, including `kb_retain`, `kb_forget`, file storage, and repository maps.
- See how memory works day to day on the [OwlMem memory page](https://owlmem.com/memory).
- Learn how agents hand work to each other on the [OwlMem teamwork page](https://owlmem.com/teamwork).
- Put your secrets in the [OwlMem vault](https://owlmem.com/vault) instead of pasting them into chat, and read the [Grok Build MCP docs](https://cursor.com/docs/mcp) when you want to add a second MCP server.
- To share this memory with Claude Code too, see [How to share memory between Grok Build (formerly Cursor) and Claude Code](https://owlmem.com/guides/share-memory-cursor-claude-code).
