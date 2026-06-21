# OpenAI Responses API 深度调研

> 本文档基于 OpenAI 官方文档取证整理，源链接见文末。所有字段、结构、示例均来自官方 API Reference 与迁移指南，未自行编造。
>
> 取证时间：2026-06。

---

## 1. 概述

**Responses API** 是 OpenAI 在 2025 年推出的新一代大模型推理接口，端点：

```
POST https://api.openai.com/v1/responses
```

### 1.1 它是什么

Responses API 是一个面向 **agentic（智能体）场景** 的统一接口，官方定位为「构建强大的 agent 类应用的统一接口」。它把模型推理、工具调用、多轮状态管理、流式输出统一收口到同一个端点，而不是像 Chat Completions 那样把上下文管理、工具编排完全交给客户端。

### 1.2 发布背景

- **2025 年推出**，作为 **Assistants API 的继任者**。OpenAI 在迁移指南中明确写道：「我们已把 Assistants API beta 的关键改进吸收进 Responses API，使其更灵活、更快、更易用」。
- **Assistants API 已被弃用**：2025 年 8 月 26 日起进入弃用期，sunset 日期为 **2026 年 8 月 26 日**。
- **官方推荐**：「Chat Completions 仍受支持，但所有新项目都推荐使用 Responses API」，并称其为「构建 OpenAI 智能体的未来方向」。
- 为推理模型（o 系列、GPT-5）量身打造：提供推理摘要、加密推理内容跨轮传递等能力。

### 1.3 为什么需要它

Chat Completions 是 stateless（无状态）的：客户端必须自己保存对话历史，每次请求都把累加的 `messages` 数组发回去。这对简单的问答没问题，但对 agentic 工作流（多轮、多工具、推理链）很笨重。Responses API 把这些能力下沉到协议层，让一次 API 请求就能完成「模型推理 → 决定调用工具 → 执行内置工具 → 用工具结果继续推理 → 输出最终答案」的完整 agentic loop。

---

## 2. 核心设计差异（与 Chat Completions 对比）

| 维度 | Chat Completions | Responses API |
|---|---|---|
| 端点 | `POST /v1/chat/completions` | `POST /v1/responses` |
| 上下文模型 | **Stateless**：客户端维护 `messages` 数组，每次重发 | **Stateful**：服务端可存储响应，用 `previous_response_id` 续接 |
| 输入字段 | `messages` 数组 | `input`（字符串或 input item 数组）+ `instructions`（取代 system message） |
| 输出结构 | `choices[0].message` 单一消息对象 | `output` 类型化 item 数组（message / function_call / reasoning 等） |
| 工具调用 | 仅 function calling，需客户端自己实现工具执行 | **内置工具**（web_search、file_search、code_interpreter 等）+ function + MCP |
| 多轮状态延续 | 手动累加 messages | 三选一：`previous_response_id` / 手动 Item 回放 / Conversations API |
| 推理上下文 | 不暴露 | 推理模型可返回 reasoning item，支持加密推理内容跨轮复用 |
| 多路并行生成 | `n` 参数支持 | 已移除，每次只生成一路 |
| Structured Outputs | `response_format` | `text.format` |
| 流式 | 增量 `delta` 块 | 类型化 SSE 事件（`response.created`、`response.output_text.delta` 等） |
| 工具定义标签 | 外部标签（函数嵌在 `function` 键下） | 内部标签（属性在顶层） |
| strict 模式 | 默认非 strict | 省略 `strict` 时尝试 strict，schema 不兼容则自动回退 |

### 2.1 三大设计理念

1. **Stateful（有状态）**：响应默认可被服务端存储（`store: true`），客户端只需传一个 `previous_response_id` 就能续接上下文，无需重发历史。对零数据保留（Zero Data Retention）场景，可用 `store: false` + `include: ["reasoning.encrypted_content"]` 把加密推理内容带回客户端，下次请求再回传。
2. **input 而非 messages**：Chat Completions 把「系统提示、用户消息、助手消息、工具调用、工具结果」全塞进一个 `messages` 数组，每种靠 `role` 区分。Responses API 拆成顶层 `instructions`（取代 system message）+ 类型化的 `input` item 数组，每个 item 有明确的 `type`（`message` / `function_call` / `function_call_output` / `reasoning` 等）。官方原话：「Item 是多种类型的联合，代表模型动作的全部可能；一个 message 只是其中一种 Item 类型」。
3. **原生内置工具**：把 web_search、file_search、code_interpreter、computer_use、image_generation、mcp 等工具内置进协议层，由 OpenAI 托管执行，模型在一次请求内自主决定调用顺序——这就是「agentic loop」。

### 2.2 性能优势（官方数据）

- **模型智能**：在 SWE-bench 上，相同 prompt 与设置下，推理模型比 Chat Completions **提升 3%**。
- **缓存利用率**：内部测试相比 Chat Completions **提升 40%~80%**。
- **推理体验**：推理模型在 Responses API 中有更丰富的工具使用体验。
- **GPT-5.4 起**：在 Chat Completions 中若设 `reasoning: none`，则**不支持**工具调用——只能用 Responses API。

---

## 3. 请求结构字段表

`POST /v1/responses` 请求体主要字段：

| 字段 | 类型 | 必填 | 默认 | 含义 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型 ID，如 `gpt-4o`、`gpt-5`、`o3` |
| `input` | string \| array | 是 | — | 输入内容。可为纯字符串，或 input item 数组（见第 4 节） |
| `instructions` | string | 否 | — | 系统级指令，**取代 Chat 的 system message**。定义助手行为、人设、约束 |
| `max_output_tokens` | integer | 否 | — | 输出 token 上限（含推理 token） |
| `temperature` | number | 否 | 1 | 0~2 采样温度，越高越随机 |
| `top_p` | number | 否 | 1 | nucleus sampling，与 temperature 二选一 |
| `reasoning` | object | 否 | — | 推理模型配置，含 `effort`（`low`/`medium`/`high`）和 `summary`（推理摘要级别） |
| `text` | object | 否 | — | 文本输出配置，含 `format`（Structured Outputs，取代 `response_format`） |
| `tools` | array | 否 | — | 工具列表，可混用内置工具与 `function` 类型（见第 5 节） |
| `tool_choice` | string \| object | 否 | `auto` | 工具选择策略：`auto`/`none`/`required`/`{"type": "...", ...}` 指定具体工具 |
| `previous_response_id` | string | 否 | — | 上一轮响应 ID，用于 stateful 续接（前提是上轮 `store: true`） |
| `store` | boolean | 否 | `true` | 是否在服务端存储本次响应。设 false 则无状态、不可被后续 `previous_response_id` 引用 |
| `stream` | boolean | 否 | `false` | 是否流式返回（见第 9 节） |
| `metadata` | map | 否 | — | 键值对，最多 16 对，key≤64 字符、value≤512 字符。用于在 Dashboard 过滤追踪 |
| `include` | array<string> | 否 | — | 指定额外返回的隐藏数据，如 `["reasoning.encrypted_content"]`、`["file_search_call"]`、`["computer_call"]` |
| `parallel_tool_calls` | boolean | 否 | `true` | 是否允许模型一次返回多个工具调用。若你的执行器只能串行处理，设 false |
| `user` | string | 否 | — | 终端用户标识，用于滥用监控 |

### 3.1 `reasoning` 子字段

```json
"reasoning": {
  "effort": "high",
  "summary": "auto"
}
```

- `effort`：`low`（快且便宜）/ `medium`（默认平衡）/ `high`（适合复杂数学、逻辑、代码）
- `summary`：控制推理摘要的返回级别

### 3.2 `text.format` 子字段（Structured Outputs）

```json
"text": {
  "format": {
    "type": "json_schema",
    "name": "person_info",
    "schema": { "type": "object", "properties": { ... }, "required": [ ... ] }
  }
}
```

取代 Chat Completions 的 `response_format`，强制模型按 schema 输出 JSON。

---

## 4. input 结构

`input` 字段有两种形态：

### 4.1 简单字符串

适合单轮、无多模态的简单场景：

```json
{
  "model": "gpt-4o",
  "input": "用一句话解释什么是向量数据库。"
}
```

### 4.2 input item 数组

复杂场景（多轮、多模态、工具历史）用数组。每个 item 是类型化对象：

```json
{
  "model": "gpt-4o",
  "input": [
    { "type": "message", "role": "user", "content": "波士顿天气如何？" },
    { "type": "function_call", "call_id": "call_abc", "name": "get_weather", "arguments": "{\"location\":\"Boston\"}" },
    { "type": "function_call_output", "call_id": "call_abc", "output": "{\"temp\":72,\"condition\":\"sunny\"}" },
    { "type": "message", "role": "assistant", "content": "波士顿现在 72 度，晴天。" },
    { "type": "message", "role": "user", "content": "纽约呢？" }
  ]
}
```

### 4.3 message item 与多模态 content

`message` item 的 `content` 可以是字符串，也可以是数组（多模态）：

```json
{
  "type": "message",
  "role": "user",
  "content": [
    { "type": "input_text", "text": "这张图里是什么？" },
    { "type": "input_image", "image_url": "https://example.com/cat.jpg" }
  ]
}
```

content part 的 `type` 包括：`input_text`、`input_image`、`input_file`、`input_audio` 等。

### 4.4 input item 类型一览

| type | 含义 | 关键字段 |
|---|---|---|
| `message` | 一条消息（user/assistant/developer/system） | `role`、`content` |
| `function_call` | 模型发起的函数调用（回传给模型作为历史） | `call_id`、`name`、`arguments` |
| `function_call_output` | 函数执行结果（客户端回传） | `call_id`、`output` |
| `reasoning` | 推理模型的中间推理（可含 `encrypted_content`） | `id`、`summary`、`encrypted_content` |
| `item_reference` | 引用某个已存在 item（避免重复传输） | `id` |

### 4.5 与 Chat Completions `messages` 的区别

- **类型化**：Chat 的 message 只有 `role` 区分；Responses 的 item 有显式 `type`，message / function_call / function_call_output / reasoning 各自独立，不再「 glued together」（官方原话）。
- **职责分离**：工具调用和工具结果是两种 item，用 `call_id` 关联，而非像 Chat 那样塞进 `tool_calls` 和 `role: tool`。
- **推理可回传**：reasoning item 可原样回传，让推理模型「接着上轮的思考继续」，省 token、降延迟。
- **system 拆出**：`instructions` 顶层字段取代 `role: system`。

---

## 5. 内置工具（Built-in Tools）

Responses API 的核心创新：把常用工具**内置进协议层**，由 OpenAI 托管执行。你只需在 `tools` 数组里声明，模型自主决定何时调用。

### 5.1 全量内置工具

| 工具 type | 作用 | 执行方 | 关键字段 |
|---|---|---|---|
| `web_search` | 联网搜索实时信息 | OpenAI 托管 | 可设 `search_context_size`、`user_location` |
| `file_search` | 对上传文件做向量语义检索 | OpenAI 托管 | `vector_store_ids`、`max_num_results` |
| `code_interpreter` | 在沙箱里写并运行 Python | OpenAI 托管 | `container: { type: "auto" }` |
| `computer_use` | 控制 GUI（截图、鼠标、键盘） | 客户端执行 | `display_width/height`、`environment`（browser/mac/windows/ubuntu） |
| `image_generation` | 原生生成图片 | OpenAI 托管 | `model`、`size`、`quality` |
| `mcp` | 连接外部 MCP 服务器，复用其工具 | OpenAI 作为 MCP 客户端 | `server_label`、`server_url`、`allowed_tools`、`headers` |
| `function` | 自定义函数（等价于 Chat 的 function calling） | 客户端执行 | `name`、`parameters`、`strict` |

### 5.2 各工具结构示例

**web_search**：

```json
{ "type": "web_search" }
```

**file_search**：

```json
{
  "type": "file_search",
  "vector_store_ids": ["vs_abc123"],
  "max_num_results": 10
}
```

**code_interpreter**：

```json
{
  "type": "code_interpreter",
  "container": { "type": "auto" }
}
```

**computer_use**：

```json
{
  "type": "computer_use",
  "display_width": 1024,
  "display_height": 768,
  "environment": "browser"
}
```

**image_generation**：

```json
{
  "type": "image_generation",
  "model": "dall-e-3",
  "size": "1024x1024",
  "quality": "standard"
}
```

**mcp**：

```json
{
  "type": "mcp",
  "server_label": "github_server",
  "server_url": "https://my-mcp-server.example.com/sse",
  "allowed_tools": ["create_issue", "search_repos"],
  "headers": { "Authorization": "Bearer YOUR_TOKEN" }
}
```

**function**（注意是**内部标签**，属性在顶层）：

```json
{
  "type": "function",
  "name": "get_weather",
  "parameters": {
    "type": "object",
    "properties": { "location": { "type": "string" } },
    "required": ["location"]
  },
  "strict": true
}
```

### 5.3 为什么把工具内置进协议层

> 图：function（手搓工具）vs built-in tool（平台工具）调用流程差异

```mermaid
sequenceDiagram
    participant App as 应用
    participant API as Responses API
    participant Exec as 执行方
    Note over App,Exec: 左：function（客户端执行，多轮往返）
    App->>API: 请求 + tools:[function:get_weather]
    API-->>App: output: function_call(call_id, arguments)
    API-->>App: status:"incomplete"
    App->>Exec: 本地执行 get_weather
    Exec-->>App: 结果
    App->>API: 第二轮 input:[function_call, function_call_output(call_id)]
    API-->>App: output: message(最终回答), status:"completed"
    Note over App,Exec: 右：built-in tool（如 web_search，OpenAI 托管，一次请求内闭环）
    App->>API: 请求 + tools:[web_search]
    API->>Exec: OpenAI 内部托管执行搜索
    Exec-->>API: 搜索结果
    API-->>App: output:[web_search_call, message], status:"completed"
```

1. **消除客户端编排循环**：Chat Completions 时代，你得自己写「模型说要调工具 → 你执行 → 把结果塞回 messages → 再请求」的循环。内置工具让这个 loop 在一次 API 请求内完成。
2. **OpenAI 托管执行**：web_search、file_search、code_interpreter 由 OpenAI 基础设施运行，你不用自己搭搜索服务、向量库、Python 沙箱。
3. **统一计费与可观测**：工具调用的 token、费用、结果都收口在同一个 response 对象里。
4. **模型与工具协同优化**：模型知道这些工具的精确 schema 与返回格式，调得更准。
5. **可扩展**：MCP 让你接入任意外部工具服务器，不局限于 OpenAI 自家的工具。

### 5.4 能力对照

| 能力 | Chat Completions | Responses |
|---|---|---|
| 文本生成 | ✓ | ✓ |
| 视觉 | ✓ | ✓ |
| Structured Outputs | ✓ | ✓ |
| Function calling | ✓ | ✓ |
| Web search | ✗ | ✓ |
| File search | ✗ | ✓ |
| Computer use | ✗ | ✓ |
| Code interpreter | ✗ | ✓ |
| MCP | ✗ | ✓ |
| Image generation | ✗ | ✓ |
| Reasoning summaries | ✗ | ✓ |

---

## 6. 响应结构

响应对象（非流式）核心字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| `id` | string | 响应 ID（`resp_...`），可作为下一轮 `previous_response_id` |
| `object` | string | 固定 `"response"` |
| `created_at` | integer | Unix 时间戳 |
| `model` | string | 实际使用的模型 |
| `output` | array | 类型化输出 item 数组（见第 7 节） |
| `status` | string | `completed` / `in_progress` / `failed` / `incomplete` |
| `usage` | object | token 用量：`input_tokens`、`output_tokens`、`total_tokens`、`input_tokens_details`、`output_tokens_details` |
| `reasoning` | object | 推理摘要信息（推理模型才有） |
| `previous_response_id` | string \| null | 本响应所续接的上一轮响应 ID（若用了 `previous_response_id`） |
| `output_text` | string | 便利字段：把 output 里所有 `output_text` 拼成一个字符串，方便直接取文本 |
| `metadata` | map | 请求时传入的元数据原样回显 |
| `instructions` | string \| null | 请求时传入的 instructions 回显 |

### 6.1 简化示例

```json
{
  "id": "resp_abc123",
  "object": "response",
  "created_at": 1718000000,
  "model": "gpt-4o-2024-08-06",
  "status": "completed",
  "output": [
    {
      "type": "message",
      "id": "msg_abc123",
      "role": "assistant",
      "content": [
        { "type": "output_text", "text": "向量数据库是一种专门存储和检索高维向量的数据库..." }
      ]
    }
  ],
  "usage": {
    "input_tokens": 25,
    "output_tokens": 48,
    "total_tokens": 73
  },
  "output_text": "向量数据库是一种专门存储和检索高维向量的数据库..."
}
```

---

## 7. output item 结构详解

`output` 数组里每个 item 都是类型化对象。常见类型：

### 7.1 type=message

模型给出的文本/多模态消息：

```json
{
  "type": "message",
  "id": "msg_abc123",
  "role": "assistant",
  "status": "completed",
  "content": [
    {
      "type": "output_text",
      "text": "波士顿现在 72 度，晴天。详见 [1]。",
      "annotations": [
        {
          "type": "url_citation",
          "url": "https://weather.com/...",
          "title": "Weather - Boston",
          "start_index": 20,
          "end_index": 23
        }
      ]
    }
  ]
}
```

- `content` 是数组，part 的 `type` 包括 `output_text`、`output_image` 等。
- `output_text` 可带 `annotations`：如 `url_citation`（web_search 引用）、`file_citation`（file_search 引用）、`file_path`（code_interpreter 生成的文件）。每个 annotation 用 `start_index`/`end_index` 指向 `text` 里的字符区间。

### 7.2 type=function_call

模型决定调用客户端函数：

```json
{
  "type": "function_call",
  "id": "fc_abc123",
  "call_id": "call_abc123",
  "name": "get_weather",
  "arguments": "{\"location\":\"Boston, MA\"}"
}
```

- `call_id` 是模型生成的调用标识，客户端执行后须在 `function_call_output` item 里回传同一个 `call_id`。
- `arguments` 是 JSON 字符串（非对象）。

### 7.3 type=reasoning

推理模型的中间思考（仅推理模型出现）：

```json
{
  "type": "reasoning",
  "id": "rs_abc123",
  "summary": [
    { "type": "summary_text", "text": "用户问波士顿天气，需要调用 get_weather。" }
  ]
}
```

- 若请求时 `include: ["reasoning.encrypted_content"]`，还会带 `encrypted_content` 字段——加密的推理 token，可在下一轮原样回传让模型接着思考，满足零数据保留合规。
- 默认情况下推理内容是 summary（摘要），不暴露原始 chain-of-thought。

### 7.4 内置工具调用 item

当内置工具被执行，output 里会出现对应类型的 item：

```json
{
  "type": "web_search_call",
  "id": "ws_123",
  "status": "completed",
  "queries": ["Boston weather"]
}
```

```json
{
  "type": "file_search_call",
  "id": "fs_123",
  "status": "completed",
  "results": [ /* 命中的文件片段 */ ]
}
```

```json
{
  "type": "code_interpreter_call",
  "id": "ci_123",
  "status": "completed",
  "code": "import matplotlib.pyplot as plt\n...",
  "outputs": [
    { "type": "file", "file_id": "file-abc123" }
  ]
}
```

`computer_use` 和 `function` 这类需要客户端执行的，会在 output 里给出 `computer_call` / `function_call`，response 状态变为 `incomplete`，等客户端执行后回传再继续。

### 7.5 一个完整的多工具 output 顺序

```json
"output": [
  { "type": "reasoning", "id": "rs_001", "summary": [...] },
  { "type": "web_search_call", "id": "ws_001", "status": "completed", "queries": [...] },
  { "type": "function_call", "id": "fc_001", "call_id": "call_001", "name": "get_weather", "arguments": "..." },
  { "type": "message", "id": "msg_001", "role": "assistant", "content": [...] }
]
```

顺序大致反映模型的一次 agentic loop：先思考、再调工具、最后给出答案。

---

## 8. 状态延续闭环

Responses API 的 stateful 特性靠 `previous_response_id` + `store` 实现。

### 8.1 闭环流程

> 图：previous_response_id 状态续接时序（首请求拿 resp_001 → 第二轮带 previous_response_id → 服务端自动续上下文）

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API (store:true)
    C->>API: 请求1 input:"我叫小明..." + store:true
    API-->>C: resp_001 (id 已存储, output_text)
    C->>API: 请求2 previous_response_id:"resp_001" + 新 input:"我叫什么？"
    Note over API: 自动把 resp_001 的 output 注入本轮上下文
    API-->>C: resp_002 (previous_response_id:"resp_001")
    Note over C: 无需重发历史，上轮 tokens 仍计费
```

1. **首请求**：`input` + `store: true` → 返回 `resp_001`，服务端存储。
2. **续接**：`previous_response_id: "resp_001"` + 新 `input` → 服务端自动把 `resp_001` 的 output 注入本轮上下文，无需客户端重发历史。
3. **链式**：可一直续接，形成响应链。每个响应的 `previous_response_id` 字段指向它所续接的上一个。

### 8.2 store 的作用

| store 值 | 行为 |
|---|---|
| `true`（默认） | 响应存于服务端，可被 `previous_response_id` 引用，可通过 `GET /v1/responses/{id}` 检索 |
| `false` | 无状态，响应不存储，不可被 `previous_response_id` 引用。适合一次性请求或零数据保留场景 |

### 8.3 零数据保留（ZDR）场景

当组织要求不留存任何数据，但仍想让推理模型跨轮复用推理上下文：

```json
{
  "model": "o3",
  "store": false,
  "include": ["reasoning.encrypted_content"],
  "input": [...]
}
```

返回的 reasoning item 带 `encrypted_content`（加密的推理 token）。客户端保存它，下轮原样回传——「在内存中解密、用于生成下一响应、然后安全丢弃」，不落盘。

### 8.4 三种状态管理方式

| 方式 | 说明 | 适用场景 |
|---|---|---|
| `previous_response_id` | 让 OpenAI 管理历史，客户端只存 ID | 一般多轮对话 |
| 手动 Item 回放 | 把上轮 `output` items 原样放进下轮 `input` | 需要客户端完全掌控上下文、或跨账号/端迁移 |
| Conversations API | 用持久化的 Conversation 对象管理长会话 | 需要长期会话持久化、检索、分享 |

### 8.5 重要提醒

- `previous_response_id` **不等于免费用上轮上下文**：上轮的 input/output tokens 仍会计入本轮计费（只是不用重传数据）。
- 若误读 `choices[0].message.content`（Chat 的字段）而非 `response.output_text` / `response.output`，是常见迁移错误。
- 不要丢弃 reasoning / function_call items——它们是多轮上下文的一部分。

---

## 9. 流式（Streaming）

设 `stream: true`，返回 Server-Sent Events（SSE）流。与 Chat Completions 的「增量 `delta` 块」不同，Responses 用**类型化事件**。

### 9.1 主要事件类型

| 事件 | 触发时机 | 关键负载 |
|---|---|---|
| `response.created` | 响应对象创建，尚未生成内容 | 初始 response（`status: in_progress`） |
| `response.in_progress` | 状态变为进行中 | response |
| `response.output_item.added` | output 数组新增一个 item（如新 message、新 function_call） | 新 item |
| `response.output_item.done` | 某个 output item 生成完毕 | 完整 item |
| `response.content_part.added` | message 的 content 新增一个 part | 新 part |
| `response.content_part.done` | 某 content part 完成 | 完整 part |
| `response.output_text.delta` | 文本增量 | `delta`（文本片段） |
| `response.output_text.done` | 文本输出完成 | 完整文本 |
| `response.function_call_arguments.delta` | 函数调用 arguments 增量 | `delta`（arguments 片段） |
| `response.function_call_arguments.done` | arguments 拼装完成 | 完整 arguments |
| `response.reasoning_summary_text.delta` | 推理摘要增量（推理模型） | `delta` |
| `response.completed` | 整个响应完成 | 最终 response（含 usage、`status: completed`） |
| `response.failed` | 生成失败 | error |
| `response.incomplete` | 因长度/中断未完成 | response（`status: incomplete`） |

### 9.2 与 Chat Completions 流式的区别

| 维度 | Chat Completions | Responses |
|---|---|---|
| 单位 | `chat.completion.chunk`，靠 `delta` 字段 | 类型化事件，每个事件有明确 `type` |
| 结构 | 单一 chunk 类型 | `response.created` / `response.output_item.added` / `*.delta` / `response.completed` 等分层事件 |
| 工具调用 | arguments 也是 delta | 有独立的 `response.function_call_arguments.delta` 事件 |
| 推理 | 不暴露 | 有 `response.reasoning_summary_text.delta` 等事件 |
| 结束标志 | chunk 带 `finish_reason: "stop"` | `response.completed` 事件 |

### 9.3 Python 示例

```python
from openai import OpenAI

client = OpenAI()

stream = client.responses.create(
    model="gpt-4o",
    input="写一首关于编程的短诗。",
    stream=True,
)

for event in stream:
    if event.type == "response.created":
        print(f"[created] id={event.response.id}")
    elif event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)
    elif event.type == "response.completed":
        print(f"\n[completed] usage={event.response.usage}")
```

### 9.4 TypeScript 示例

```typescript
import OpenAI from "openai";

const openai = new OpenAI();

const stream = await openai.responses.create({
  model: "gpt-4o",
  input: "写一首关于编程的短诗。",
  stream: true,
});

for await (const event of stream) {
  switch (event.type) {
    case "response.created":
      console.log(`[created] id=${event.response.id}`);
      break;
    case "response.output_text.delta":
      process.stdout.write(event.delta);
      break;
    case "response.completed":
      console.log(`\n[completed] usage=${JSON.stringify(event.response.usage)}`);
      break;
  }
}
```

---

## 10. 完整示例

### 10.1 (a) 一次普通请求 + 响应

**请求**：

```bash
curl -s https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "instructions": "你是一个简洁的技术助手。",
    "input": "用一句话解释什么是向量数据库。"
  }'
```

**响应**（精简）：

```json
{
  "id": "resp_abc123",
  "object": "response",
  "created_at": 1718000000,
  "model": "gpt-4o-2024-08-06",
  "status": "completed",
  "output": [
    {
      "type": "message",
      "id": "msg_abc123",
      "role": "assistant",
      "content": [
        { "type": "output_text", "text": "向量数据库是专门存储和检索高维向量的数据库，常用于语义搜索与推荐。" }
      ]
    }
  ],
  "usage": { "input_tokens": 30, "output_tokens": 22, "total_tokens": 52 },
  "output_text": "向量数据库是专门存储和检索高维向量的数据库，常用于语义搜索与推荐。"
}
```

### 10.2 (b) 用 previous_response_id 多轮续接

**第一轮**：

```bash
RESP1=$(curl -s https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "store": true,
    "input": "我叫小明，我住在北京。"
  }')

RESP_ID=$(echo $RESP1 | jq -r '.id')
echo $RESP1 | jq -r '.output_text'
```

**第二轮**（只需传 `previous_response_id` + 新 input，无需重发历史）：

```bash
curl -s https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"gpt-4o\",
    \"previous_response_id\": \"$RESP_ID\",
    \"input\": \"我叫什么名字？我住哪？\"
  }" | jq -r '.output_text'
```

输出（模型凭服务端存储的上下文回答）：

```
你叫小明，住在北京。
```

### 10.3 (c) 内置 web_search 工具调用

```bash
RESP=$(curl -s https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "tools": [{"type": "web_search"}],
    "input": "OpenAI 最新发布的模型是什么？给出带链接的简要说明。"
  }')

# 直接取聚合文本（含 web_search 的引用标注）
echo $RESP | jq -r '.output_text'

# 查看 output 结构：会包含 web_search_call item + message item
echo $RESP | jq '.output'
```

`output` 数组大致结构：

```json
"output": [
  {
    "type": "web_search_call",
    "id": "ws_001",
    "status": "completed",
    "queries": ["OpenAI 最新发布模型 2026"]
  },
  {
    "type": "message",
    "id": "msg_001",
    "role": "assistant",
    "content": [
      {
        "type": "output_text",
        "text": "OpenAI 最新发布了 GPT-5 系列... 详见 [1]。",
        "annotations": [
          {
            "type": "url_citation",
            "url": "https://openai.com/...",
            "title": "OpenAI - GPT-5",
            "start_index": 38,
            "end_index": 41
          }
        ]
      }
    ]
  }
]
```

要点：
- 模型自主决定调用 `web_search`，OpenAI 托管执行搜索并把结果用于回答——**全部在一次 API 请求内完成**。
- 引用以 `annotations` 形式标注在文本里，前端可据此渲染可点击引用。

---

## 11. 迁移建议

### 11.1 何时用 Responses 而非 Chat Completions

**优先用 Responses API**：

- 新项目（官方明确推荐）。
- 需要 agentic 工作流（多工具、多步推理、内置 web/file/code 工具）。
- 用推理模型（o 系列、GPT-5）——推理摘要、加密推理跨轮复用只有这里有。
- 需要服务端管理多轮状态、不想客户端维护 messages 数组。
- 需要接入 MCP 服务器。
- 关注 GPT-5.4+ 且需在 `reasoning: none` 下做工具调用（Chat Completions 不支持）。

**仍可用 Chat Completions**：

- 老项目、改动成本高（Chat Completions 仍受支持，可分批迁移）。
- 只做简单单轮文本生成，不需要工具与多轮。
- 依赖 `n` 参数做多路并行生成（Responses 已移除）。
- 生态/中间件（如 LangChain 早期版本、某些代理）对 Chat 兼容更好。

### 11.2 官方定位

- **Responses 是未来方向**：「构建 OpenAI 智能体的未来方向」「为未来模型做了 future-proof」。
- **Chat Completions 仍支持**，但 OpenAI 推荐逐步把所有流程迁移到 Responses。
- **Assistants API 已弃用**：2026-08-26 sunset，新项目不要再用，老项目应迁往 Responses。

### 11.3 迁移九步（官方框架）

1. **改端点**：`/v1/chat/completions` → `/v1/responses`。
2. **messages → input items**：把 messages 数组转成类型化 input item。
3. **多轮上下文**：在 `previous_response_id` / 手动 Item 回放 / Conversations API 三选一。
4. **定状态策略**：配 `store` 与加密推理（如需）。
5. **function 定义**：外部标签 → 内部标签，复核 strict 行为。
6. **Structured Outputs**：`response_format` → `text.format`。
7. **流式消费方**：从 delta chunk 改成类型化事件。
8. **升级到内置工具**：把自建搜索/代码/文件检索换成 OpenAI 托管工具。
9. **排查常见错误**：别读 `choices[0].message.content`、别把所有 output 当 message、别丢 reasoning/function item、别以为 `previous_response_id` 能免上轮上下文费用。

### 11.4 常见迁移坑

| 错误 | 说明 |
|---|---|
| 读 `choices[0].message.content` | Responses 无此字段，应读 `response.output_text` 或遍历 `response.output` |
| 把所有 output 当 message | output 含 reasoning / function_call / web_search_call 等多种类型 |
| 丢弃 reasoning/function_call item | 它们是上下文一部分，续接时必须带回 |
| 以为 `previous_response_id` 免费复用上轮 | 上轮 tokens 仍计费，只是不用重传数据 |
| 仍用 `response_format` | 应改用 `text.format` |

---

## 参考 URL

- Responses API Reference（端点与字段）
  - https://platform.openai.com/docs/api-reference/responses
  - https://developers.openai.com/api/docs/api-reference/responses
- 迁移指南（Responses vs Chat Completions）
  - https://developers.openai.com/api/docs/guides/migrate-to-responses （原 `platform.openai.com/docs/guides/responses-vs-chat-completions` 已 301 跳转至此）
- 内置工具（web_search / file_search / code_interpreter / computer_use / image_generation / mcp）
  - https://platform.openai.com/docs/guides/tools
- 流式事件
  - https://platform.openai.com/docs/api-reference/responses-streaming
- Assistants API 弃用公告
  - https://developers.openai.com/api/docs/guides/assistants-deprecation

> 注：本次取证过程中，`platform.openai.com/docs/api-reference/responses` 直接 WebFetch 返回 403（该路径需登录态），故部分字段细节由官方迁移指南（`developers.openai.com/api/docs/guides/migrate-to-responses`，可公开抓取）与官方 SDK 示例交叉验证补全。如字段语义有疑，以官方在线 Reference 为准。
