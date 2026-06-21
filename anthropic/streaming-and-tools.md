# Anthropic Claude 流式响应与 Tool Use 协议调研

> 本文基于 Anthropic 官方文档整理（事件名、字段名、JSON 结构均严格取证，未自行编造）。
> 适用于 Messages API，`anthropic-version: 2023-06-01`。
> 官方文档当前模型标识示例为 `claude-opus-4-8`。

---

## 第一章：流式响应（Streaming）

### 1.1 概述

在调用 Messages API（`POST /v1/messages`）时，将请求体中的 `"stream": true` 设置后，响应不再是一次性返回完整 JSON，而是以 **Server-Sent Events（SSE）** 形式增量推送。

SSE 的基本格式是：

```text
event: <事件名>
data: <一段 JSON>

```

每一帧由两行组成：

- `event:` 行给出事件类型名（如 `message_start`、`content_block_delta`）。
- `data:` 行给出该事件的 JSON 负载。
- 两个事件之间以空行分隔（SSE 标准行为）。

同时，`data` 的 JSON 内部也会带一个 `type` 字段，其值与 `event:` 名一致（例如 `event: message_stop` 对应 `data: {"type": "message_stop"}`）。两者冗余，方便不同解析器使用。

> 官方建议：若非必要，优先使用官方 SDK（Python / TypeScript 等）的流式接口（如 Python 的 `client.messages.stream(...)`、TypeScript 的 `client.messages.stream(...)`、Go 的 `message.Accumulate(event)`、Java 的 `MessageAccumulator`）。SDK 内部会处理事件拼接、`input_json_delta` 累积、连接中断恢复等细节。直接处理裸 SSE 仅在自建 HTTP 客户端时需要。

### 1.2 事件类型全列与顺序

一次完整的流式响应遵循如下事件流：

1. `message_start`：消息开始，内含一个 `Message` 对象骨架（`content` 为空数组）。
2. 若干个内容块（content block）序列，每个块由：
   - `content_block_start`（块开始，带 `index` 与初始 `content_block`）
   - 若干个 `content_block_delta`（增量，带 `index` 与 `delta`）
   - `content_block_stop`（块结束，带 `index`）
   组成。
3. 一个或多个 `message_delta`：对顶层 `Message` 对象的更新（主要是 `stop_reason` 与 `usage`）。
4. `message_stop`：整条消息结束。

> 图：SSE 事件时序图（一次含文本块 + tool_use 块的流式响应）

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant M as 模型
    C->>A: POST /v1/messages (stream:true)
    A->>M: 转发请求
    M-->>A: 开始生成
    A-->>C: event: message_start (content:[], usage.input_tokens)
    A-->>C: event: content_block_start (index:0, type:text)
    loop 文本增量
        A-->>C: event: content_block_delta (text_delta.text)
    end
    A-->>C: event: content_block_stop (index:0)
    A-->>C: event: content_block_start (index:1, type:tool_use, input:{})
    loop 工具 input 增量
        A-->>C: event: content_block_delta (input_json_delta.partial_json)
    end
    A-->>C: event: content_block_stop (index:1)
    A-->>C: event: message_delta (stop_reason:"tool_use", usage 累计)
    A-->>C: event: message_stop
    Note over C: 拼接 partial_json 后 JSON.parse 得到完整 input
```

此外穿插：

- `ping`：保活心跳，可任意数量穿插在流中。
- `error`：流中错误事件（如 `overloaded_error`）。
- （未知事件）：官方按版本策略可能新增事件类型，代码应优雅忽略未知事件。

#### 事件总表

| 事件名 (`event:`) | `data` 关键内容 | 触发时机 | 含义 |
|---|---|---|---|
| `message_start` | `{"type":"message_start","message":{...完整 Message 骨架，content:[]，stop_reason:null，usage:{input_tokens, output_tokens}}}` | 流最开头一次 | 消息开始，给出 `id`、`model`、`role`、初始 `usage`（此时 `output_tokens` 通常为 1~3 的初始值） |
| `content_block_start` | `{"type":"content_block_start","index":N,"content_block":{...}}` | 每个内容块开始 | 声明第 N 个内容块的类型与初始字段（如 `{"type":"text","text":""}` 或 `{"type":"tool_use","id":"toolu_xxx","name":"get_weather","input":{}}`） |
| `content_block_delta` | `{"type":"content_block_delta","index":N,"delta":{...}}` | 块内多次 | 对第 N 个内容块的增量更新，`delta` 的 `type` 决定是文本、工具输入 JSON、思考内容等 |
| `content_block_stop` | `{"type":"content_block_stop","index":N}` | 每个内容块结束 | 标记第 N 个内容块结束 |
| `message_delta` | `{"type":"message_delta","delta":{"stop_reason":"...","stop_sequence":null},"usage":{...累计 usage...}}` | 所有内容块之后，可多次 | 顶层 Message 变更，主要是终态 `stop_reason` 与**累计** `usage` |
| `message_stop` | `{"type":"message_stop"}` | 流最末尾一次 | 消息结束 |
| `ping` | `{"type":"ping"}` | 任意位置穿插 | 保活心跳，可忽略 |
| `error` | `{"type":"error","error":{"type":"...","message":"..."}}` | 任意位置（如过载时） | 流中错误，如 `overloaded_error`（对应非流式下的 HTTP 529） |

> 重要：`message_delta` 中的 `usage` 字段是**累计值**（cumulative），不是增量。官方在文档中专门用 Warning 提示。

### 1.3 delta 类型

`content_block_delta` 事件中的 `delta` 字段是变化核心，其 `type` 有以下几种（与内容块类型对应）：

#### text_delta —— 文本块增量

对应 `type: "text"` 的内容块：

```sse
event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "ello frien"}}
```

- `delta.text`：本次新增的文本片段。把同一个 `index` 的所有 `text_delta.text` 顺序拼接即得到该块的完整文本。

#### input_json_delta —— 工具调用 input 增量

对应 `type: "tool_use"`（以及 `server_tool_use`）的内容块：

```sse
event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "delta": {"type": "input_json_delta", "partial_json": "{\"location\": \"San Fra"}}
```

- `delta.partial_json`：本次新增的 **JSON 字符串片段**（不是对象，是字符串）。
- 把同一个 `index` 的所有 `partial_json` 顺序字符串拼接，等 `content_block_stop` 后再 `JSON.parse`，得到该工具调用的完整 `input` 对象。
- 关键点：`partial_json` 是**字符串拼接**，不是对象合并；必须整体拼完后再 parse。可以借助 Pydantic 的 partial JSON parsing 等库做渐进解析。

> 注意（官方原文）：当前模型一次只输出一个完整的 key+value 属性，因此工具调用时事件之间可能有间隔。一旦一个 `input` 的 key/value 完成，会被拆成多条 `content_block_delta` 以 chunk 形式发出，以便未来模型支持更细粒度时无需改协议。

#### thinking_delta / signature_delta —— 扩展思考增量（附加）

当启用 extended thinking 且 `stream: true` 时：

- `thinking_delta`：对应 `type: "thinking"` 内容块，`delta.thinking` 为思考片段。
- `signature_delta`：在 `content_block_stop` 之前发送一次，`delta.signature` 用于校验思考块完整性。
- 当 `thinking.display: "omitted"` 时，不会发 `thinking_delta`，只发一个 `signature_delta` 后即关闭块。

```sse
event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "thinking_delta", "thinking": "I need to find the GCD of 1071 and 462..."}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "signature_delta", "signature": "EqQBCgIYAhIM1gbcDa9GJwZA2b3hGgxBdjrkzLoky3dl1pkiMOYds..."}}
```

### 1.4 完整流式事件序列示例（带 tool use）

以下是一次「询问天气 → Claude 调用 `get_weather` 工具」的完整流式响应，逐行注释。请求中设置了 `tool_choice: {"type":"any"}`，强制模型必须调用工具。

```sse
# 消息开始。此时 content 为空数组，usage 给出 input_tokens（含 tools 定义消耗）和 output_tokens 初始值（2）
event: message_start
data: {"type":"message_start","message":{"id":"msg_014p7gG3wDgGV9EUtLvnow3U","type":"message","role":"assistant","model":"claude-opus-4-8","stop_sequence":null,"usage":{"input_tokens":472,"output_tokens":2},"content":[],"stop_reason":null}}

# 第 0 个内容块开始：一个文本块（Claude 通常会先说一句话再调用工具）
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

# 保活心跳，可忽略
event: ping
data: {"type": "ping"}

# 文本逐 token 增量：Okay, let's check the weather for San Francisco, CA:
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Okay"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":","}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" let"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"'s"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" check"}}

# ... 省略若干 text_delta ...

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":":"}}

# 文本块结束
event: content_block_stop
data: {"type":"content_block_stop","index":0}

# 第 1 个内容块开始：tool_use 块。注意 input 初始为 {}（占位符），真实 input 由后续 input_json_delta 拼出
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01T1x1fJ34qAmk2tNTrN7Up6","name":"get_weather","input":{}}}

# 工具 input 以 partial_json 字符串片段增量发出：
# 累积后 = "{\"location\":\"San Francisco, CA\"}"
event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"location\":"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":" \"San"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":" Francisc"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"o,"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":" CA\"}"}}

# tool_use 块结束。此时可对累积的 partial_json 做 JSON.parse 得到 {"location":"San Francisco, CA"}
event: content_block_stop
data: {"type":"content_block_stop","index":1}

# 顶层消息更新：stop_reason = tool_use（表示因调用工具而停止），usage 为累计值
event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"tool_use","stop_sequence":null},"usage":{"output_tokens":89}}

# 消息结束
event: message_stop
data: {"type":"message_stop"}
```

对应的最简请求（cURL）：

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-8",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"}
          },
          "required": ["location"]
        }
      }
    ],
    "tool_choice": {"type": "any"},
    "messages": [{"role": "user", "content": "What is the weather like in San Francisco?"}],
    "stream": true
  }'
```

### 1.5 usage 在流式中的获取方式

流式下的 token 用量分两段获得：

1. **`message_start` 事件**：`data.message.usage` 给出初始 `input_tokens`（已含 `tools` 定义、系统提示等输入侧消耗）和一个很小的初始 `output_tokens`（通常 1~3，代表生成刚开始）。
   ```json
   "usage": {"input_tokens": 472, "output_tokens": 2}
   ```
2. **`message_delta` 事件**：`data.usage` 给出**累计**的 `output_tokens`（最终生成 token 数）；若启用了 prompt caching，还会带 `cache_creation_input_tokens` / `cache_read_input_tokens`；若用了 server tool，还会带 `server_tool_use` 子对象（如 `web_search_requests` 计数）。
   ```json
   "usage": {"output_tokens": 89}
   ```
   或带缓存与服务端工具：
   ```json
   "usage": {"input_tokens":10682,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":510,"server_tool_use":{"web_search_requests":1}}
   ```

> 关键：`message_delta.usage` 是**累计值**而非增量。最终用量 = `message_start` 的 input_tokens + `message_delta` 的累计 output_tokens（input 侧字段在 message_delta 中也会重新给出累计值，二者一致）。

`stop_reason` 也只在 `message_delta` 中给出终态值（`end_turn` / `tool_use` / `max_tokens` / `stop_sequence` 等），`message_start` 中为 `null`。

### 1.6 流式的坑

1. **部分 JSON 拼接（input_json_delta）**：`tool_use` 块的 `input` 不能逐 delta 解析，必须把同一 `index` 的所有 `partial_json` **字符串拼接**后，在 `content_block_stop` 再整体 `JSON.parse`。每个片段可能在键名中间、字符串中间断开（如 `" Francisc"` + `"o,"`）。若启用 `eager_input_streaming`（细粒度流式），更可能收到不完整或无效 JSON，需额外容错；若 `stop_reason: max_tokens` 提前截断，拼接结果可能不是合法 JSON。
2. **`content_block_start` 的 `input: {}` 是占位符**：`tool_use` 块开始时 `content_block.input` 是空对象 `{}`，并不代表真实 input。真实 input 来自后续 `input_json_delta`。这个类型不一致（初始对象 vs 字符串片段）是设计如此。
3. **错误事件处理**：流中随时可能收到 `event: error`（如高负载时的 `overloaded_error`）。处理时应：终止当前累积、按错误类型决定是否重试。官方示例：
   ```sse
   event: error
   data: {"type": "error", "error": {"type": "overloaded_error", "message": "Overloaded"}}
   ```
4. **连接中断 / 恢复**：
   - Claude 4.5 及更早：可把已收到的部分 assistant 内容作为新请求的 assistant 消息开头，从断点续传。
   - Claude 4.6 及以后：改为在新请求中放一条 user 消息，指示模型从上次中断处继续（如 `Your previous response was interrupted and ended with [...]. Continue from where you left off.`）。
   - 注意：`tool_use` 和 `thinking` 块**不能**部分恢复，只能从最近的 text 块续传。
5. **`message_delta.usage` 是累计**：不要把它当作增量叠加到 `message_start.usage` 上，否则会重复计数。
6. **未知事件类型**：按版本策略官方可能新增事件，代码应忽略未知 `event:` 名而非报错。

---

## 第二章：Tool Use 工具调用协议

### 2.1 概述

Tool use 让 Claude 调用你定义的函数（client tools，在应用侧执行）或 Anthropic 提供的服务端工具（server tools，如 `web_search`、`code_execution`，在 Anthropic 基础设施执行）。本文聚焦 client tools 协议。

工具通过请求体的 `tools` 顶层参数声明，每个工具定义包含：

| 字段 | 说明 |
|---|---|
| `name` | 工具名，须匹配正则 `^[a-zA-Z0-9_-]{1,64}$` |
| `description` | 详细的纯文本描述：做什么、何时用、参数含义、注意事项。**这是影响工具调用质量的最重要因素**，建议 3~4 句以上 |
| `input_schema` | 一个 [JSON Schema](https://json-schema.org/) 对象，定义入参结构（`type`/`properties`/`required` 等） |
| `input_examples`（可选） | 入参示例数组，帮助 Claude 理解复杂/嵌套/格式敏感的入参；每条须通过 `input_schema` 校验，否则 400 |
| `cache_control`（可选） | 提示缓存控制 |
| `strict`（可选） | 设为 `true` 启用 strict tool use，保证输出严格符合 schema |
| `eager_input_streaming`（可选） | 设为 `true` 启用细粒度流式，跳过服务端 JSON 校验缓冲，降低首字节延迟 |

#### `tool_choice` 选项

`tool_choice` 控制是否/如何调用工具，四种类型：

| `type` | 行为 |
|---|---|
| `auto` | Claude 自行决定是否调用工具（提供 `tools` 时的默认值） |
| `any` | 必须调用**任意一个**已提供工具，但不指定具体哪个 |
| `tool` | 强制调用**指定**工具，需配合 `name` 字段，如 `{"type":"tool","name":"get_weather"}` |
| `none` | 禁止调用任何工具（未提供 `tools` 时的默认值） |

附加字段：

- `disable_parallel_tool_use`（布尔）：
  - 配合 `auto`：保证**最多**调用一个工具。
  - 配合 `any` / `tool`：保证**恰好**调用一个工具（禁止并行）。

> 注意：`any` 和 `tool` 会让 API 预填 assistant 消息以强制使用工具，因此模型在 `tool_use` 块之前**不会**输出自然语言解释。若希望既有解释又强制调用，改用 `auto` 并在 user 消息中明示（如 `Use the get_weather tool in your response.`）。
>
> 与 extended thinking 同用时，仅 `auto` 与 `none` 兼容；`any` / `tool` 会报错。

### 2.2 请求中声明 tools

完整请求示例（定义一个 `get_weather` 工具并强制调用）：

```json
{
  "model": "claude-opus-4-8",
  "max_tokens": 1024,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          },
          "unit": {
            "type": "string",
            "enum": ["celsius", "fahrenheit"],
            "description": "The unit of temperature, either 'celsius' or 'fahrenheit'"
          }
        },
        "required": ["location"]
      },
      "input_examples": [
        {"location": "San Francisco, CA", "unit": "fahrenheit"},
        {"location": "Tokyo, Japan", "unit": "celsius"}
      ]
    }
  ],
  "tool_choice": {"type": "any"},
  "messages": [
    {"role": "user", "content": "What's the weather like in San Francisco?"}
  ]
}
```

### 2.3 响应中的 tool_use content block

当 Claude 决定调用 client tool 时，响应 `stop_reason` 为 `"tool_use"`，`content` 数组中包含一个或多个 `tool_use` 块：

```json
{
  "id": "msg_01Aq9w938a90dw8q",
  "model": "claude-opus-4-8",
  "stop_reason": "tool_use",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll check the current weather in San Francisco for you."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": { "location": "San Francisco, CA", "unit": "celsius" }
    }
  ]
}
```

`tool_use` 块字段：

| 字段 | 说明 |
|---|---|
| `type` | 固定 `"tool_use"` |
| `id` | 本次工具调用的唯一标识（形如 `toolu_xxx`），后续 `tool_result` 须用它匹配 |
| `name` | 调用的工具名 |
| `input` | 入参对象，符合该工具的 `input_schema` |

> 与 OpenAI 等不同：Claude API **不**用独立的 `tool` / `function` 角色，而是把 `tool_use` 放在 `assistant` 消息的 `content` 数组里，把 `tool_result` 放在 `user` 消息的 `content` 数组里。

### 2.4 多轮工具调用闭环

完整的 agentic loop：

1. **首次请求**：用户问问题，带 `tools` 定义。
2. **Claude 返回**：`stop_reason: "tool_use"`，`content` 含 `tool_use` 块（带 `id` / `name` / `input`）。
3. **应用执行工具**：在本地或远程执行该工具，得到结果。
4. **回传 tool_result**：发起第二次请求，消息历史中追加：
   - `assistant` 消息（原样回传上一步 Claude 的 `content`，含 `tool_use` 块）
   - `user` 消息，其 `content` 数组里放 `tool_result` 块
5. **Claude 继续**：拿到结果后继续生成最终回答（或再次调用工具，循环往复）。

> 图：tool-use 两轮闭环时序图（用户问天气 → 调 get_weather → 回传 tool_result → 最终回答）

```mermaid
sequenceDiagram
    participant U as 用户
    participant App as 应用
    participant API as API
    participant T as 本地工具
    U->>App: "旧金山天气如何？"
    App->>API: 请求1 messages:[user] + tools:[get_weather]
    API-->>App: stop_reason:"tool_use" + content:[tool_use(id,name,input)]
    App->>T: 执行 get_weather(input)
    T-->>App: "15 degrees"
    App->>API: 请求2 messages:[user, assistant(tool_use), user(tool_result)]
    Note over App,API: assistant.content 原样回传 tool_use；<br/>user.content 放 tool_result(tool_use_id)
    API-->>App: stop_reason:"end_turn" + 最终文本回答
    App-->>U: "旧金山现在 15 度。"
```

#### `tool_result` content block 结构

放在 `user` 角色消息的 `content` 数组中：

| 字段 | 说明 |
|---|---|
| `type` | 固定 `"tool_result"` |
| `tool_use_id` | 对应的 `tool_use.id`，用于配对 |
| `content`（可选） | 工具结果。可以是字符串（如 `"15 degrees"`），或嵌套内容块数组（`text` / `image` / `document` 类型），或文档块 |
| `is_error`（可选） | 布尔。`true` 表示工具执行出错 |

成功结果示例：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "15 degrees"
    }
  ]
}
```

带图片的结果：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": [
        {"type": "text", "text": "15 degrees"},
        {"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": "/9j/4AAQ..."}}
      ]
    }
  ]
}
```

空结果（仍须回传 `tool_use_id`）：

```json
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9"}
  ]
}
```

错误结果（`is_error: true`，Claude 会据此调整回答）：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "ConnectionError: the weather service API is not available (HTTP 500)",
      "is_error": true
    }
  ]
}
```

> 安全提示：`tool_result` 内容常来自不可信外部源（网页、邮件、上传文件、第三方 API）。将其视作不可信，**保持在 `tool_result` 块内**，不要搬到 `system` 提示或裸 `user` 文本中，以防间接提示注入。

### 2.5 parallel tool use（并行工具调用）

默认情况下，Claude 可在单个 assistant 回合内返回**多个** `tool_use` 块。并行调用时：

- 一次 assistant 消息的 `content` 数组里含多个 `tool_use` 块，`stop_reason` 仍为 `"tool_use"`。
- **执行顺序由你决定**：可并发（`Promise.all` / `asyncio.gather`）、可顺序、可混合。独立的只读操作适合并发；有副作用或顺序依赖的适合顺序执行。
- **所有 `tool_result` 必须放在同一条 `user` 消息中一次性回传**，不能拆成多条 user 消息。否则会破坏后续并行调用的能力。
- 若决定不执行某个调用（如批量顺序执行时前一个失败），仍须为它返回 `tool_result`，`is_error: true` 并简述原因：
  ```json
  {"type": "tool_result", "tool_use_id": "toolu_02", "is_error": true, "content": "Not executed: the preceding write_file call failed."}
  ```

#### 禁用并行

- `tool_choice: {"type":"auto", "disable_parallel_tool_use": true}` → 至多一个工具。
- `tool_choice: {"type":"any", "disable_parallel_tool_use": true}` 或 `{"type":"tool","name":"...","disable_parallel_tool_use": true}` → 恰好一个工具。

#### 历史格式正确性（影响后续并行倾向）

错误写法（拆成两条 user 消息，会“教会”模型避免并行）：

```json
[
  {"role": "assistant", "content": [tool_use_1, tool_use_2]},
  {"role": "user", "content": [tool_result_1]},
  {"role": "user", "content": [tool_result_2]}
]
```

正确写法（合并为一条 user 消息）：

```json
[
  {"role": "assistant", "content": [tool_use_1, tool_use_2]},
  {"role": "user", "content": [tool_result_1, tool_result_2]}
]
```

### 2.6 流式 tool use 的 input_json_delta 拼接逻辑（重点）

流式下，`tool_use` 块的 `input` 不是一次性给出，而是按下列契约增量拼出：

**累积契约（accumulation contract）：**

1. 收到 `content_block_start` 且 `content_block.type == "tool_use"` 时，初始化空字符串：`input_json = ""`（注意 `content_block.input` 此时是 `{}` 占位符，**不要**用它）。
2. 对每个 `content_block_delta` 且 `delta.type == "input_json_delta"`，追加：`input_json += delta.partial_json`。
3. 收到 `content_block_stop`（对应同一 `index`）时，解析累积串：`parsed = JSON.parse(input_json)`，得到最终 `input` 对象。

`partial_json` 片段可能在键名/字符串中间断开，例如：

```
""  →  "{\"location\":"  →  " \"San"  →  " Francisc"  →  "o,"  →  " CA\"}"
```

拼接后：`{"location":"San Francisco, CA"}`。

#### 细粒度流式（fine-grained tool streaming）

在工具定义上加 `"eager_input_streaming": true`，可跳过服务端 JSON 校验缓冲，更早开始流式输出大参数（如长文本写入文件）。代价：

- 可能收到**无效或不完整**的 JSON 片段，需自行容错。
- 若 `stop_reason: max_tokens` 提前截断，`input_json` 可能不是合法 JSON，需特殊处理。
- 把无效 JSON 回传模型时，可包一层对象：`{"INVALID_JSON": "<原始串>"}`，并正确转义。

#### 手动累积代码示例（Python）

```python
import json
import anthropic

client = anthropic.Anthropic()

tool_inputs: dict[int, str] = {}  # content block index -> 累积的 JSON 字符串

with client.messages.stream(
    model="claude-opus-4-8",
    max_tokens=1024,
    tools=[{
        "name": "get_weather",
        "description": "Get current weather for a city",
        "eager_input_streaming": True,
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    }],
    messages=[{"role": "user", "content": "Weather in Paris?"}],
) as stream:
    for event in stream:
        match event.type:
            case "content_block_start" if event.content_block.type == "tool_use":
                tool_inputs[event.index] = ""
            case "content_block_delta" if event.delta.type == "input_json_delta":
                tool_inputs[event.index] += event.delta.partial_json
            case "content_block_stop" if event.index in tool_inputs:
                parsed = json.loads(tool_inputs[event.index])
                print(f"Tool input: {parsed}")
```

> 优先用 SDK 自带的 accumulator（如 Python 的 `stream.get_final_message()`、Go 的 `message.Accumulate(event)`、Java 的 `MessageAccumulator`），除非需要在块关闭前对部分输入做反应（如进度条），才用手动模式。

### 2.7 完整两轮 curl 示例

场景：用户问旧金山天气 → Claude 调用 `get_weather` → 应用执行（模拟返回 15 度）→ 回传结果 → Claude 给出最终回答。

#### 第一轮：声明工具并请求

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-8",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"}
          },
          "required": ["location"]
        }
      }
    ],
    "messages": [
      {"role": "user", "content": "What is the weather like in San Francisco?"}
    ]
  }'
```

#### 第一轮响应：Claude 返回 tool_use

```json
{
  "id": "msg_01Aq9w938a90dw8q",
  "model": "claude-opus-4-8",
  "stop_reason": "tool_use",
  "role": "assistant",
  "content": [
    {"type": "text", "text": "I'll check the current weather in San Francisco for you."},
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": {"location": "San Francisco, CA"}
    }
  ]
}
```

应用侧：解析 `tool_use` 块，取出 `name`、`id`、`input`；执行 `get_weather(input)`，得到结果（如 `"15 degrees"`）。

#### 第二轮：回传 tool_result 并继续

消息历史需包含：原 user 消息 + 上一步 assistant 的完整 `content` + 新 user 消息（含 `tool_result`）。

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-8",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"}
          },
          "required": ["location"]
        }
      }
    ],
    "messages": [
      {"role": "user", "content": "What is the weather like in San Francisco?"},
      {"role": "assistant", "content": [
        {"type": "text", "text": "I'\''ll check the current weather in San Francisco for you."},
        {"type": "tool_use", "id": "toolu_01A09q90qw90lq917835lq9", "name": "get_weather", "input": {"location": "San Francisco, CA"}}
      ]},
      {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9", "content": "15 degrees"}
      ]}
    ]
  }'
```

#### 第二轮响应：Claude 拿到结果后给出最终回答

```json
{
  "id": "msg_01B...",
  "model": "claude-opus-4-8",
  "stop_reason": "end_turn",
  "role": "assistant",
  "content": [
    {"type": "text", "text": "The current weather in San Francisco is 15 degrees."}
  ]
}
```

此时 `stop_reason` 为 `"end_turn"`，闭环完成。若 Claude 认为还需调用其他工具，会再次返回 `stop_reason: "tool_use"`，循环继续。

### 2.8 常见坑

1. **`tool_result` 必须放在 `user` 角色消息里**：Claude API 不使用 `tool` / `function` 角色。`tool_use` 在 `assistant` 消息，`tool_result` 在 `user` 消息。
2. **`tool_result` 必须紧跟其对应 `tool_use`**：assistant 的 tool_use 消息与下一条 user 的 tool_result 消息之间不能插入其他消息，否则报错 `tool_use ids were found without tool_result blocks immediately after`。
3. **`tool_result` 必须在 user content 数组中排在最前**：若同一 user 消息里既有 `tool_result` 又有 `text`，`tool_result` 必须在前。错误写法（400）：
   ```json
   {"role":"user","content":[
     {"type":"text","text":"Here are the results:"},
     {"type":"tool_result","tool_use_id":"toolu_01"}
   ]}
   ```
   正确写法：
   ```json
   {"role":"user","content":[
     {"type":"tool_result","tool_use_id":"toolu_01","content":"15 degrees"},
     {"type":"text","text":"What should I do next?"}
   ]}
   ```
4. **`tool_use_id` 配对**：每个 `tool_result.tool_use_id` 必须精确匹配某个 `tool_use.id`。并行调用时，所有 `tool_result` 一次性放在同一条 user 消息里，顺序可与 `tool_use` 不同，但 id 必须一一对应。
5. **`is_error` 用法**：
   - 工具自身执行出错（网络异常等）→ `is_error: true` + 错误描述（建议写明原因和下一步，如 `"Rate limit exceeded. Retry after 60 seconds."`）。
   - 工具调用本身无效（缺参数等）→ 也可用 `is_error: true` 回传，Claude 会重试 2~3 次修正后再向用户道歉。彻底消除无效调用可用 `strict: true`。
   - 服务端工具出错（如 web search 的 `too_many_requests` / `invalid_input` / `max_uses_exceeded` / `query_too_long` / `unavailable`）→ 由 Claude 透明处理，无需应用侧管 `is_error`。
6. **`content_block_start` 的 `input: {}` 是占位符**（流式）：不要把它当作真实 input；真实 input 来自 `input_json_delta` 拼接。
7. **`tool_choice: any/tool` 会预填 assistant**：导致 `tool_use` 前没有自然语言解释；且与 extended thinking 不兼容（仅 `auto` / `none` 可用）。
8. **`disable_parallel_tool_use` 的语义差异**：配合 `auto` 是“至多一个”，配合 `any`/`tool` 是“恰好一个”。
9. **间接提示注入**：`tool_result` 内容常不可信，保持在块内、勿搬入 system/裸 user 文本。
10. **token 计费**：`tools` 参数（名称/描述/schema）、`tool_use` 块、`tool_result` 块都计入 token；API 还会自动注入 tool use 系统提示（不同模型 `auto/none` vs `any/tool` 的额外 token 数不同，详见官方计费表）。

---

## 参考 URL

- Streaming messages: https://platform.claude.com/docs/en/api/streaming （旧地址 https://docs.claude.com/en/api/streaming 已 301 跳转至此）
- Messages API（`stream` 参数）: https://docs.anthropic.com/en/api/messages
- Tool use overview: https://platform.claude.com/docs/en/build-with-claude/tool-use （旧地址 https://docs.claude.com/en/docs/build-with-claude/tool-use 已 302 跳转）
- Define tools: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- Handle tool calls: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
- Parallel tool use: https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use
- Fine-grained tool streaming: https://platform.claude.com/docs/en/agents-and-tools/tool-use/fine-grained-tool-streaming
- Stop reasons and fallback: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
