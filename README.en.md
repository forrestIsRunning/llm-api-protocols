# LLM API Protocol Research

An in-depth, shallow-to-deep investigation into the **request/response protocols** of **Anthropic's Messages API** and **OpenAI's Chat Completions / Responses API** — covering field structures, streaming events, tool use, multimodal, prompt caching, batch, and the cross-provider "why" analysis.

> Principle: every field and enum value is sourced from official docs (fetched live via WebFetch), never recalled from memory. Some OpenAI online Reference pages require login (403); those were cross-verified against the official migration guide + SDK examples (see notes at the end of each file).

## Repository structure

```
llm-api-protocols/
├── README.md                  # Chinese overview + comparison matrix + reading path
├── README.en.md               # this file (English)
├── anthropic/
│   ├── messages-api.md        # Messages API request/response full fields
│   ├── streaming-and-tools.md # SSE streaming events + tool-use loop
│   └── advanced-features.md    # prompt caching / batch / vision+PDF / extended thinking
├── openai/
│   ├── chat-completions.md    # Chat Completions full fields + streaming + function calling
│   └── responses-api.md       # new Responses API: built-in tools + stateful + migration
└── cross-cutting/
    └── analysis.md            # why each provider has its own protocol / agent field semantics / why OpenAI moves to Responses
```

> 📌 The primary language of this research is **Chinese**. This English file is a navigational summary; the detailed field tables live in the Chinese docs above.

## Quick comparison

| Dimension | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses |
|---|---|---|---|
| Endpoint | `POST /v1/messages` | `POST /v1/chat/completions` | `POST /v1/responses` |
| Auth | `x-api-key` / `Bearer` | `Bearer` | `Bearer` |
| Context carrier | `messages` + top-level `system` | `messages` (incl. system role) | `input` + top-level `instructions` |
| State | **stateless** (client-managed) | **stateless** (client-managed) | **stateful** (`previous_response_id` + `store`) |
| Tools | `tools` + `tool_choice` (tool_use/tool_result as content blocks) | `tools` + `tool_choice` (assistant.tool_calls + tool role) | built-in tools (web_search / code_interpreter / file_search / computer_use / mcp …) + function |
| Reasoning | `thinking` param + thinking content block | o-series `reasoning_effort` | `reasoning` first-class, with `encrypted_content` |
| Output limit field | `max_tokens` (required) | `max_tokens` / `max_completion_tokens` (o-series) | `max_output_tokens` |
| Stop signal | `stop_reason` (end_turn / max_tokens / tool_use / pause_turn / refusal …) | `finish_reason` (stop / length / tool_calls / content_filter) | `status` (completed / incomplete / failed) + reason |
| Streaming | SSE, 8 event types | SSE, `data: {delta}` + `data: [DONE]` | typed events (response.created / … / response.completed) |
| Caching | `cache_control` (ephemeral, 4 breakpoints, 5m/1h ttl) | automatic prompt caching | automatic + server-side `store` |
| Batch | `/v1/messages/batches` (−50%) | `/v1/batch` (−50%) | via Batch-compatible interface |

## Key takeaways (full analysis in `cross-cutting/analysis.md`)

1. **Why protocols differ** — not arbitrary naming, but the product of model architecture (stateless vs stateful), product philosophy (expose native capability vs platform built-in tools), commercial lock-in, and evolution-path lock-in.

2. **Agent-perspective field semantics** — a standard agent loop is driven by `tools/tool_choice` (action space), `stop_reason/finish_reason` (loop control signal: tool_use → execute → replay → continue; end_turn → stop), `usage` (cost budget), and `stream + delta` (real-time interception). `previous_response_id` lets an agent outsource state to the provider.

3. **Why OpenAI moves to Responses** — Chat Completions' stateless + fully hand-rolled function calling is insufficient for agentic long-horizon tool chains. Responses sinks built-in tools, server-side state, and reasoning into protocol first-class citizens — the successor to Assistants API, at the cost of deeper vendor lock-in and observability challenges.

## Snapshot date

2026-06-21. Model IDs, fields, and pricing change fast across vendors — to refresh, rerun the corresponding agent for any single file (each is independent).
