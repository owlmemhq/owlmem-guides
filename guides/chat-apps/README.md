# chat-apps guides

Connect desktop and self-hosted chat apps to [OwlMem](https://owlmem.com) over MCP, so their chats and agents share one memory with every other AI tool you use.

- [LibreChat + OwlMem](librechat-mcp-memory.md) — add the OwlMem MCP server in MCP Settings or `librechat.yaml`, with OAuth sign-in or a token.
- [Open WebUI + OwlMem](open-webui-mcp-memory.md) — native MCP (Streamable HTTP) since v0.6.31, OAuth 2.1 with dynamic client registration, plus the mcpo proxy for stdio servers.
- [LM Studio + OwlMem](lm-studio-mcp-memory.md) — local models with shared memory through `mcp.json`, by token header or the `mcp-remote` OAuth bridge.
- [Msty + OwlMem](msty-mcp-memory.md) — add OwlMem in Msty Studio's Toolbox and select it per conversation through a toolset.
- [Cherry Studio + OwlMem](cherry-studio-mcp-memory.md) — add OwlMem under Settings → MCP and bind it to the agents that need it.
- [Local models, one shared memory](local-llm-shared-memory.md) — Ollama and llama.cpp models in an MCP-capable chat app, sharing memory with your cloud agents.

See the [main index](../../README.md) for the other topics, and [WRITING.md](../../WRITING.md) for how these guides are written.
