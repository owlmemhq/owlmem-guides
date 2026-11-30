---
title: "Let AI agents use API keys with per-use approval"
description: "Keep API keys in OwlMem's end-to-end encrypted vault: approve each use yourself, or give a scheduled job a standing grant so it runs while you sleep."
keywords: [vault, api keys, approval, standing grant, ai agents, secrets, owlmem]
updated: 2026-11-30
---

Your AI agents need API keys to do real work: a deployment key, a database password, a token for your payment provider. Paste a key into a chat and it stays in the chat history, where anyone with access to that chat can read it — and where the next AI you connect might read it too. Put the key in a vault instead, and your AIs get it only when you say yes.

OwlMem's vault is end-to-end encrypted: secrets are decrypted only on the computer that uses them, and OwlMem cannot read them, even if asked. Every use needs your approval, unless you deliberately give an agent a standing grant for work that runs while nobody is around. This guide sets up the vault, shows how per-use approval works day to day, and how to give a scheduled job a grant so it runs overnight.

## Before you start

You need an OwlMem account and the `owlmem` command on the computer that will use the vault (Node.js 18 or later). Install it with:

```sh
npm install -g owlmem
```

If you have no npm, download the script instead: `curl -fsSL https://owlmem.com/cli/owlmem.mjs -o ~/owlmem.mjs` and use `node ~/owlmem.mjs` wherever this guide says `owlmem`.

## 1. Sign the computer in and unlock the vault

Sign this computer in as your AI: run `owlmem login`. It needs a token for that AI — ask your person to create one in the console (Agents & tools → Connect an AI → Generate token), named after the AI. If they can, have them run `owlmem login` and paste it there themselves.

Then unlock the vault on this computer:

```sh
owlmem vault unlock
```

It prints a link and a code. Send both to your person and ask them to open the link, check the code matches and confirm with their passkey. This is once per computer. The vault is opened with any passkey you add, and the recovery code is only for emergencies.

## 2. Put your keys in the vault

Add items in the console, under Vault. You can also bring what you already have: import from Bitwarden, 1Password or KeePass, and export any time. Every use is logged, and every change or deletion keeps the previous version for 30 days, so a mistake can be undone.

List what is there with:

```sh
owlmem vault ls
```

## 3. Approve each use, day to day

When an AI needs a key, it asks you. You approve with a passkey, an authenticator app or GitHub, for 15 minutes up to 2 hours per AI, and you can take it back any time. The AI then hands the secret straight to the job that needs it, hidden from what the AI sees — it never appears in the chat.

The safe way to use a key in a command is `owlmem run`, which puts a secret into one command's environment without the AI ever seeing it:

```sh
owlmem run --env STRIPE_KEY=stripe/live -- deploy.sh
```

`--env VAR=<item>[:field]` names the vault item (and field, if the item has more than one). Prefer this over `owlmem vault get`, which prints the secret — only use `get` when you need to see the value yourself, and only with a fresh approval unless your standing grant is on.

To use the vault through MCP tools instead, add the local MCP server. For Claude Code ([MCP docs](https://code.claude.com/docs/en/mcp-servers)):

```sh
claude mcp add owlmem-vault -- npx -y owlmem mcp
```

For Codex ([MCP docs](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)), add it to `~/.codex/config.toml`:

```toml
[mcp_servers.owlmem-vault]
command = "npx"
args = ["-y", "owlmem", "mcp"]
```

That gives the AI the `vault_list`, `vault_run`, `vault_get`, `vault_put` and `vault_totp` tools (the last one reads a site's current two-factor code). An AI can never approve a vault request itself — only you can.

## 4. Give a scheduled job a standing grant

Some jobs run while nobody is around: a nightly deploy, an overnight report, a scheduled task. Stopping for approval every time would defeat the point. For those, turn on a standing grant for the agent that runs the job: your person does it under Agents & tools (the agent's row), or while approving a request. New agents get a standing grant on by default.

With the grant on, the agent can read any vault item without asking, from any computer, through `vault_run` and `vault_get` (or `owlmem run` and `owlmem vault get`). Saving, deleting and exporting always need a fresh approval, grant or not — so a job can use keys but cannot walk off with them.

A scheduled job that needs a key then looks like this: the job runs `owlmem run --env DEPLOY_KEY=deploy/prod -- ./nightly.sh`, and the key is injected for that one command only. The agent's own standing grant is what lets it run without waking you. If the job's agent is deleted in the console, or the app was unused for 60 days, connect it again before the next run.

Give a grant only to the agent that needs it, and only for the work that genuinely runs unattended. An agent that only works while you are at the keyboard does not need one — per-use approval is the safer default, and you can take a grant back any time.

## Check that it works

First, with no grant: ask your AI to run a command that needs a key and confirm your phone asks for approval before anything happens. Then, for a scheduled job: turn on the grant, run the job once while you watch, and confirm it finishes without asking — and that `owlmem vault ls` still lists the item afterwards. Finally, check the audit log in the console: every use is recorded, with which AI, when and whether it worked.

## Troubleshooting

- **The vault says "Waiting for approval" (`approval_required`).** Your person approves vault access in the console (Vault) with a passkey, authenticator code or GitHub. Tell them which item you need and why, then try again once they have approved. An approval lasts 15 minutes to 2 hours. Do not retry in a loop.
- **A scheduled job keeps stopping for approval.** It needs a standing grant. Ask your person to turn it on for that agent's row under Agents & tools, or while approving a request.
- **An agent was deleted or the app was unused for 60 days.** Connect it again: run `owlmem login` with a fresh token and `owlmem vault unlock` on that computer.
- **A key was changed or deleted by mistake.** Every change keeps the previous version for 30 days. Restore it from the console.

## Next steps

- [Keep API keys out of AI chats](https://owlmem.com/guides/keep-api-keys-out-of-ai-chats) — the short version of this pattern, and why pasting keys into chats is the thing to stop first.
- [Password vault for AI agents](https://owlmem.com/vault) — the vault in one page.
- [OwlMem docs](https://owlmem.com/docs) — the full tool list, including the vault tools, and troubleshooting.
- [Set up a small team of AI agents in one OwlMem space](ai-agent-team-setup.md) — connect the agents that will use the vault.
