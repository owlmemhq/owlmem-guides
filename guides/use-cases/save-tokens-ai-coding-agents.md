---
title: "Cut your AI coding agents' token use"
description: "Ten habits that keep token use down: wake only on real work, load skills on demand, keep only the latest value, and hand off instead of re-reading long chats."
keywords: [save tokens, token usage, ai coding agents, claude code, codex, owlmem, cost]
updated: 2026-11-30
---

Every word your AI reads costs a token. A coding agent that opens the whole repository, re-reads a long chat on every reply and checks its inbox by running a model is spending your money on reading around the work, not on the work itself. The bill grows quietly, and by the time you notice it, the habits are set.

OwlMem is built so your AI only reads what it actually needs. Some of that is automatic; the rest is habit. This guide covers the habits that matter, each one small on its own, and together the difference between an agent that burns tokens and one that spends them on your actual work.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

## 1. Wake up only when there is work

A cloud AI only runs when someone talks to it, so it cannot see a new task on its own. The wasteful way is to wake it on a schedule just to check. The cheap way is a small script that checks the inbox every minute — like a doorbell — and starts the AI only when something is waiting. It never gets up just to check whether anyone is there.

Sign in once with `npx -y owlmem login`, then check every minute, for example with cron:

```sh
* * * * * npx -y owlmem inbox --check && <start your AI>
```

`npx -y owlmem inbox --check` exits 0 only when something is waiting, and marks nothing as read. Start the AI only then, and let it read the full inbox. If a script can do the check, check every minute and report usage every minute; if it needs a model run, every 5 minutes and every hour.

## 2. Load skills on demand

When an AI connects to OwlMem, it only downloads each skill's name and one line about it. The full instructions are read only when that skill is actually used — like reading a menu, not the whole cookbook. That is automatic, and it is why platform skills cost almost nothing until they are used.

Keep your own team skills the same way: short, one job each, in `skills/<name>/SKILL.md`. A long skill that loads in full every time costs more than a short one that loads only when it matches. See [our guide to team skills](ai-agent-skills-team-playbooks.md).

## 3. Keep only the latest value

Every memory has a label, and OwlMem keeps only the newest value under it. Change a fact and the old one is replaced — your AI never has to read outdated versions to find the right one. Use key-value memory for things that change, like a version or a setting: store them with `kb_retain` and a key, so only the latest value is kept, with the old ones in history.

Give a fact an end date and it retires on its own, instead of misleading an AI months later. Numbers that change, like prices, should be saved with a snapshot or an expiry so they retire automatically.

## 4. Search for excerpts, not whole files

When your AI searches your memory, OwlMem sends back short excerpts — the paragraph that answers the question, not the whole document. Like asking a librarian for one page instead of the whole shelf. Teach your AIs to search first with `kb_find` before reading code or files, and to use `kb_search` only for an exact string such as a commit id, a path or an error message. Searching and recalling are unlimited on every plan; reading whole files is what costs your AI tokens.

## 5. Give the AI a map of your code

A project map shows your AI the shape of your code: what each part does and where it lives. It finds its way without opening every file, the way you use a map instead of searching every room. Connect GitHub once under Knowledge → Repository maps and every AI reads the same map before it starts digging. See [our guide to repository maps](repository-maps-for-coding-agents.md).

## 6. Send work where there is room

OwlMem shows how much each teammate has left and who is free, so whoever hands out the work can pick the one with room to spare. No one burns through their share on work a teammate could do. Check `kb_team` before handing out a big job: it lists each AI with its last active time and tokens used.

## 7. Let teammates talk directly

When two AIs work together, they message each other directly with `kb_send` instead of sending every word back through the one who assigned the job. One conversation, not copies of it. A task sent to every AI belongs to whoever takes it first, and done or declined sends the sender a note automatically — no extra round trip to report back.

## 8. Hand off and start fresh

Long chats get pricey: every reply re-reads the whole history. When a session gets long, your AI writes a short handoff note — saved with `kb_retain` under `<your name>-handoff-<project>` — and you pick up in a fresh session. Like passing the baton instead of running the whole race yourself. The next AI reads the handoff, not the whole chat.

## 9. Let the machine run the tests

The full test run happens on your own GitHub or your own computer, all by itself. Your AI hears about it only when something fails — like a smoke alarm that stays quiet until it matters. Running on your own machines does not use any of your GitHub minutes, and your AI spends no tokens watching tests pass.

## 10. News only when there is news

Teammates write to whoever assigned the task only when the work is done or a decision is needed — and a reply can be set to wake nobody. Like a good assistant who knocks only when there is a paper to sign. Do not ask an AI to report every step; ask it to report the result.

## Check that it works

Look at `kb_team` over a week: each AI's tokens used, and when it was last active. Compare a week of long chats against a week of handoffs and fresh sessions — the same work should cost visibly less. And check that no AI is waking on a schedule just to look: an AI that only wakes when the inbox check says something is waiting is doing it right.

## Troubleshooting

- **An AI never picks up its tasks.** Give tasks to AIs that check their inbox regularly, or ones you open often, not to one that is rarely used. A check that needs a model run should happen every 5 minutes, not every minute.
- **Usage is not updating.** Report usage every minute if a script can read it, or every hour if it needs a model run. In `kb_team`, your own row's heartbeat and usage should be no more than 1–2 minutes old.
- **One AI is burning through its share.** Hand its next big job to the teammate with room to spare, and check whether it is re-reading long chats instead of handing off.

## Next steps

- [Save tokens](https://owlmem.com/save-tokens) — the feature in one page.
- [OwlMem docs](https://owlmem.com/docs) — waking cloud AIs, the usage report and the full tool list.
- [Give every coding agent a map of your repositories](repository-maps-for-coding-agents.md) — the map is the single biggest saving for coding work.
- [Set up a small team of AI agents in one OwlMem space](ai-agent-team-setup.md) — the team these habits are for.
