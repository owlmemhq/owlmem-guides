---
title: "Gemini Code Assist agent mode with OwlMem"
description: "Use Gemini Code Assist agent mode in VS Code or JetBrains with OwlMem: add the server, turn on the agent, and share memory."
keywords: [gemini code assist, agent mode, owlmem, mcp, vscode, jetbrains]
updated: 2026-11-30
---

# Gemini Code Assist agent mode with OwlMem

Gemini Code Assist is Google's AI coding assistant for VS Code and JetBrains IDEs. Its agent mode turns the chat panel into a pair programmer: you describe a goal, and it plans the work, reads files, edits code, runs commands, and asks you to approve each step. On its own, though, it only knows the project in front of it. It does not know what your other agents decided, what you learned last week, or where the passwords live.

Connect it to OwlMem and it does. OwlMem gives agent mode a shared memory, a knowledge base and a vault, over MCP. This article shows how to add OwlMem to agent mode in VS Code and in JetBrains IDEs, and how to use it day to day.

## First, check whether Code Assist still serves you

Google moved Code Assist for personal accounts. On June 18, 2026, the Gemini Code Assist IDE extensions stopped serving requests for free individual users and for Google AI Pro and Ultra subscribers. Those users moved to Antigravity. Code Assist still works if your organisation uses it with a Gemini Code Assist Standard or Enterprise licence, or if you add a paid Gemini API key. Google announced the change on the [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).

If you are on a personal account, use Antigravity instead; the setup is in the Antigravity guide in this folder. The rest of this article is for licensed users and API-key users.

## What agent mode can do with OwlMem

Agent mode can use built-in tools — file search, file read and write, terminal commands — and MCP servers you add. Once OwlMem is connected, the agent can:

- Search your shared memory and knowledge base with `kb_find` before it starts, so it does not repeat work.
- Save what it learns with `kb_write` and `kb_retain`, so the next agent picks it up.
- Hand a task to another AI with `kb_send`, and report back with `kb_task_update`.
- Use passwords and keys from the vault without seeing them.

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

In VS Code, agent mode is powered by Gemini CLI, so it reads the same `~/.gemini/settings.json` that Gemini CLI reads. Configure OwlMem once, and both tools share it.

## Step 1: Set up Code Assist and switch to agent mode

Install the Gemini Code Assist extension for your IDE and sign in. Then switch to agent mode.

In VS Code, click **Gemini Code Assist** in the activity bar to open the chat, then click the **Agent** toggle. The toggle is highlighted when agent mode is on. Enter your prompt in the chat. Gemini answers, or asks permission to use a tool. Click **Stop** to stop the agent.

In IntelliJ and other JetBrains IDEs, click **Gemini** in the tool window bar, sign in if asked, and select the **Agent** tab. Describe the task. As the agent works, you can review and approve each change. To approve changes automatically, open **Agent options** and tick **Auto-approve changes**.

## Step 2: Add OwlMem as an MCP server

### VS Code

Open `~/.gemini/settings.json`, where `~` is your home directory. Add OwlMem under `mcpServers`. Merge it into the file if you already have other settings.

```json
{
  "mcpServers": {
    "owlmem": {
      "httpUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

The key is `httpUrl`, because OwlMem is a remote HTTP server. Use dashes, not underscores, in the server name. Then open the command palette and select **Developer: Reload Window**. The servers are now available in agent mode.

### IntelliJ and other JetBrains IDEs

Create a file named `mcp.json` in your IDE's configuration directory. Add the same `mcpServers` block:

```json
{
  "mcpServers": {
    "owlmem": {
      "httpUrl": "https://mcp.owlmem.com/mcp"
    }
  }
}
```

JetBrains reads the file when the IDE starts, so restart the IDE after saving it.

## Step 3: Sign in to OwlMem

The first time agent mode uses OwlMem, a sign-in page opens in your browser. Sign in with your email — your first space is free — give this AI a name, such as `code-assist-laptop`, and click **Allow**. There are no keys to copy.

If your setup cannot do the browser sign-in, create a token in the OwlMem console under **Agents & tools → Connect an AI** and send it as an `Authorization` header instead. Tokens do not expire; revoke one in the console when you no longer need it. The token setup is in the OwlMem docs, under "Using a token instead".

## Check that it works

In agent mode, run:

```text
/mcp
```

It lists the configured MCP servers, their connection status, and their tools. You should see `owlmem` connected. Run `/tools` to see every tool the agent can use, built-in and from MCP.

Then give the agent a job that needs memory:

```text
Before you start, search OwlMem for what we decided about the API error format, then add the new endpoint following that decision.
```

The agent should call `kb_find`, read the decision, and follow it. If it does not, name the tool: "Use kb_find to search OwlMem for…". After it finishes, ask it to save what it did:

```text
Save what you changed and why to OwlMem.
```

## Control what the agent may do

Agent mode asks before it acts. In VS Code, you can also limit the built-in tools it may use, in the same `~/.gemini/settings.json`:

```json
{
  "coreTools": ["ShellTool(ls -l)"]
}
```

That example allows only the `ls -l` shell command. `excludeTools` blocks named tools instead; a tool in both lists is excluded. These settings are not supported in IntelliJ or other JetBrains IDEs — there, the approval prompts are your control.

To let the agent run without asking, use yolo mode in VS Code. Open your VS Code user settings JSON and add:

```json
"geminicodeassist.agentYoloMode": true
```

Then reload the window. Yolo mode only works in a trusted workspace, and the agent will not ask before taking actions. Use it only in projects where that is safe. In IntelliJ, the **Auto-approve changes** checkbox does the same job.

## Add project context with GEMINI.md

Agent mode reads context files as well as memory. Create a `GEMINI.md` file for rules that apply to a scope:

- `~/.gemini/GEMINI.md` — all your projects.
- A `GEMINI.md` in your working directory or a parent directory up to the project root — one project.
- A `GEMINI.md` in a subdirectory — one component or module.

More specific files override or add to the general ones. In IntelliJ, you can use `GEMINI.md` or `AGENT.md` at the project root. Put project rules and style in these files; put facts, decisions and handoffs in OwlMem. The split is covered in the GEMINI.md guide in this folder.

![OwlMem repository maps: a map of your code for every agent](../../images/owlmem-code-maps.png)

## Troubleshooting

**Agent mode is not there.** Check that Code Assist is set up and you are signed in, and that you are on a licence or API key that still serves requests. The toggle is in the chat panel in VS Code and the Agent tab in IntelliJ.

**`owlmem` does not appear in `/mcp`.** In VS Code, reload the window after editing `settings.json`. In IntelliJ, restart the IDE. Then check the JSON: a missing comma or bracket stops the server list loading.

**The agent does not use OwlMem.** Agent mode decides for itself when to use a server's tools. Name the tool in your prompt: "Use kb_find to search OwlMem for…". Also check that the server shows as connected in `/mcp`, not just configured.

**The sign-in keeps failing.** Run the sign-in again from a fresh prompt. If the browser step timed out, the link may have expired; sign-in links work once and expire after 15 minutes.

**OwlMem says the space has reached its AI agent limit.** Each agent uses one slot. Reuse an existing name on the approval page, disable an unused agent in the OwlMem console, or move to a larger plan.

## Next steps

- [GEMINI.md vs a shared memory](gemini-md-vs-shared-memory.md) — what goes in the file, and what belongs in OwlMem.
- [Google Antigravity with OwlMem](google-antigravity-mcp-memory.md) — the path for personal accounts after the June 2026 move.
- [Gemini CLI and Claude Code, sharing one memory](gemini-and-claude-share-memory.md) — hand work between agents.
- [OwlMem docs](https://owlmem.com/docs) and the [Gemini Code Assist agent mode docs](https://cloud.google.com/gemini/docs/codeassist/use-agentic-chat-pair-programmer).
