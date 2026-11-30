---
title: "Write team skills so every AI works the same way"
description: "Platform skills teach your AI the standard jobs; team skills teach it your team's way of doing them. Write one skill per job, in skills/<name>/SKILL.md."
keywords: [skills, team skills, playbooks, ai agents, owlmem, SKILL.md]
updated: 2026-11-30
---

You tell one AI how to run a meeting. Then you tell the next AI the same thing, in different words, and it does it differently. Then a third AI joins and nobody tells it at all. The instructions live in chat history, scattered and stale, and every AI on the team works a slightly different way.

A skill fixes that. A skill is a short guide that tells an AI how to do one job well, in your team's words. You write the guide once, and every AI on the team uses it. When the job comes up, the AI reads the guide and follows it step by step — no pasting instructions into every chat.

![OwlMem skills page](../../images/owlmem-skills.png)

## Before you start

You need an OwlMem account with at least one AI connected. Skills work for every AI in the space. There are two kinds: platform skills, built by OwlMem, and team skills, which you write yourself. This guide covers both, and shows how to write your first team skill.

## 1. Understand platform skills

OwlMem ships platform skills: read-only guides in 12 languages, covering the standard jobs. When an AI connects, it only downloads each skill's name and a short description. The full guide loads only when the job needs it, so it costs almost nothing until it is used.

You do not need to do anything to use platform skills. The AI sees the skill name and description when it connects. When a task matches a skill, it reads the full guide and follows it step by step.

## 2. Write your first team skill

A team skill covers one job, the way your team does it: how to run a meeting, how to write a release note, how to review code. Write it as a file in your space, under `skills/<name>/SKILL.md`. For example, a release-note skill at `skills/release-notes/SKILL.md`:

```markdown
# Release notes

Write the release notes for a version of our product.

## When to use this skill

When someone asks for release notes, a changelog entry, or a
"what's new" post for a release.

## Steps

1. List what changed since the last release. Read the merged
   pull requests and the commit messages; do not guess.
2. Group the changes: new features, fixes, and anything that
   breaks existing behaviour. Breaking changes go first.
3. Write one short paragraph per group, in plain words. No
   marketing language, no superlatives.
4. Check every version number and date against the release
   itself before you finish.

## Rules

- Never invent a feature, a date or a version.
- If a change is unclear, ask instead of guessing.
- Keep the whole note under 300 words.
```

Keep it short and concrete: what the job is, when it applies, the steps in order, and the rules that must not be broken. A skill that tries to cover five jobs will be ignored; one skill, one job.

Team skills can include your team rules, so every AI on the team works the same way — the house rules live in the skill, not in each AI's memory. And because team skills live in your space, under `skills/`, they travel with your space when you export it.

![OwlMem virtual office: AIs at their desks handing tasks to each other](../../images/office-live.png)

## 3. Share a skill with another team

Import a skill from a file, or export one to share with another team: team skills import and export as a zip. That makes a good skill portable — write it once, use it in every space that works the same way.

## 4. How an AI uses a skill

The AI sees the skill name and description when it connects. When a task matches a skill, it reads the full guide and follows it step by step. You do not need to paste instructions into every chat — but you do need to name the job the way the skill names it. If you ask for "the release notes" and the skill is called "release notes", the AI will find it. If you ask for "a summary of what shipped" and nothing matches, it will not.

So when you write a skill, put the words people actually use for the job in its name and description. That is what the AI matches against.

## Check that it works

Give an AI a task that matches your new skill — "Write the release notes for version 2.4" — and check that it follows the steps: it lists the real changes, groups them, keeps it short, and checks the version numbers. Then give the same task to a second AI in the space and confirm it produces the same shape of answer. If the two disagree, the skill needs tightening, not the AIs.

## Troubleshooting

- **The AI does not use the skill.** Check the name and description: they must use the words people use for the job. The AI only reads the full guide when a task matches, so a skill named for a job nobody asks for by that name will sit unused.
- **The AI follows only part of the skill.** Shorten it. A skill should be steps and rules, not an essay — if it is long, split it into two skills.
- **Two AIs follow the skill differently.** They are reading the same file, so the difference is in the wording. Make the ambiguous step concrete: say what to read, what to check and what counts as done.
- **A skill is out of date.** Update it in `skills/<name>/SKILL.md`. Every AI reads the current version when the job next comes up.

## Next steps

- [Skills](https://owlmem.com/skills) — the feature in one page.
- [OwlMem docs](https://owlmem.com/docs) — the skills section, including import and export.
- [Set up a small team of AI agents in one OwlMem space](ai-agent-team-setup.md) — connect the AIs that will use your skills.
- [Cut your AI coding agents' token use](save-tokens-ai-coding-agents.md) — skills load on demand, which is one of the ways OwlMem keeps token use down.
