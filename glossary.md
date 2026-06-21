# LLM API 协议术语表

> 本表汇总 Anthropic Claude / OpenAI（Chat Completions + Responses）三套协议中高频出现的术语，按字母/主题排序，每条 1–3 句人话解释并标注在哪家协议出现。

---

## A

### annotations
模型输出文本上的结构化标注，常见于 OpenAI Responses API 的 `output_text` part 里，如 `url_citation`（web_search 引用）、`file_citation`（file_search 引用）、`file_path`（code_interpreter 产物）。用 `start_index`/`end_index` 指向文本区间，前端据此渲染可点击引用。出现在 **OpenAI Responses**。

### batch
批量 API：把成千上万次请求打包成单个文件异步提交，价格更低、限时更长（通常 24h 内返回）。OpenAI Batch 与 Anthropic Message Batches 都支持。出现在 **OpenAI / Anthropic**。

## B

### built-in tools（内置工具）
Responses API 把 web_search、file_search、code_interpreter、computer_use、image_generation、mcp 等工具内置进协议层，由 OpenAI 托管执行，模型在一次请求内自主完成 agentic loop；对比之下 `function` 是客户端自搓工具。出现在 **OpenAI Responses**。

## C

### computer_use
让模型控制图形界面（截图、鼠标、键盘）的工具类型。Anthropic 有原生 computer use 工具；OpenAI Responses API 也有 `computer_use` 内置工具，但执行在**客户端**（OpenAI 只给出动作指令，应用侧负责执行）。出现在 **Anthropic / OpenAI Responses**。

### content block（内容块）
Anthropic Claude `Message.content` 数组里的一个元素，是 Claude 表达内容的基本单位。类型包括 `text`、`tool_use`、`tool_result`、`thinking`、`image` 等；流式时每个块有 `content_block_start` → 若干 `content_block_delta` → `content_block_stop` 生命周期。出现在 **Anthropic**。

### context window（上下文窗口）
模型一次请求能容纳的 token 上限（输入 + 输出）。如 gpt-4o 为 128K、o3 为 200K、gpt-5.5 为 1M、claude-opus-4 为 200K。超出需截断或续接历史。各家协议通用。

## D

### delta（增量）
流式响应中每次推送的新增片段。OpenAI Chat Completions 的 chunk 携带 `delta.content`（文本片段）或 `delta.tool_calls`（工具调用增量）；Anthropic 用 `content_block_delta.delta`，其 `type` 区分 `text_delta` / `input_json_delta` / `thinking_delta`。需按同一 index/位置顺序拼接。出现在 **OpenAI / Anthropic**。

## E

### ephemeral cache（临时缓存）
Anthropic prompt caching 的默认缓存类型，最长存活 5 分钟，每次命中会刷新 TTL；另有 1 小时 TTL 的扩展缓存（beta）。出现在 **Anthropic**。

### extended thinking（扩展思考）
Anthropic 让模型在生成可见回答前先输出一段思考（`thinking` content block）的机制，常配合 `thinking` 预算参数使用，可提升复杂推理质量；思考内容默认对用户隐藏但有 `signature` 校验完整性。出现在 **Anthropic**。

## I

### input_json_delta
Anthropic 流式中 `tool_use` 内容块的 input 增量类型。`delta.partial_json` 是 **JSON 字符串片段**（非对象），必须把同一 `index` 的所有片段顺序字符串拼接，等 `content_block_stop` 后再 `JSON.parse`，得到完整的工具入参对象。出现在 **Anthropic**。

## K

### KV cache（键值缓存）
推理引擎把 transformer 前向计算中的 Key/Value 张量缓存起来，下次遇到相同前缀可直接复用、跳过重算，从而降低 TTFT 与费用。是 prompt caching、自动缓存等特性的底层实现。各家协议通用。

## M

### MCP（Model Context Protocol）
Anthropic 推出的开放协议，用于让模型/应用连接外部工具服务器、复用其工具与资源。OpenAI Responses API 的 `mcp` 内置工具即作为 MCP 客户端连接 MCP 服务器。出现在 **OpenAI Responses / Anthropic**。

### max_output_tokens
OpenAI Responses API 的输出 token 上限字段（含推理 token），取代 Chat Completions 的 `max_completion_tokens`。出现在 **OpenAI Responses**。

### max_tokens vs max_output_tokens / max_completion_tokens
`max_tokens` 是 OpenAI Chat Completions 旧字段，**对 o 系列/reasoning 模型已废弃**；reasoning 模型须改用 `max_completion_tokens`（Chat Completions）；Responses API 则用 `max_output_tokens`。Anthropic Messages API 仍用 `max_tokens`（仅指输出上限，不含输入）。出现在 **OpenAI / Anthropic**。

## P

### parallel tool use（并行工具调用）
模型在单个 assistant 回合内一次返回多个工具调用。Anthropic 默认允许，可在 `tool_choice` 上加 `disable_parallel_tool_use: true` 关闭；OpenAI 用 `parallel_tool_calls: true/false` 控制，且与内置工具互斥（内置工具一轮只能调一次）。出现在 **Anthropic / OpenAI**。

### previous_response_id
OpenAI Responses API 的状态续接字段：把上一轮响应的 `id`（如 `resp_001`）作为本轮 `previous_response_id` 传入，服务端自动把上轮 output 注入本轮上下文，无需客户端重发历史。前提是上轮 `store: true`。注意上轮 tokens 仍计费。出现在 **OpenAI Responses**。

### prompt caching breakpoint（提示缓存断点）
Anthropic prompt caching 中用 `cache_control: {"type": "ephemeral"}` 在消息/tools/system 中标记的缓存边界，系统从开头到断点（含）的部分会被缓存，最多 4 个断点。出现在 **Anthropic**。

## R

### reasoning_effort
控制推理模型思考深度的参数。OpenAI Chat Completions 上为 `reasoning_effort`（`minimal`/`low`/`medium`/`high`），Responses API 上收敛进 `reasoning.effort` 子对象；Anthropic 用 `thinking.budget_tokens` 表达类似概念。出现在 **OpenAI / Anthropic**。

## S

### SSE（Server-Sent Events）
基于 HTTP 的服务端单向推送协议，一条长连接上以 `event:` + `data:` 帧逐条推送事件，空行分隔。LLM 流式生成普遍采用 SSE 传输增量。各家协议通用（OpenAI Chat Completions / Responses、Anthropic Messages 均用 SSE）。

### stateless vs stateful
无状态 vs 有状态：Chat Completions 是 stateless，客户端每次须重发完整 `messages` 历史；Responses API 是 stateful，响应可存服务端（`store:true`），用 `previous_response_id` 续接，客户端只存一个 ID。出现在 **OpenAI**。

### stop_reason vs finish_reason
模型停止生成的终态原因。Anthropic 叫 `stop_reason`（`end_turn` / `tool_use` / `max_tokens` / `stop_sequence`），出现在 `message_delta` 中；OpenAI 叫 `finish_reason`（`stop` / `length` / `tool_calls` / `content_filter` / `function_call`），出现在每个 choice 中。注意 Anthropic 的 `tool_use` 对应 OpenAI 的 `tool_calls`。出现在 **Anthropic / OpenAI**。

### system vs instructions
系统级提示词。Chat Completions 用 `role: "system"`（或 reasoning 模型的 `role: "developer"`）消息；Responses API 拆出顶层 `instructions` 字段取代 system message；Anthropic Messages API 用顶层 `system` 参数（非 messages 数组元素）。出现在 **OpenAI / Anthropic**。

## T

### thinking block（思考块）
Anthropic extended thinking 启用后，`content` 数组里出现的 `type: "thinking"` 内容块，`thinking` 字段为推理片段，配合 `signature` 校验完整性；可设 `thinking.display: "omitted"` 隐藏思考文本。出现在 **Anthropic**。

### token
模型处理文本的最小单位，由分词器（tokenizer）把文本切成子词；计费与上下文窗口均以 token 为单位。各家分词器不同（OpenAI 用 tiktoken/cl100k_base 等系列，Anthropic 有自己的分词）。各家协议通用。

### tool_result
Anthropic 工具执行结果的 content block 类型，放在 `user` 角色消息的 `content` 数组中，`tool_use_id` 对应某次 `tool_use.id`。可带 `content`（字符串或嵌套块数组）与 `is_error` 标记。注意 Claude **不**用独立的 `tool` / `function` 角色。出现在 **Anthropic**。

### tool_use vs function_call
工具调用的两种表述。Anthropic 在 assistant 消息 `content` 数组里放 `tool_use` 块（含 `id`/`name`/`input`），结果以 `tool_result` 块回传；OpenAI Chat Completions 用 `assistant.tool_calls[].function`（含 `name`/`arguments` 字符串），结果以 `role: "tool"` 消息回传；Responses API 则用 `function_call` / `function_call_output` 两种 input/output item。出现在 **Anthropic / OpenAI**。
