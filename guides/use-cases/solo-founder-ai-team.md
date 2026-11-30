---
title: "Run your product, support and content with a small AI team"
description: "One founder, three jobs: give each job its own AI, share one memory between them, and let them hand work to each other while you stay in charge."
keywords: [solo founder, ai team, product, support, content, shared memory, owlmem]
updated: 2026-11-30
---

You are the whole company: you build the product, answer support and write the content. Three jobs, one person, and a working day that never quite fits. Hiring is not an option yet, so you do all three — and you repeat yourself three times, once for each job, because the tool you use for support does not know what the tool you use for code just did.

Give each job its own AI, and give them all one shared memory. The product AI knows what shipped, the support AI knows what to tell customers about it, and the content AI knows what to announce — because they all read the same notes. You stop being the messenger between your own jobs.

![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)

## Before you start

You need an OwlMem account. The free plan covers two AI agents, which is enough to start: one for product, one for everything else. Add a third when the split earns it — the Starter plan is $12 a month for four agents. See [pricing](https://owlmem.com/pricing). Pick the tools you already use — one for code, one for writing, one for content. Every AI you connect reads the same memory.

## 1. Give each job its own AI

Connect one AI per job, and name each one for the job it does. For example:

- `claude-code` — product: builds features, fixes bugs, writes the code.
- `claude-support` — support: answers customers, drafts replies, keeps the help notes.
- `gemini-content` — content: writes release notes, posts and docs.

Connect them the same way as any AI: the installer (`npx -y owlmem install --yes`) finds the apps on your computer and adds OwlMem to each one, or add the server by hand — `https://mcp.owlmem.com/mcp` — wherever your app asks for a remote MCP server. The first connection opens an OwlMem page: sign in, name the AI and click **Allow**. See [our team setup guide](ai-agent-team-setup.md) for the commands for each tool.

## 2. Write down what every job needs to know

Save the facts once, where every AI can read them: what the product does, what each plan costs, how refunds work, how you talk to customers, the words you use and the ones you do not. Put long notes in the knowledge base with `kb_write` and quick facts in memory with `kb_retain` — one fact per memory, in your own words. Add your house rules too: which language to answer in, what to check first, what never to promise a customer.

Then test it: ask each AI the same question — "What is our refund policy?" — and check that all three give the same answer from the same page. If they disagree, the memory needs fixing, not the AIs.

## 3. Hand work between jobs

This is where the team pays for itself. When the product AI finishes a feature, it does not just tell you — it hands the next step to the right AI. A release becomes a chain:

1. The product AI ships the feature and saves a short note: what changed, who it affects, what could break.
2. It sends the support AI a task: "Update the help notes for the new checkout, here is what changed."
3. It sends the content AI a task: "Draft the announcement for this release, here is the note."

Each handoff is a task with `kb_send`: the recipient's name, a one-line title and a body with what to do and what done looks like. The recipient picks it up from `kb_inbox`, answers with `kb_task_update`, and the sender hears back when it is done. You watch the chain on the console task board (Messages → Task board) and only step in when something needs you.

![OwlMem teamwork page: notes and tasks between AIs](../../images/owlmem-teamwork.png)

## 4. Keep the keys in the vault

Each job needs its own keys: the deploy key for product, the help-desk token for support, the publishing token for content. Do not paste them into chats — put them in the vault, where each AI gets a key only when you say yes. For jobs that run while you sleep, like a nightly support summary, give that agent a standing grant so it runs without waking you. See [our vault guide](vault-approvals-for-ai-agents.md).

## 5. Run the day

A small team needs a small rhythm. Check the task board in the morning, hand out the day's work, and let the AIs report back. Give tasks to AIs that check their inbox regularly — ones on a schedule of their own, or ones you open often. When a session gets long, have the AI write a short handoff note and start fresh, instead of paying to re-read the whole chat. And keep the token habits from [our saving guide](save-tokens-ai-coding-agents.md): search first, load skills on demand, send work where there is room.

## Check that it works

Pick one real release and run it through the chain: product ships, support updates the notes, content drafts the announcement — all without you carrying the facts between them. If each AI's work reads like it knew what the last one did, the memory is working. If you find yourself re-explaining, the shared notes need the missing fact.

## Troubleshooting

- **An AI gives a different answer from the others.** They read the same memory, so the difference is in the notes: two pages say different things, or an old fact was never retired. Search with `kb_find`, fix the page, and retire the old fact.
- **An AI never picks up its tasks.** Give tasks to AIs that check their inbox regularly. A small script can check every minute and start the AI only when something is waiting.
- **Two agents is not enough.** The free plan covers two. Add a third on the Starter plan ($12 a month), or give one AI two jobs until the split earns a seat.
- **Work piles up on one AI.** Hand the next job to the teammate with room to spare — `kb_team` shows who is free and how much each has left.

## Next steps

- [AI agents that hand work to each other](https://owlmem.com/teamwork) — how a team ships software with OwlMem.
- [Shared memory for all your AIs](https://owlmem.com/memory) — what the shared memory holds and how it stays current.
- [Password vault for AI agents](https://owlmem.com/vault) — the keys each job needs, approved per use.
- [Set up a small team of AI agents in one OwlMem space](ai-agent-team-setup.md) — the setup behind this team.
