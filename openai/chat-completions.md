# OpenAI Chat Completions API 协议详解

> 本文基于 OpenAI 官方文档（API Reference、Structured Outputs Guide、Function Calling Guide、Reasoning Models Guide、Models 列表）整理，覆盖截至 2026 年 6 月仍在售的模型。文末附参考 URL。

---

## 1. 概述

Chat Completions API 是 OpenAI 经典的对话补全接口，用于给定一组 messages（消息列表），让模型返回一个补全响应。

- **端点**：`POST https://api.openai.com/v1/chat/completions`
- **协议**：HTTP/JSON，请求体 `Content-Type: application/json`
- **认证**：HTTP Bearer Token
  ```http
  Authorization: Bearer $OPENAI_API_KEY
  ```
  若账号属于多个组织/项目，可额外携带：
  ```http
  OpenAI-Organization: $ORGANIZATION_ID
  OpenAI-Project: $PROJECT_ID
  ```
- **REST 版本**：当前 `v1`（`openai-version` 响应头为 `2020-10-01`）。

### 在产品线中的定位

OpenAI 当前的 LLM 调用接口有三套：

| 接口 | 定位 |
| --- | --- |
| **Chat Completions**（`/v1/chat/completions`） | 经典无状态对话接口，仍被广泛支持，向后兼容性最好 |
| **Responses**（`/v1/responses`） | 新一代接口，原生支持多轮 stateful、内置工具、reasoning items |
| **Realtime**（`/v1/realtime`） | 低延迟语音/音频会话（WebRTC/WebSocket/SIP） |

> 官方建议：reasoning 模型（o 系列、GPT-5.x）在 Responses API 上能获得更好的智能与性能，但 Chat Completions 仍然完全支持。

### 支持的模型（仍可购买）

文档中的示例优先使用以下在售模型 ID：

| 模型 ID | 类型 | 上下文 | 备注 |
| --- | --- | --- | --- |
| `gpt-4o` | 旗舰多模态 | 128K | 文本+图像输入，文本输出，支持 Structured Outputs、Function Calling |
| `gpt-4o-mini` | 轻量多模态 | 128K | 性价比首选，支持 Structured Outputs |
| `gpt-4o-audio-preview` | 音频多模态 | 128K | 支持音频输入/输出 |
| `o1`、`o1-pro` | reasoning 模型 | 200K | 通过 `reasoning_effort` 控制思考深度 |
| `o3-mini` | reasoning 模型 | 200K | 低成本推理 |
| `o3`、`o4-mini` | reasoning 模型 | 200K | 新一代推理模型 |
| `gpt-5.5` / `gpt-5.4` / `gpt-5.4-mini` | 新一代 reasoning 模型 | 1M / 1M / 400K | 当前旗舰，支持 `reasoning.effort` |

> ⚠️ 已停售（如 `gpt-3.5-turbo-0301`、`gpt-4-0314`、`text-davinci-003`）不在本文档范围内。

---

## 2. 请求结构

请求体为 JSON 对象，下表覆盖全部主要字段（按官方 schema 顺序）。

| 字段名 | 类型 | 必填 | 默认 | 含义 |
| --- | --- | --- | --- | --- |
| `model` | string | ✅ 是 | — | 模型 ID，如 `gpt-4o`、`gpt-4o-mini`、`o1`、`o3-mini` |
| `messages` | array | ✅ 是 | — | 对话消息列表，见 [§3](#3-messages-数组结构) |
| `temperature` | number | 否 | `1` | 采样温度，范围 `0–2`；越高越随机。o 系列/reasoning 模型仅支持 `1` |
| `top_p` | number | 否 | `1` | nucleus sampling，`0–1`；与 `temperature` 建议二选一 |
| `n` | integer | 否 | `1` | 一次生成多少个候选答案，对应 `choices` 数组长度 |
| `stream` | boolean | 否 | `false` | 是否以 SSE 流式返回，见 [§6](#6-流式-streamtrue) |
| `stream_options` | object | 否 | `null` | 流式选项，见下文 |
| `stop` | string \| array | 否 | `null` | 1 个字符串或最多 4 个字符串，命中即停止生成 |
| `max_tokens` | integer | 否 | `inf` | **已对 o 系列废弃**，生成上限（含 reasoning tokens），见 [§10](#10-常见坑) |
| `max_completion_tokens` | integer | 否 | `inf` | 新参数，o 系列/reasoning 模型必须用此替代 `max_tokens` |
| `presence_penalty` | number | 否 | `0` | `-2.0–2.0`，正值鼓励引入新 token |
| `frequency_penalty` | number | 否 | `0` | `-2.0–2.0`，正值降低已出现 token 的复用 |
| `logit_bias` | map | 否 | `null` | `{token_id: -100~100}`，调节特定 token 出现概率 |
| `logprobs` | boolean | 否 | `false` | 是否返回每个 token 的对数概率 |
| `top_logprobs` | integer | 否 | `null` | 每个位置返回前 N 个候选 token（`0–20`），需 `logprobs=true` |
| `response_format` | object | 否 | `null` | 强制输出格式（JSON 模式 / Structured Outputs），见 [§8](#8-response_format--structured-outputs) |
| `seed` | integer | 否 | `null` | 尽力确定性采样；配合 `system_fingerprint` 判断后端是否变更 |
| `tools` | array | 否 | `null` | 可调用工具定义（function / custom），见 [§7](#7-functiontool-calling) |
| `tool_choice` | string \| object | 否 | `auto`（有 tools 时）/ `none`（无 tools 时） | 工具调用策略 |
| `parallel_tool_calls` | boolean | 否 | `true` | 是否允许一轮内并行调用多个工具 |
| `user` | string | 否 | `null` | 终端用户标识，用于滥用监控 |
| `reasoning_effort` | string | 否 | 模型相关 | **仅 o 系列/reasoning 模型**：`minimal` / `low` / `medium` / `high`；GPT-5.x 在 Chat Completions 上也接受此字段 |
| `store` | boolean | 否 | `false`（Chat Completions） | 是否在服务端存储此次补全以便后续 `chat.completions.retrieve` |
| `metadata` | map | 否 | `null` | 附加键值对（最多 16 对，key ≤64 字符，value ≤512 字符） |
| `service_tier` | string | 否 | `auto` | `auto` / `default` / `flex` / `priority`，影响计费与延迟 |
| `modalities` | array | 否 | `["text"]` | 输出模态，`text` 或 `["text","audio"]`（音频模型） |
| `audio` | object | 否 | `null` | 音频输出参数（`voice`、`format`） |
| `prediction` | object | 否 | `null` | Predicted Outputs，传入静态预期内容以加速 |
| `web_search_options` | object | 否 | `null` | 内置 Web Search 工具配置 |

### `stream_options` 子字段

| 子字段 | 类型 | 默认 | 含义 |
| --- | --- | --- | --- |
| `include_usage` | boolean | `false` | 若 `true`，最后会额外发一个含 `usage` 字段、`choices` 为空数组的 chunk |
| `include_obfuscation` | boolean | `true` | 是否启用流混淆（在 delta 增加 `obfuscation` 字段以平滑 payload 大小，缓解侧信道攻击）；信任网络链路可设 `false` 节省带宽 |

---

## 3. messages 数组结构

`messages` 是对话历史的有序数组，每个元素是一个对象，`role` 字段决定其结构。Chat Completions 支持 6 种 role。

### 3.1 role 取值

| role | 谁产生 | 用途 |
| --- | --- | --- |
| `system` | 开发者 | 全局指令；o1 及更新模型应改用 `developer` |
| `developer` | 开发者 | 替代 `system` 的开发指令，o1 及以后模型专用 |
| `user` | 终端用户 | 用户提问/上下文 |
| `assistant` | 模型 | 模型上一轮回复（含可能的 `tool_calls`） |
| `tool` | 开发者 | 工具执行结果，回传给模型 |
| `function` | 开发者 | **已废弃**，由 `tool` 替代 |

### 3.2 各 role 的字段

#### system / developer 消息

```jsonc
{
  "role": "system",          // 或 "developer"
  "content": "You are a helpful assistant.",
  "name": "optional-participant-name"
}
```
> 对 system/developer 消息，`content` 只能是纯字符串或纯 `text` part 数组，**不支持图像/音频**。

#### user 消息（支持多模态）

```jsonc
{
  "role": "user",
  "content": "What's in this image?",   // 纯文本
  "name": "alice"
}
```
或 `content` 为多模态数组：

```jsonc
{
  "role": "user",
  "content": [
    {"type": "text", "text": "What's in this image?"},
    {"type": "image_url", "image_url": {"url": "https://...png", "detail": "auto"}},
    {"type": "input_audio", "input_audio": {"data": "<base64>", "format": "wav"}}
  ]
}
```

##### `content` part 类型对照

| type | 字段 | 适用 role | 说明 |
| --- | --- | --- | --- |
| `text` | `text: string` | system/developer/user/tool/assistant | 文本片段 |
| `image_url` | `image_url: {url, detail}` | user | `url` 可为 http(s) URL 或 `data:image/...;base64,...`；`detail` ∈ `auto`/`low`/`high` |
| `input_audio` | `input_audio: {data, format}` | user | `data` 为 base64 音频；`format` ∈ `wav`/`mp3` |
| `file` | `file: {file_id \| file_data, filename}` | user | 文件输入，可用于 text 生成 |
| `refusal` | `refusal: string` | assistant | 模型拒绝消息的内容 |

#### assistant 消息

```jsonc
{
  "role": "assistant",
  "content": "Sure, let me check...",   // 可空，若同时有 tool_calls
  "refusal": "I can't help with that.", // 拒绝时
  "tool_calls": [ /* 见下 */ ],
  "audio": {"id": "audio_abc"}           // 多轮音频时回传上轮 audio id
}
```

> **重点**：当 assistant 调用工具时，`content` 可以省略/为空，但 `tool_calls` 必须给出。

#### tool 消息（工具结果回传）

```jsonc
{
  "role": "tool",
  "content": "22°C, partly cloudy",
  "tool_call_id": "call_abc123"          // 必填，对应 assistant.tool_calls[].id
}
```
`content` 只允许字符串或纯 `text` part 数组。

### 3.3 assistant 的 `tool_calls` 结构

模型决定调用工具时，`choices[].message.tool_calls` 是数组：

```jsonc
[
  {
    "id": "call_abc123",
    "type": "function",
    "function": {
      "name": "get_weather",
      "arguments": "{\"location\":\"Paris\"}"
    }
  }
]
```

- `arguments` 是**字符串形式的 JSON**，模型不保证一定合法，调用方必须 `json.loads` 后校验。
- `type` 目前仅支持 `"function"`（也出现了实验性的 `"custom"`）。
- **流式**场景下，`tool_calls` 的每个对象额外有 `index` 字段，用于在增量 chunk 中拼接同一 call。

---

## 4. 响应结构

非流式响应返回 `ChatCompletion` 对象：

```jsonc
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1718947200,
  "model": "gpt-4o-2024-08-06",
  "choices": [ /* 见下 */ ],
  "usage": { /* 见下 */ },
  "system_fingerprint": "fp_4470982c7d",   // 已废弃
  "service_tier": "default"
}
```

### 4.1 顶层字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `id` | string | 本次补全唯一 ID |
| `object` | `"chat.completion"` | 对象类型 |
| `created` | number | Unix 时间戳（秒） |
| `model` | string | 实际使用的模型（可能是带日期后缀的快照） |
| `choices` | array | 候选结果，`n`>1 时有多项 |
| `usage` | object \| null | token 使用统计，见下 |
| `system_fingerprint` | string \| null | **已废弃**，后端配置指纹；用 `seed` 时辅助判断确定性 |
| `service_tier` | string \| null | 实际使用的服务层级 |
| `moderation` | object \| null | 启用 Moderated Completions 时返回内容审核结果 |

### 4.2 `choices[]` 字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `index` | number | 该 choice 在数组中的下标 |
| `message` | object | 生成的消息，结构同 §3.2 assistant 消息 |
| `finish_reason` | string | 终止原因，见 [§5](#5-finish_reason-枚举) |
| `logprobs` | object \| null | 对数概率信息，含 `content` 与 `refusal` 两个数组 |

### 4.3 `message` 字段（响应内）

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `role` | `"assistant"` | 恒为 assistant |
| `content` | string \| null | 文本内容；调用工具时可能为 `null` |
| `refusal` | string \| null | 拒绝消息（安全策略触发时） |
| `tool_calls` | array \| null | 模型生成的工具调用 |
| `annotations` | array \| null | 注释，如 Web Search 返回的 `url_citation` |
| `audio` | object \| null | 音频输出（请求了 `modalities:["audio"]` 时） |

### 4.4 `usage` 字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `prompt_tokens` | integer | 输入 token 数 |
| `completion_tokens` | integer | 输出 token 数 |
| `total_tokens` | integer | `prompt + completion` |
| `prompt_tokens_details` | object | 含 `cached_tokens`（缓存命中数） |
| `completion_tokens_details` | object | reasoning 模型含 `reasoning_tokens`（不可见但计费的推理 token） |

---

## 5. finish_reason 枚举

| 值 | 含义 |
| --- | --- |
| `stop` | 自然停止或命中 `stop` 序列 |
| `length` | 达到 `max_tokens` / `max_completion_tokens` 上限 |
| `tool_calls` | 模型决定调用工具（生成了 `tool_calls`） |
| `content_filter` | 内容被安全过滤拦截 |
| `function_call` | **已废弃**，旧版 `functions` 接口触发；新代码请用 `tool_calls` |

---

## 6. 流式（stream=true）

设置 `"stream": true` 后，响应以 **SSE（Server-Sent Events）** 格式逐 chunk 返回，每个 chunk 是一个 `ChatCompletionChunk` 对象。

> 图：流式 SSE chunks 时序（delta 增量 → finish_reason → data:[DONE]）

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: POST /v1/chat/completions (stream:true, stream_options.include_usage:true)
    A-->>C: chunk: delta.role="assistant", delta.content="", finish_reason:null
    loop 文本增量
        A-->>C: chunk: delta.content="<text>", finish_reason:null
    end
    A-->>C: chunk: delta={}, finish_reason:"stop"
    opt include_usage=true
        A-->>C: chunk: choices=[], usage={prompt_tokens,completion_tokens}
    end
    A-->>C: data: [DONE]
```

### 6.1 数据格式

```
data: {"id":"chatcmpl-abc","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-abc","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":" world"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

### 6.2 `delta` 结构（增量）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `role` | string | 仅首个 chunk 携带，值为 `assistant` |
| `content` | string | 文本增量片段 |
| `tool_calls` | array | 工具调用增量，见下 |
| `refusal` | string | 拒绝消息增量 |

### 6.3 `delta.tool_calls` 增量拼接

```jsonc
{"index": 0, "id": "call_abc", "type": "function",
 "function": {"name": "get_weather", "arguments": "{\"loc"}}
```
- `index`：用于区分同一轮内的不同 tool call；
- `id`、`function.name`：仅该 call 的首个增量出现；
- `function.arguments`：**字符串增量**，需累加拼接，最终再 `json.loads`。

### 6.4 终止与 usage

- 流以 `data: [DONE]\n\n` 结束。
- 若 `stream_options.include_usage=true`，会在 `[DONE]` **之前**多发一个 chunk：`choices` 为空数组、`usage` 含整次请求的 token 统计。
- 其余 chunk 的 `usage` 字段为 `null`。
- ⚠️ 若流被中断/取消，可能收不到最后一个含 `usage` 的 chunk。

### 6.5 `ChatCompletionChunk` 顶层字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 同一次补全所有 chunk 共享 |
| `object` | `"chat.completion.chunk"` | 恒定 |
| `created` | number | Unix 时间戳，所有 chunk 相同 |
| `model` | string | 模型名 |
| `choices` | array | 见 §6.2；含 usage 的最后 chunk 可为空 |
| `usage` | object \| null | 仅 `include_usage=true` 的最后 chunk 有值 |

---

## 7. Function/Tool calling

Function calling（又称 Tool calling）让模型能调用应用侧定义的函数，从外部系统取数或执行动作。

### 7.1 定义工具：`tools`

```jsonc
[
  {
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Retrieves current weather for the given location.",
      "parameters": {
        "type": "object",
        "properties": {
          "location": {"type": "string", "description": "City and country"},
          "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
        },
        "required": ["location", "unit"],
        "additionalProperties": false
      },
      "strict": true
    }
  }
]
```

#### `function` 子字段

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `name` | ✅ | 函数名，仅 `[a-zA-Z0-9_-]`，≤64 字符 |
| `description` | 否 | 何时/如何使用，强烈建议写清 |
| `parameters` | 否 | JSON Schema 描述入参 |
| `strict` | 否 | `true` 强制严格模式（Structured Outputs），见 §8 |

### 7.2 `tool_choice` 选项

| 取值 | 行为 |
| --- | --- |
| `"none"` | 不调用任何工具，只生成消息 |
| `"auto"` | 默认；模型自主决定调 0/1/多个工具 |
| `"required"` | 必须至少调用一个工具 |
| `{"type":"function","function":{"name":"get_weather"}}` | 强制调用指定函数 |
| `{"type":"allowed_tools","mode":"auto"\|"required","tools":[{"type":"function","function":{"name":"..."}}]}` | 仅允许调用指定子集（便于复用 prompt cache） |

### 7.3 `parallel_tool_calls`

- 默认 `true`，模型可在**同一轮**返回多个 `tool_calls`。
- 设 `false` 则每轮至多 1 个。
- ⚠️ 与 OpenAI 内置工具（Web Search、File Search 等）一起用时**不支持**并行。

### 7.4 多轮闭环

Tool calling 是一个多步对话，典型流程：

```
1. 用户提问 + tools 定义 → 请求
2. 模型返回 assistant message，含 tool_calls
3. 应用侧执行对应函数，得到结果
4. 把结果以 role=tool 消息回传（tool_call_id 对应）
5. 模型基于结果继续生成（或再次调用工具）
```

> 图：tool calling 多轮闭环（assistant.tool_calls → tool role 回传 → 继续生成）

```mermaid
sequenceDiagram
    participant U as 用户
    participant App as 应用
    participant API as API
    participant F as 本地函数
    U->>App: "巴黎天气如何？"
    App->>API: 请求1 messages:[user] + tools:[get_weather]
    API-->>App: choices[].message.tool_calls[id=call_abc], finish_reason:"tool_calls"
    App->>F: 执行 get_weather(arguments)
    F-->>App: "18°C, sunny"
    App->>API: 请求2 messages:[user, assistant(tool_calls), tool(tool_call_id=call_abc)]
    Note over App,API: assistant.content 可为 null；<br/>tool 消息 tool_call_id 须一一对应
    API-->>App: choices[].message.content="It's 18°C...", finish_reason:"stop"
    App-->>U: "巴黎 18°C，晴天。"
```

#### 第 1 步：发起请求

```jsonc
{
  "model": "gpt-4o",
  "messages": [
    {"role": "user", "content": "What's the weather in Paris?"}
  ],
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Get current weather.",
      "parameters": {
        "type": "object",
        "properties": {"location": {"type": "string"}},
        "required": ["location"],
        "additionalProperties": false
      },
      "strict": true
    }
  }],
  "tool_choice": "auto"
}
```

#### 第 2 步：模型返回 tool_calls

```jsonc
{
  "choices": [{
    "index": 0,
    "finish_reason": "tool_calls",
    "message": {
      "role": "assistant",
      "content": null,
      "tool_calls": [{
        "id": "call_abc123",
        "type": "function",
        "function": {"name": "get_weather", "arguments": "{\"location\":\"Paris\"}"}
      }]
    }
  }]
}
```

#### 第 3+4 步：把工具结果回传

```jsonc
{
  "model": "gpt-4o",
  "messages": [
    {"role": "user", "content": "What's the weather in Paris?"},
    {"role": "assistant", "content": null, "tool_calls": [
      {"id": "call_abc123", "type": "function",
       "function": {"name": "get_weather", "arguments": "{\"location\":\"Paris\"}"}}
    ]},
    {"role": "tool", "tool_call_id": "call_abc123", "content": "18°C, sunny"}
  ],
  "tools": [/* 同上 */]
}
```

#### 第 5 步：模型给出最终答复

```jsonc
{"choices": [{"finish_reason": "stop",
  "message": {"role": "assistant", "content": "It's currently 18°C and sunny in Paris."}}]}
```

> **reasoning 模型注意**：o 系列/GPT-5.x 在 tool calling 多轮中，应把上一轮返回的 reasoning items 一并回传，否则会损失思考上下文。Chat Completions API 上 reasoning items 不可见，建议改用 Responses API。

---

## 8. response_format / Structured Outputs

`response_format` 强制模型输出结构化 JSON，有两种模式。

### 8.1 模式对比

| | JSON Mode | Structured Outputs |
| --- | --- | --- |
| 输出合法 JSON | ✅ | ✅ |
| 遵循 schema | ❌ | ✅（strict mode） |
| 兼容模型 | `gpt-4o`/`gpt-4o-mini` 等所有 4o 系列 | `gpt-4o-mini-2024-07-18`、`gpt-4o-2024-08-06` 及之后 |
| 启用方式 | `{"type":"json_object"}` | `{"type":"json_schema","json_schema":{...}}` |

### 8.2 JSON Mode（`json_object`）

```jsonc
"response_format": {"type": "json_object"}
```
- 必须在 messages 中显式提到 "JSON"，否则可能无限输出空白直至 token 上限。
- 仅保证是合法 JSON，不保证字段名/结构。

### 8.3 Structured Outputs（`json_schema`，strict）

```jsonc
"response_format": {
  "type": "json_schema",
  "json_schema": {
    "name": "math_reasoning",
    "strict": true,
    "schema": {
      "type": "object",
      "properties": {
        "steps": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "explanation": {"type": "string"},
              "output": {"type": "string"}
            },
            "required": ["explanation", "output"],
            "additionalProperties": false
          }
        },
        "final_answer": {"type": "string"}
      },
      "required": ["steps", "final_answer"],
      "additionalProperties": false
    }
  }
}
```

#### strict 模式硬性要求

1. 每个对象必须设 `additionalProperties: false`；
2. `properties` 中**所有字段都必须列在 `required`** 里（用 `["string","null"]` 联合类型模拟可选）；
3. 根对象必须是 `object`，不能是 `anyOf`；
4. 最多 5000 个属性、10 层嵌套；
5. 支持类型：`string`/`number`/`integer`/`boolean`/`object`/`array`/`enum`/`anyOf`；
6. 不支持：`allOf`、`not`、`if/then/else`、`dependentRequired` 等；
7. `refusal` 字段：当模型因安全原因拒绝时，响应 `message.refusal` 会带拒绝文本（不保证符合 schema）。

#### 支持的 string `format`

`date-time`、`time`、`date`、`duration`、`email`、`hostname`、`ipv4`、`ipv6`、`uuid`，以及 `pattern`（正则）。

---

## 9. 完整示例

### 9.1 普通 curl 请求

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "system", "content": "You are a concise assistant."},
      {"role": "user", "content": "Explain SSE in one sentence."}
    ],
    "temperature": 0.7,
    "max_completion_tokens": 100
  }'
```

#### 响应

```json
{
  "id": "chatcmpl-9zXj0123abc",
  "object": "chat.completion",
  "created": 1718947200,
  "model": "gpt-4o-mini-2024-07-18",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "SSE (Server-Sent Events) is an HTTP-based protocol where a server pushes updates to a client over a long-lived connection."
      },
      "finish_reason": "stop",
      "logprobs": null
    }
  ],
  "usage": {
    "prompt_tokens": 24,
    "completion_tokens": 32,
    "total_tokens": 56
  }
}
```

### 9.2 带 tool_calls 的请求与响应

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [
      {"role": "user", "content": "What is the weather in Paris and Bogotá?"}
    ],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather for a location.",
        "parameters": {
          "type": "object",
          "properties": {"location": {"type": "string"}},
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }
    }],
    "parallel_tool_calls": true,
    "tool_choice": "auto"
  }'
```

#### 响应（并行调两个工具）

```json
{
  "id": "chatcmpl-parallel1",
  "object": "chat.completion",
  "created": 1718947300,
  "model": "gpt-4o-2024-08-06",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_paris",
            "type": "function",
            "function": {"name": "get_weather", "arguments": "{\"location\":\"Paris\"}"}
          },
          {
            "id": "call_bogota",
            "type": "function",
            "function": {"name": "get_weather", "arguments": "{\"location\":\"Bogotá\"}"}
          }
        ]
      },
      "finish_reason": "tool_calls",
      "logprobs": null
    }
  ],
  "usage": {"prompt_tokens": 58, "completion_tokens": 41, "total_tokens": 99}
}
```

### 9.3 流式请求（含 usage）

```bash
curl -N https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Count to 3."}],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

#### 输出

```
data: {"id":"c-1","object":"chat.completion.chunk","created":1718947400,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"c-1","object":"chat.completion.chunk","created":1718947400,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"content":"1"},"finish_reason":null}]}

data: {"id":"c-1","object":"chat.completion.chunk","created":1718947400,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"content":" 2 3"},"finish_reason":null}]}

data: {"id":"c-1","object":"chat.completion.chunk","created":1718947400,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: {"id":"c-1","object":"chat.completion.chunk","created":1718947400,"model":"gpt-4o-mini","choices":[],"usage":{"prompt_tokens":12,"completion_tokens":6,"total_tokens":18}}

data: [DONE]
```

---

## 10. 常见坑

### 10.1 `max_tokens` 在 o 系列 / reasoning 模型上已废弃

- `o1`、`o3`、`o4-mini`、`gpt-5.x` 等 reasoning 模型**不接受 `max_tokens`**，会报错或被忽略。
- 必须改用 **`max_completion_tokens`**，它涵盖 reasoning tokens + 可见输出 token。
- `gpt-4o` / `gpt-4o-mini` 等非 reasoning 模型两个参数都还能用，但新代码统一推荐 `max_completion_tokens`。

### 10.2 reasoning 模型的 temperature 限制

- **o1、o3、o4-mini**：`temperature` 只能取 `1`，设其他值会被强制改为 `1` 或报错。
- `top_p` 同样受限。
- `presence_penalty` / `frequency_penalty` 在 o1 上不支持（o3-mini 之后放宽，但仍建议默认值）。
- `logprobs` 在 o1 上不支持。

### 10.3 `assistant.content` 可为空

当 `finish_reason == "tool_calls"` 时，`message.content` 可能为 `null` 或空字符串——**这是合法行为**，不是错误。客户端必须检查 `tool_calls` 是否存在再决定走哪条分支。

### 10.4 `arguments` 是字符串而非对象

`tool_calls[].function.arguments` 始终是 **JSON 字符串**，不是对象。模型可能生成不合法 JSON（括号不闭合、多余字段、幻觉参数），**调用方必须 `json.loads` 后校验**，不能直接信任。

### 10.5 JSON Mode 必须显式提示 "JSON"

使用 `response_format: {"type":"json_object"}` 时，messages 里**必须出现字符串 "JSON"**（通常写在 system 消息），否则 API 直接报错；遗漏会导致模型无限输出空白直到 token 上限。

### 10.6 Structured Outputs 的 strict 约束

- 所有字段都要在 `required` 里；要表达"可选"用 `["string","null"]` 联合类型。
- 每个对象必须 `additionalProperties: false`。
- 根不能是 `anyOf`。
- 不支持 `minLength`/`maxLength`（仅 fine-tuned 模型限制）、`allOf`、`if/then/else` 等。
- schema 总属性 ≤5000、嵌套 ≤10 层、所有字符串长度 ≤120,000 字符。

### 10.7 流式 `usage` 不保证到达

`stream_options.include_usage=true` 时，最后会发一个含 `usage` 的 chunk。但若连接被中断/取消/超时，**可能收不到**该 chunk——调用方不能依赖它做计费对账，应优先用响应头 `x-...` 系列或事后查 Dashboard。

### 10.8 `system` vs `developer`

- `gpt-4o` 等旧模型仍认 `system`。
- **o1 及更新模型**应改用 `developer` role；`system` 在某些 reasoning 模型上会被忽略或降权。
- 向后兼容建议：先用 `developer`，旧模型回退 `system`。

### 10.9 `tool_call_id` 必须一一对应

回传 `role=tool` 消息时，`tool_call_id` 必须严格匹配上一条 assistant 的某个 `tool_calls[].id`。漏传/错传会导致 400 错误或模型混乱。多个并行调用时，每个都要单独回传一条 `tool` 消息。

### 10.10 reasoning tokens 计费但不返回

reasoning 模型消耗的 `reasoning_tokens` 占用上下文窗口、按输出 token 计费，但**通过 API 不可见**（仅在 `usage.completion_tokens_details.reasoning_tokens` 给出数量）。多轮对话中上轮 reasoning 不会自动续传，需用 Responses API 的 `previous_response_id` 或显式回传加密 reasoning items。

### 10.11 `parallel_tool_calls` 与内置工具互斥

OpenAI 内置工具（Web Search、File Search、Computer Use）启用时，`parallel_tool_calls` 不生效——这些工具一轮只能调一次。并行仅适用于自定义 function 工具。

### 10.12 `gpt-4o-mini-2024-07-18` 之前的快照不支持 Structured Outputs

`json_schema` strict 模式需要 `gpt-4o-mini-2024-07-18` / `gpt-4o-2024-08-06` 及之后快照。旧快照（如 `gpt-4o-2024-05-13`）只能用 JSON Mode。

---

## 参考 URL

- Chat Completions API Reference：https://platform.openai.com/docs/api-reference/chat/create
- Chat Streaming Reference：https://platform.openai.com/docs/api-reference/chat/streaming
- Structured Outputs Guide：https://platform.openai.com/docs/guides/structured-outputs
- Function Calling Guide：https://platform.openai.com/docs/guides/function-calling
- Reasoning Models Guide：https://platform.openai.com/docs/guides/reasoning
- Models 列表：https://platform.openai.com/docs/models
- GPT-4o 模型页：https://platform.openai.com/docs/models/gpt-4o
- Authentication 概述：https://platform.openai.com/docs/api-reference/authentication
- Quickstart：https://platform.openai.com/docs/quickstart
