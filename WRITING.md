# Writing rules for OwlMem guides

These rules apply to every article in this repository.

## Facts come from sources, not from memory

- **OwlMem facts**: check them against [owlmem.com/llms.txt](https://owlmem.com/llms.txt), [owlmem.com/docs](https://owlmem.com/docs), the setup guide [mcp.owlmem.com/install](https://mcp.owlmem.com/install) and the topic pages it links to (teamwork, memory, skills, vault, code-maps, switch-ai, save-tokens, compare, pricing, faq). The plugins [owlmemhq/owlmem-claude](https://github.com/owlmemhq/owlmem-claude) and [owlmemhq/owlmem-gemini](https://github.com/owlmemhq/owlmem-gemini) and the npm package `owlmem` are also sources. Don't invent features, limits, prices or tool names. If something isn't in those sources, leave it out.
- **Other tools' facts** (how Cursor adds an MCP server, where Codex keeps its config, and so on): check them against that tool's **official docs** at the time you write, and link the page. If the tool can't connect to a remote MCP server with OAuth, say so plainly and show the workaround the docs support (for example a local MCP proxy), or skip the tool and tell the coordinator.
- No made-up numbers, benchmarks, quotes, testimonials or customer stories. No claims about competitors beyond what their own docs say.

## Describe OwlMem in detail, but not how it is built

- Explain OwlMem fully from the user's side: what it does, who it is for, what problems it solves, how to set it up, what each feature looks like in daily use (shared memory, knowledge base, notes and task handoff between agents, threads, the vault and its per-use approval, skills, repository maps, importing memory from other AIs, export, plans), and what the user gets out of it.
- **Do not describe the core technology.** No internals: how storage, search, ranking, sync, embeddings or encryption are implemented, which databases, models, servers, hosting or open-source components are used, internal architecture, internal tool names beyond the public MCP tool names in the docs, or anything about OwlMem's own infrastructure. Say what a feature does for the user, not how it works inside. Where the public site states a user-facing guarantee (for example that the vault is end-to-end encrypted, or that code is never run or sent to a model), you may repeat that guarantee in the site's words, with no further detail.

## Shape of an article

- English. Plain words; short sentences; explain any term a newcomer wouldn't know.
- One file per article: `guides/<folder>/<slug>.md`, slug in lowercase-kebab-case and keyword-led (e.g. `cursor-mcp-memory.md`).
- Front matter at the top:

```yaml
---
title: "Give Cursor a memory that Claude Code can read too"
description: "One or two sentences, under 160 characters, with the main keyword."
keywords: [cursor, mcp, memory, claude code, owlmem]
updated: 2026-11-30
---
```

- 800–1800 words. Start with the problem the reader has, in one or two short paragraphs; then numbered steps with exact commands and config; then "Check that it works"; then "Troubleshooting" (only real, documented issues); then "Next steps" with 2–4 links to other guides here or owlmem.com pages.
- Every article links to [owlmem.com](https://owlmem.com) at least once and to the official docs of every other tool it names.
- Screenshots aren't needed. Code blocks need a language tag.
- No mention of any business other than OwlMem and the tools being covered.

## Workflow

- Work on your own branch (`guides-<folder>`), only inside your own folder. Don't touch `README.md`, `WRITING.md` or other folders.
- Add `guides/<folder>/README.md`: a one-line intro and a list of your articles with one-line descriptions.
- Open one pull request for your folder. The coordinator reviews and merges.
