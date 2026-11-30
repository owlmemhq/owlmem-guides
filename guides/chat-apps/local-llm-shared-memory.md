---
title: "Local models, one shared memory: Ollama and llama.cpp with OwlMem"
description: "Run local models in an MCP-capable chat app and connect OwlMem, so they share one memory with your cloud agents."
keywords: [ollama, llama.cpp, local llm, mcp, memory, owlmem, lm studio, open webui]
updated: 2026-11-30
---

Local models are private, free to run, and always available — but they live in a bubble. The model on your GPU knows nothing about your projects, while your cloud agents know plenty and remember none of it between tools. Every app keeps its own memory, and none of it crosses over.

[OwlMem](https://owlmem.com) is one shared memory for all your AI agents, reached over MCP (Model Context Protocol, the open standard that lets an app hand tools to a model). The pattern in this guide is simple: run your local model inside a chat app that can host MCP servers, connect that app to OwlMem, and the local model reads and writes the same memory as your cloud agents. A decision your coding assistant records in the morning is recallable by a local model in the afternoon — and the other way round.

![OwlMem switch-AI page: switch AIs without losing memory](../../images/owlmem-switch-ai.png)

## The pieces, honestly

Three different jobs are involved, and it helps to keep them apart:

- **The model runtime** runs the model. Ollama and llama.cpp's `llama-server` do this. Both support tool calling — Ollama documents it in its [tool calling guide](https://docs.ollama.com/capabilities/tool-calling), and llama.cpp documents OpenAI-style function calling for `llama-server` in its [function calling docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md) — but a runtime alone doesn't connect to MCP servers.
- **The chat app** is the MCP host: it connects to MCP servers and hands their tools to the model. LM Studio, Open WebUI and Msty Studio all do this, and each can use local models.
- **OwlMem** is the shared memory itself: a knowledge base of Markdown pages plus short facts an AI can recall by meaning, with notes and task handoff between agents and an end-to-end encrypted vault you approve per use. We can't see your conversations; an AI saves something only when it calls a save tool. See the [OwlMem docs](https://owlmem.com/docs).

![OwlMem memory page: one shared memory for every agent](../../images/owlmem-memory.png)

So the recipe is: pick a chat app, point it at your local model, add OwlMem as an MCP server, and sign in (or use a token) once. The three setups below are the documented routes.

## Route 1: LM Studio (local models built in)

LM Studio runs local models itself and has acted as an MCP host since 0.3.17. The short version:

1. Load a model that supports tool calling.
2. In a chat, open the **Program** tab in the right-hand sidebar and choose **Install > Edit mcp.json**.
3. Add OwlMem as a remote server with a token header (LM Studio's docs show remote servers authenticated this way, and don't describe an OAuth sign-in for them):

```json
{
  "mcpServers": {
    "owlmem": {
      "url": "https://mcp.owlmem.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_OWLMEM_TOKEN>"
      }
    }
  }
}
```

Create the token in the OwlMem console under **Agents & tools → Connect an AI** (tokens start with `om_`). Save the file and LM Studio loads the server. The full walkthrough, including the OAuth bridge alternative, is in [LM Studio + OwlMem](./lm-studio-mcp-memory.md).

## Route 2: Open WebUI + Ollama

Open WebUI connects to Ollama for models and to MCP servers for tools, which makes it a natural home for local models with shared memory.

1. Make sure Open WebUI can reach your Ollama instance. It tries to connect automatically; manage the connection under **Settings > Connections** (admin section), **Manage Ollama API Connections**. In Docker, the usual URL for Ollama on the host is `http://host.docker.internal:11434`. Details: [Open WebUI's Ollama guide](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-ollama/).
2. Pick an Ollama model with tool support — Ollama lists them under the tools category on its models page, and its [tool calling docs](https://docs.ollama.com/capabilities/tool-calling) show how tool calls flow through its API. Open WebUI warns that MCP "does not improve the model's ability to use them", so this choice matters more than any setting.
3. Add OwlMem as a tool server: **Settings > Integrations** (admin) → **External Tool Servers** → **+ Add Connection**, **Type: MCP (Streamable HTTP)**, URL `https://mcp.owlmem.com/mcp`, **Auth: OAuth 2.1**, then **Register Client** and **Save**. Set a stable `WEBUI_SECRET_KEY` first, or OAuth tokens break on restart.
4. In a chat, enable the OwlMem tool from the **+** menu and finish the OwlMem sign-in once.

The full walkthrough is in [Open WebUI + OwlMem](./open-webui-mcp-memory.md).

## Route 3: llama.cpp behind a chat app

`llama-server` exposes an OpenAI-compatible HTTP API and, started with `--jinja`, supports OpenAI-style function calling, with native handlers for common model families (Llama 3.1/3.2/3.3, Hermes, Qwen 2.5, Mistral Nemo and others) plus a generic fallback. Chat apps that accept an OpenAI-compatible endpoint can therefore use a llama.cpp model while hosting MCP themselves — for example, Msty Studio documents connecting models served by Ollama, LM Studio "or another compatible endpoint" as external model servers, and then connects MCP servers through its Toolbox. The steps mirror Route 2: start `llama-server` with your model, add it as the chat app's model source, add OwlMem as the MCP server, and sign in once.

Whichever route you pick, the OwlMem side is identical: the same server address, the same sign-in, the same space. That is the point — your local model and your cloud agents end up as teammates in one space, each visible in the console under **Agents & tools → Agents**, able to leave each other notes and tasks with `kb_send` and pick them up from `kb_inbox`.

## What shared memory looks like day to day

![OwlMem virtual office: each AI at its desk, paper planes for tasks handed between AIs](../../images/office-live.png)

- Your cloud coding assistant finishes a refactor and saves the why as a page with `kb_write`. That evening, your local model answers questions about the codebase from that page instead of guessing.
- You tell the local model a preference once — *Remember in OwlMem that I deploy on Fridays* (`kb_retain`) — and every other connected AI recalls it with `kb_find` in later sessions.
- A cloud agent hands a research task to the space with `kb_send`; the local model picks it up from its inbox, does the reading offline, and writes the summary back as a page.

## Check that it works

1. In your local-model chat, say: *Remember in OwlMem that this project pins Node 22.* The model should call `kb_retain` and confirm the save.
2. Start a new chat and ask: *What Node version does this project use?* The model should search with `kb_find` and answer from memory.
3. Now ask a cloud agent connected to the same OwlMem space the same question. If it answers from the fact your local model saved — and your local model can recall a fact the cloud agent saved — the memory is genuinely shared, not just connected.

## Troubleshooting

- **The model never calls the tools**: tool calling is a model capability, and small models are unreliable at it. Choose a model with documented tool support (Ollama's tools category, or a llama.cpp model family with a native handler), and keep requests to one lookup at a time.
- **Malformed tool calls**: also a small-model symptom. Try a larger or tool-tuned model before changing any connection settings.
- **Replies slow down or context overflows**: LM Studio's docs warn that tool-heavy servers can bog down local models. A small context window fills fast — prefer models with more room, and ask for one search at a time.
- **401 Unauthorized from OwlMem**: with OAuth, redo the sign-in in the chat app; with a token, it was revoked or mistyped. Creating a new token for the same AI name in the OwlMem console replaces the old one at once.
- **Open WebUI can't reach Ollama in Docker**: use `http://host.docker.internal:11434` for Ollama on the host, per Open WebUI's connection tips.
- **Sign-in email doesn't arrive**: check spam for mail from `hello@owlmem.com`; links work once and expire after 15 minutes.

## Next steps

- [LM Studio + OwlMem](./lm-studio-mcp-memory.md) — the full `mcp.json` walkthrough.
- [Open WebUI + OwlMem](./open-webui-mcp-memory.md) — native MCP, OAuth 2.1 and the mcpo proxy explained.
- [Persistent memory across MCP clients](https://owlmem.com/guides/persistent-memory-mcp-clients) — connect Grok Build (formerly Cursor) and your other MCP clients to the same space.
- [OwlMem docs](https://owlmem.com/docs) — setup for every app, the full tool list, and the vault.

Sources checked 2026-11-30: [Ollama tool calling docs](https://docs.ollama.com/capabilities/tool-calling), [llama.cpp function calling docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md), [Open WebUI Ollama guide](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-ollama/), [LM Studio MCP docs](https://lmstudio.ai/docs/app/mcp), [OwlMem docs](https://owlmem.com/docs), [OwlMem setup guide](https://mcp.owlmem.com).
