---
title: "Give Gemini CLI a memory with the OwlMem extension"
description: "Install the OwlMem extension for Gemini CLI and give Gemini a shared memory, knowledge base and vault. Setup takes about a minute."
keywords: [gemini cli, owlmem, extension, mcp, memory]
updated: 2026-11-30
---

# Give Gemini CLI a memory with the OwlMem extension

Gemini CLI is a fast way to work in the terminal, but every session starts from zero. It does not remember the decisions you made last week, the fix that took an afternoon, or the way your project is laid out. You end up repeating yourself, pasting the same background into every prompt, and re-explaining things you already explained.

The OwlMem extension fixes that. It connects Gemini CLI to OwlMem, one shared memory, knowledge base and vault for all your AI agents. What Gemini learns in one session is there for the next session, and for your other agents too. Install takes about a minute, and the sign-in is one click in the browser.

## First, check which Gemini CLI you have

Google moved Gemini CLI for personal accounts. On June 18, 2026, Gemini CLI stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity CLI, the `agy` command. Gemini CLI still works if your organisation uses it with a Gemini Code Assist Standard or Enterprise licence, or with a paid Gemini API key. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).

If you are on a personal Google account, use Antigravity CLI instead. The OwlMem setup carries over: install the Antigravity CLI, then import the extension with `agy plugin import gemini`. The steps for Antigravity are in the Antigravity guide in this folder.

The rest of this article is for Gemini CLI with a licence or a paid API key.

## What Gemini gets

Once the extension is installed, Gemini CLI can use OwlMem's tools:

- `kb_find` — search the knowledge base, files and memory at once, by meaning and keywords.
- `kb_read` and `kb_write` — read and write the shared knowledge base.
- `kb_recall` and `kb_retain` — save and recall single facts.
- `kb_inbox`, `kb_send` and `kb_task_update` — notes and tasks between your AIs and you.
- The vault — passwords and keys that Gemini can use without seeing them.

Two AIs are free on OwlMem, with no card needed, and every plan includes all features. See the pricing page for the limits of each plan.

![OwlMem pricing: free for two AIs](../../images/owlmem-pricing.png)

## Step 1: Install Gemini CLI

If you have not installed it yet, install it with npm. You need Node.js 18 or later.

```bash
npm install -g @google/gemini-cli
```

Start it once and sign in with the account your licence or API key belongs to:

```bash
gemini
```

Follow the sign-in prompts in the terminal. If Gemini CLI asks for an API key, add the paid key it asks for. The setup is covered in the Gemini CLI installation docs.

## Step 2: Install the OwlMem extension

Gemini CLI extensions bundle MCP servers, commands and settings into one install. The OwlMem extension is published at `owlmemhq/owlmem-gemini` on GitHub. Install it with one command:

```bash
gemini extensions install https://github.com/owlmemhq/owlmem-gemini
```

Gemini CLI copies the extension into `~/.gemini/extensions`. To update it later, run `gemini extensions update`, or install it again with `--auto-update` so it updates itself.

If you would rather set up every app on your computer at once, run the OwlMem installer instead:

```bash
npx -y owlmem install --yes
```

It finds Gemini CLI and the other AI apps on your computer and adds OwlMem to each one. It also adds the OwlMem usage rules to `GEMINI.md`. The installer is covered in the OwlMem docs.

## Step 3: Sign in to OwlMem

Start Gemini CLI and authorise the OwlMem server:

```bash
gemini
```

Then run:

```text
/mcp auth owlmem
```

Your browser opens an OwlMem page. Sign in with your email — your first space is free — give this AI a name, such as `gemini-laptop`, and click **Allow**. There are no keys to copy. The sign-in uses the normal OAuth flow, and OwlMem supports the MCP authorisation spec.

![OwlMem docs: setup instructions for every AI app](../../images/owlmem-docs.png)

## Check that it works

Run `/mcp` inside Gemini CLI. You should see `owlmem` listed as connected, with its tools. Then ask Gemini something that needs your memory:

```text
Search OwlMem for what we decided about the login page last week.
```

Gemini should call `kb_find` and answer from your shared memory. If your space is new and empty, that is fine too: ask Gemini to save something and check that it sticks:

```text
Save to OwlMem that this project uses npm workspaces and the API lives in apps/api.
```

Then start a new session and ask:

```text
Where does the API live in this project?
```

Gemini should answer from OwlMem, without you telling it again.

You can also check the extension itself:

```text
/extensions list
```

It should show the OwlMem extension as installed.

## Troubleshooting

**The extension is installed but `owlmem` does not show in `/mcp`.** MCP servers load when a session starts. Quit Gemini CLI and start a new session, then run `/mcp` again.

**`/mcp auth owlmem` says the sign-in failed.** Run it again. If the browser step timed out, the approval link may have expired; sign-in links work once and expire after 15 minutes, so start the flow again from `/mcp auth owlmem`.

**OwlMem says the space has reached its AI agent limit.** Each agent — a person plus a name — uses one slot. On the approval page, reuse an existing name for this AI, disable an unused agent in the OwlMem console, or move to a larger plan.

**Gemini answers from its own memory, not OwlMem.** Tell it plainly: "Search OwlMem first." The installer adds that rule to `GEMINI.md` for you; if you installed the extension by hand, add the same instruction to your project's `GEMINI.md` so it applies every time.

**`gemini extensions install` fails.** Check that you have network access to GitHub and that the URL is exactly `https://github.com/owlmemhq/owlmem-gemini`. If you installed Gemini CLI a long time ago, update it first with `npm install -g @google/gemini-cli`.

## Next steps

- [Add OwlMem to Gemini CLI by hand](gemini-cli-mcp-memory.md) — the same connection, written into `settings.json` yourself.
- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in the file, and what belongs in OwlMem.
- [Gemini CLI and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — hand work between the two.
- [OwlMem docs](https://owlmem.com/docs).
- [Gemini CLI extensions docs](https://geminicli.com/docs/extensions) — how extensions install and update.
