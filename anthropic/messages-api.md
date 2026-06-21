# Anthropic Messages API 协议参考

> 本文档由浅入深梳理 Anthropic（Claude）Messages API 的请求 / 响应协议，所有字段与枚举值均取证自官方文档（截至 2026 年 6 月）。文档面向需要在应用层直接构造 HTTP 请求或封装 SDK 的开发者，不涉及官方 SDK 的具体用法。
>
> 官方文档主入口（已合并至新域名）：
> - <https://platform.claude.com/docs/en/api/messages>
> - 旧入口 `https://docs.anthropic.com/en/api/messages` 与 `https://docs.claude.com/en/api/messages` 均会 301 重定向到上述新地址。

---

## 1. 概述

### 1.1 Messages API 是什么

Messages API 是 Anthropic 提供的直接模型访问接口，用于与 Claude 模型进行对话式交互。其核心特点：

- **有状态的多轮对话**：通过 `messages` 数组传入完整的对话历史，模型一次性返回下一轮回复（请求本身无状态，状态由调用方维护）。
- **多模态输入**：支持文本、图像、PDF 文档、搜索结果等多种内容块（content block）。
- **工具调用（Tool Use）**：原生支持客户端工具与 Anthropic 服务端工具（web_search、code_execution 等）。
- **流式输出**：可选 SSE（Server-Sent Events）增量返回。
- **Prompt Caching**：通过 `cache_control` 标记缓存前缀，显著降低重复请求的成本与延迟。

### 1.2 端点 URL

Messages API 暴露两个端点：

| 方法 | 路径 | 完整 URL | 用途 |
|------|------|---------|------|
| `POST` | `/v1/messages` | `https://api.anthropic.com/v1/messages` | 创建一条 Message（主接口） |
| `POST` | `/v1/messages/count_tokens` | `https://api.anthropic.com/v1/messages/count_tokens` | 仅统计 token 数（不真正生成，不收费生成费用） |

两个端点共享相同的 `messages` / `system` / `tools` 等请求体结构；`count_tokens` 用于在真正发送前预估上下文占用与成本。

请求体最大尺寸限制：**Messages 与 Token Counting 端点均为 32 MB**，超出会返回 `413 request_too_large`。

### 1.3 认证方式

所有请求必须携带以下 HTTP 头：

| Header | 值 | 是否必填 | 说明 |
|--------|----|---------|------|
| `x-api-key` | 控制台生成的 API Key | 二选一 | 长期 API Key 认证（最常用） |
| `Authorization` | `Bearer <token>` | 二选一 | Workload Identity Federation 颁发的短期访问令牌 |
| `anthropic-version` | `2023-06-01` | 是 | API 版本日期 |
| `content-type` | `application/json` | 是 | 请求体类型 |

`x-api-key` 与 `Authorization: Bearer` 二选一即可，二者不可都不带。在使用官方 SDK 时，这些头会自动附加。

### 1.4 版本号机制

- **`anthropic-version`**：采用 **日期格式** 的 API 版本号，当前 GA 版本为 `2023-06-01`。每个请求必须显式声明；这个版本号决定请求 / 响应的字段语义与可用的功能集。
- **`anthropic-beta`**：访问 beta 功能时附加此头，多个 beta 用逗号分隔。例如扩展输出 beta：`anthropic-beta: output-300k-2026-03-24`。beta 功能随时可能调整，生产前需评估。
- **版本稳定性**：按官方版本策略，已发布字段可扩展但不会删除；`stop_reason`、`error.type` 等枚举值未来可能新增，调用方应做前向兼容（不要用穷举的 switch 假定集合闭合）。

### 1.5 响应头

每个响应都会带回：

- `request-id`：全局唯一请求 ID（形如 `req_018EeWyXxfu5pfWkrYcMdjWG`），排障时附上可加速定位。
- `anthropic-organization-id`：API Key 所属组织 ID。

---

## 2. 请求结构（Request Body）

向 `POST /v1/messages` 提交的 JSON 请求体字段如下。**必填字段仅有三个**：`model`、`messages`、`max_tokens`。

| 字段名 | 类型 | 必填 | 默认值 | 含义 |
|--------|------|------|--------|------|
| `model` | string (Model 枚举) | 是 | — | 要调用的模型 ID，如 `claude-opus-4-8` |
| `messages` | array of MessageParam | 是 | — | 对话历史，user/assistant 角色交替 |
| `max_tokens` | number | 是 | — | 单次生成的最大 token 数上限；设为 `0` 可仅预热 prompt 缓存不生成回复 |
| `system` | string 或 array of TextBlockParam | 否 | — | 系统提示词；为对话提供总体指令与上下文 |
| `temperature` | number | 否 | `1.0` | 采样随机度，范围 `0.0`–`1.0`；越接近 0 越分析型，越接近 1 越创造性。即便 `0.0` 也不完全确定 |
| `top_p` | number | 否 | （模型默认） | 核采样（nucleus sampling），按概率降序累计到 `top_p` 截断。高级参数，不建议与 `temperature` 同时改 |
| `top_k` | number | 否 | （模型默认） | 只从概率最高的前 K 个 token 中采样，砍掉长尾低概率项。高级参数 |
| `stop_sequences` | array of string | 否 | `[]` | 自定义停止序列；命中后 `stop_reason` 为 `stop_sequence`，`stop_sequence` 字段回填命中的字符串 |
| `stream` | boolean | 否 | `false` | 是否用 SSE 增量流式返回 |
| `metadata` | object | 否 | — | 元信息，目前仅含 `user_id`（外部用户标识，建议用 uuid/哈希，不含 PII） |
| `tools` | array of Tool | 否 | — | 可用工具定义（含客户端自定义工具与 Anthropic 服务端工具） |
| `tool_choice` | object | 否 | `{"type":"auto"}` | 模型如何使用工具：`auto` / `any` / `tool` / `none` |
| `thinking` | object | 否 | — | 扩展思考（Extended Thinking）配置：`enabled` / `disabled` / `adaptive` |
| `cache_control` | object | 否 | — | 顶层自动缓存标记，会自动在最后一个可缓存块上打 cache 断点 |
| `service_tier` | `"auto"` \| `"standard_only"` | 否 | — | 是否允许使用优先容量；`auto` 时若优先容量可用则用，否则走标准容量 |
| `output_config` | object | 否 | — | 输出控制：含 `effort`（`low`/`medium`/`high`/`xhigh`/`max`）与 `format`（JSON 结构化输出） |
| `container` | string | 否 | — | 复用 code execution 容器 ID |
| `inference_geo` | string | 否 | — | 推理地理区域，未指定时用 workspace 的 `default_inference_geo` |

> 说明：
> - `temperature`、`top_p`、`top_k` 都是采样参数。官方建议一般只调 `temperature`；改 `top_p`/`top_k` 属高级用法，且通常不要三者同时大改。
> - `max_tokens` 是**必填**字段，且不同模型有不同的上限（见第 8 节）。设 `0` 是特殊用法：只填充 prompt 缓存不生成回复。
> - `output_config.effort` 在 Claude Opus 4.8 上默认为 `high`，需显式设值才能用别的级别。

---

## 3. messages 数组内部结构

### 3.1 MessageParam 基本结构

`messages` 数组的每个元素是 `{ role, content }`：

| 字段 | 类型 | 说明 |
|------|------|------|
| `role` | `"user"` \| `"assistant"` | 该轮的角色。**输入消息中没有 `"system"` 角色**——系统提示统一走顶层 `system` 字段 |
| `content` | string **或** array of ContentBlockParam | 消息内容。纯字符串是 `[{"type":"text","text":"..."}]` 的简写 |

两种写法等价：

```json
{"role": "user", "content": "Hello, Claude"}
```
```json
{"role": "user", "content": [{"type": "text", "text": "Hello, Claude"}]}
```

### 3.2 顺序与轮次约束

- 模型按 **user / assistant 交替** 的轮次工作；连续相同角色的消息会被合并为同一轮。
- 第一个消息必须是 `user`（少数预填场景除外，详见下文坑点）。
- 单次请求最多 **100,000 条** messages。
- 若最后一条是 `assistant`，模型的回复会**接着这条内容继续生成**（prefill 预填）；但注意部分新模型（见第 9 节）已不支持 prefill。

多轮对话示例：

```json
[
  {"role": "user", "content": "Hello there."},
  {"role": "assistant", "content": "Hi, I'm Claude. How can I help you?"},
  {"role": "user", "content": "Can you explain LLMs in plain English?"}
]
```

### 3.3 content block 类型

当 `content` 为数组时，每个元素是一个 content block，其 `type` 决定结构。以下是**输入侧**最常用的 block 类型（请求体里发给模型的）。

#### 3.3.1 `text` — 文本块

```json
{
  "type": "text",
  "text": "今天天气真好",
  "cache_control": {"type": "ephemeral", "ttl": "5m"},
  "citations": []
}
```
- `text`（必填）：文本内容。
- `cache_control`（可选）：缓存断点。
- `citations`（可选）：引用配置（用于 RAG 场景的来源标注）。

#### 3.3.2 `image` — 图像块

```json
{
  "type": "image",
  "source": {
    "type": "base64",
    "media_type": "image/jpeg",
    "data": "<base64-encoded-bytes>"
  }
}
```
支持两种 source：
- **`base64`**：`{ "type": "base64", "media_type": "image/jpeg"|"image/png"|"image/gif"|"image/webp", "data": "<base64>" }`
- **`url`**：`{ "type": "url", "url": "https://..." }`

#### 3.3.3 `document` — 文档块（PDF/纯文本）

```json
{
  "type": "document",
  "source": {"type": "base64", "media_type": "application/pdf", "data": "<base64>"},
  "title": "可选标题",
  "context": "可选上下文说明",
  "citations": {"enabled": true}
}
```
source 支持四种：`base64`（PDF）、`text`（纯文本）、`content`（嵌套文本/图像块）、`url`（PDF URL）。

#### 3.3.4 `tool_use` — 工具调用块（assistant 侧产生，回传给模型）

```json
{
  "type": "tool_use",
  "id": "toolu_01A09q90qw90lq917835lq9",
  "name": "get_weather",
  "input": {"location": "New York, NY", "unit": "fahrenheit"}
}
```
- `id`：工具调用唯一 ID（模型生成，回传 `tool_result` 时用它配对）。
- `name`：工具名。
- `input`：工具入参对象（符合工具的 `input_schema`）。

#### 3.3.5 `tool_result` — 工具结果块（user 侧回传）

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
  "content": "259.75 USD",
  "is_error": false
}
```
- `tool_use_id`：必填，对应上面 `tool_use.id`。
- `content`：可以是字符串，也可以是 `TextBlockParam`/`ImageBlockParam`/`SearchResultBlockParam`/`DocumentBlockParam` 等数组。
- `is_error`（可选）：标记该结果是否为错误，便于模型据此调整。

#### 3.3.6 其他输入 block

为完整起见，列举其余输入 block 类型（多为进阶/服务端工具相关）：

| `type` | 用途 |
|--------|------|
| `search_result` | 外部检索结果块（RAG 上下文），含 `source`、`title`、`content` |
| `thinking` | 扩展思考块（带 `signature` 防篡改，多轮工具调用时需原样回传） |
| `redacted_thinking` | 被安全策略打码的思考块（带 `data`，原样回传，不可修改） |
| `server_tool_use` | 服务端工具调用块（web_search 等由 Anthropic 执行的工具） |
| `web_search_tool_result` | web_search 工具结果 |
| `web_fetch_tool_result` | web_fetch 工具结果 |
| `code_execution_tool_result` | code_execution 工具结果 |
| `bash_code_execution_tool_result` | bash 工具结果 |
| `text_editor_code_execution_tool_result` | 文本编辑器工具结果 |
| `tool_search_tool_result` | tool_search 工具结果 |
| `container_upload` | 上传到 code execution 容器的文件（含 `file_id`） |
| `mid_conv_system` | 对话中途插入的系统级指令（含 `content` 数组） |
| `tool_reference` | 工具引用（配合 defer_loading 用） |

> 通用可选字段：几乎所有 block 都可挂 `cache_control`。`tool_use` / `server_tool_use` 等还可挂 `caller`，标识该调用是直接来自模型（`{"type":"direct"}`）还是由服务端工具发起（如 `{"type":"code_execution_20250825","tool_id":"..."}`）。

---

## 4. 响应结构（Response Body）

返回的 JSON 是一个 `Message` 对象。顶层字段：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| `id` | string | 唯一对象 ID（格式与长度可能随版本变化） |
| `type` | `"message"` | 对象类型，Messages 永远是 `"message"` |
| `role` | `"assistant"` | 生成消息的角色，永远是 `"assistant"` |
| `model` | string | 实际处理请求的模型 ID（可能与请求的 alias 不同，会回解析后的快照 ID） |
| `content` | array of ContentBlock | 模型生成的内容块数组 |
| `stop_reason` | StopReason 枚举 | 停止原因（详见第 5 节） |
| `stop_sequence` | string \| null | 命中的自定义停止序列；未命中为 `null` |
| `stop_details` | RefusalStopDetails \| null | 拒绝的结构化信息（仅在 `stop_reason` 为 `refusal` 时有值） |
| `usage` | Usage | token 用量与计费信息（详见第 6 节） |
| `container` | Container | code execution 容器信息（含 `id`、`expires_at`），仅在使用 code execution 工具时出现 |

### 4.1 响应 content block 类型

`content` 数组里的每个块也是按 `type` 区分。响应侧常见类型：

| `type` | 字段 | 说明 |
|--------|------|------|
| `text` | `text`, `citations` | 文本回复块，`citations` 是引用列表 |
| `thinking` | `thinking`, `signature` | 扩展思考块内容（带签名防篡改） |
| `redacted_thinking` | `data` | 被打码的思考块 |
| `tool_use` | `id`, `name`, `input`, `caller` | 模型发起的客户端工具调用 |
| `server_tool_use` | `id`, `name`, `input`, `caller` | 模型发起的服务端工具调用 |
| `web_search_tool_result` | `tool_use_id`, `content`, `caller` | web_search 结果 |
| `web_fetch_tool_result` | `tool_use_id`, `content`, `caller` | web_fetch 结果 |
| `code_execution_tool_result` | `tool_use_id`, `content` | code_execution 结果 |
| `bash_code_execution_tool_result` | `tool_use_id`, `content` | bash 结果 |
| `text_editor_code_execution_tool_result` | `tool_use_id`, `content` | 文本编辑器结果 |
| `tool_search_tool_result` | `tool_use_id`, `content` | tool_search 结果 |
| `container_upload` | `file_id` | 容器上传块 |

> 关键点：当请求的 `messages` 最后一条是 `assistant` 时，响应 `content` 会**直接接在该轮内容后继续生成**（prefill 语义）。

### 4.2 响应示例骨架

```json
{
  "id": "msg_013Zva2CMHLNnXjNJJKqJ2EF",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-6",
  "content": [
    {"type": "text", "text": "Hi! My name is Claude.", "citations": []}
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 2095,
    "output_tokens": 503,
    "cache_creation_input_tokens": 2051,
    "cache_read_input_tokens": 2051
  }
}
```

---

## 5. stop_reason 枚举值全列

`stop_reason` 表示模型为何停止生成。**非流式模式下永远非 null**；流式模式下 `message_start` 事件里为 null，其余事件非 null。

| 值 | 含义 |
|----|------|
| `"end_turn"` | 模型自然结束这一轮（说完话了） |
| `"max_tokens"` | 达到请求的 `max_tokens` 上限或模型自身的最大输出上限，被强制截断 |
| `"stop_sequence"` | 命中请求中 `stop_sequences` 里的某个自定义停止序列；此时 `stop_sequence` 字段回填命中的字符串 |
| `"tool_use"` | 模型决定调用一个或多个工具；响应 `content` 里会包含 `tool_use` 块，调用方需执行工具并回传 `tool_result` |
| `"pause_turn"` | 长对话被暂停。可把当前响应原样作为下一轮请求的 `messages` 末尾，让模型继续 |
| `"refusal"` | 流式分类器介入处理潜在策略违规。此时 `stop_details` 会带 `RefusalStopDetails` |

### 5.1 RefusalStopDetails 结构

仅当 `stop_reason` 为 `"refusal"` 时，`stop_details` 有值：

```json
{
  "type": "refusal",
  "category": "cyber",      // "cyber" | "bio" | "reasoning_extraction" | null
  "explanation": "..."       // 人类可读解释，可能为 null；不保证稳定，勿依赖解析
}
```

- `category`：触发拒绝的策略类别，不映射到具名类别时为 `null`。
- `explanation`：人类可读解释，**不保证稳定**，不应作为程序逻辑依据。

---

## 6. usage 字段详解

`usage` 是计费与限流的核心。**总输入 token = `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens`**。

### 6.1 完整结构

```json
{
  "input_tokens": 2095,
  "output_tokens": 503,
  "cache_creation_input_tokens": 2051,
  "cache_read_input_tokens": 0,
  "cache_creation": {
    "ephemeral_5m_input_tokens": 148,
    "ephemeral_1h_input_tokens": 100
  },
  "output_tokens_details": {
    "thinking_tokens": 0
  },
  "server_tool_use": {
    "web_search_requests": 0,
    "web_fetch_requests": 2
  },
  "service_tier": "standard",
  "inference_geo": "us"
}
```

### 6.2 字段表

| 字段 | 类型 | 说明 |
|------|------|------|
| `input_tokens` | number | 未命中缓存、也未被写缓存的输入 token 数（即最后一个 cache 断点之后的输入） |
| `output_tokens` | number | 生成的输出 token 总数（含 thinking），**计费依据**；即使输出空字符串也非 0 |
| `cache_creation_input_tokens` | number | 写入 prompt 缓存的输入 token 数（按 5m 或 1h 单价计费） |
| `cache_read_input_tokens` | number | 从缓存读取（命中）的输入 token 数（按 cache hit 单价计费，远低于基础输入） |
| `cache_creation` | object | 缓存写入按 TTL 拆分 |
| `cache_creation.ephemeral_5m_input_tokens` | number | 写入 5 分钟缓存的 token 数 |
| `cache_creation.ephemeral_1h_input_tokens` | number | 写入 1 小时缓存的 token 数 |
| `output_tokens_details` | object | 输出 token 分类明细（只读观测） |
| `output_tokens_details.thinking_tokens` | number | 内部推理（含 thinking 块分隔符）占用的输出 token；恒 ≤ `output_tokens`。`output_tokens - thinking_tokens` ≈ 非推理输出 |
| `server_tool_use` | object | 服务端工具调用次数 |
| `server_tool_use.web_search_requests` | number | web_search 工具调用次数（按次另计费） |
| `server_tool_use.web_fetch_requests` | number | web_fetch 工具调用次数 |
| `service_tier` | `"standard"` \| `"priority"` \| `"batch"` | 实际使用的服务层级 |
| `inference_geo` | string | 实际执行推理的地理区域 |

### 6.3 cache 相关 token 计数（重点）

理解缓存计费的关键关系：

```
总输入 token = cache_read_input_tokens + cache_creation_input_tokens + input_tokens
```

- **`cache_read_input_tokens`**（命中读）：本次请求的前缀命中了之前请求写入的缓存条目，按 cache hit 价（约基础输入价的 0.1 倍）计费。
- **`cache_creation_input_tokens`**（首次写）：本次请求的前缀被写入缓存，供后续命中；按 cache write 价计费。5m 缓存价为基础输入的 1.25 倍，1h 缓存为基础输入的 2 倍。
- **`input_tokens`**（普通输入）：未被缓存覆盖的部分（通常是最后一条消息或断点之后的新内容），按基础输入价计费。

各模型 cache 写入的**最小可缓存 token 数**（短于此数即使打了 `cache_control` 也不缓存，且不报错）：

| 模型 | 最小可缓存 token |
|------|----------------|
| Claude Opus 4.6 / 4.5 | 4,096 |
| Claude Opus 4.8 | 1,024 |
| Claude Sonnet 4.6 / 4.5 | 1,024 |
| Claude Haiku 4.5 | 4,096 |

> Cache 断点上限：最多 4 个；lookback 窗口为 20 个 block（系统从前缀断点开始最多向前回看 20 个位置）。1h 缓存条目必须出现在 5m 缓存条目之前。

### 6.4 各模型定价（每百万 token，美元）

| 模型 | 基础输入 | 5m 缓存写 | 1h 缓存写 | 缓存读 | 输出 |
|------|---------|----------|----------|--------|------|
| Claude Opus 4.6 / 4.5 | $5 | $6.25 | $10 | $0.50 | $25 |
| Claude Sonnet 4.6 / 4.5 | $3 | $3.75 | $6 | $0.30 | $15 |
| Claude Haiku 4.5 | $1 | $1.25 | $2 | $0.10 | $5 |
| Claude Opus 4.8 | $5 | $6.25 | $10 | $0.50 | $25 |
| Claude Fable 5 / Mythos 5 | $10 | — | — | — | $50 |

> 服务端工具额外计费：例如 web_search 按每次搜索收费，code_execution 按使用计费，具体见各工具定价页。

---

## 7. 完整示例：请求 + 响应

### 7.1 基础对话 curl 请求

```bash
curl https://api.anthropic.com/v1/messages \
  -H 'Content-Type: application/json' \
  -H 'anthropic-version: 2023-06-01' \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  --max-time 600 \
  -d '{
    "model": "claude-opus-4-6",
    "max_tokens": 1024,
    "system": [
      {"type": "text", "text": "今天是 2026-06-21。你是一个简洁的助手。"}
    ],
    "messages": [
      {"role": "user", "content": "用一句话解释什么是 Transformer。"}
    ],
    "temperature": 1,
    "top_p": 0.7,
    "top_k": 5
  }'
```

### 7.2 完整响应示例

```json
{
  "id": "msg_013Zva2CMHLNnXjNJJKqJ2EF",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-6",
  "content": [
    {
      "type": "text",
      "text": "Transformer 是一种基于自注意力机制的神经网络架构，能并行处理序列中所有位置的关系，从而高效建模上下文依赖。",
      "citations": []
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 44,
    "output_tokens": 58,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0,
    "cache_creation": {
      "ephemeral_5m_input_tokens": 0,
      "ephemeral_1h_input_tokens": 0
    },
    "output_tokens_details": {
      "thinking_tokens": 0
    },
    "server_tool_use": {
      "web_search_requests": 0,
      "web_fetch_requests": 0
    },
    "service_tier": "standard",
    "inference_geo": "us"
  }
}
```

### 7.3 工具调用完整流程示例

**第 1 步：定义工具并发起请求**

```bash
curl https://api.anthropic.com/v1/messages \
  -H 'Content-Type: application/json' \
  -H 'anthropic-version: 2023-06-01' \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -d '{
    "model": "claude-opus-4-6",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_stock_price",
        "description": "获取给定股票代码的当前价格。",
        "input_schema": {
          "type": "object",
          "properties": {
            "ticker": {
              "type": "string",
              "description": "股票代码，如 AAPL 代表苹果公司"
            }
          },
          "required": ["ticker"]
        }
      }
    ],
    "tool_choice": {"type": "auto"},
    "messages": [
      {"role": "user", "content": "苹果公司现在股价多少？"}
    ]
  }'
```

**第 1 步响应（模型发起 tool_use）**

```json
{
  "id": "msg_01ABC...",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-6",
  "content": [
    {
      "type": "text",
      "text": "我来查一下苹果公司的当前股价。",
      "citations": []
    },
    {
      "type": "tool_use",
      "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
      "name": "get_stock_price",
      "input": {"ticker": "AAPL"}
    }
  ],
  "stop_reason": "tool_use",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 520,
    "output_tokens": 65,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```

**第 2 步：调用方执行工具，把 assistant 的 tool_use 与 user 的 tool_result 一起回传**

```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 1024,
  "tools": [ /* 同上 */ ],
  "messages": [
    {"role": "user", "content": "苹果公司现在股价多少？"},
    {"role": "assistant", "content": [
      {"type": "text", "text": "我来查一下苹果公司的当前股价。"},
      {"type": "tool_use", "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV", "name": "get_stock_price", "input": {"ticker": "AAPL"}}
    ]},
    {"role": "user", "content": [
      {"type": "tool_result", "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV", "content": "259.75 USD"}
    ]}
  ]
}
```

模型随后基于 `tool_result` 生成最终自然语言回复，`stop_reason` 通常为 `"end_turn"`。

---

## 8. 关键约束与边界

### 8.1 `max_tokens` 必填且受模型上限约束

- `max_tokens` 是**必填**字段，不传会直接 400。
- 各模型最大输出 token 上限（同步 Messages API）：

| 模型 | 最大输出 |
|------|---------|
| Claude Opus 4.8 / 4.7 / 4.6 | 128k |
| Claude Fable 5 / Mythos 5 | 128k |
| Claude Sonnet 4.6 / 4.5 | 64k |
| Claude Haiku 4.5 | 64k |
| Claude Opus 4.5 | 64k |
| Claude Opus 4.1 | 32k |

> 在 Message Batches API 上，Opus 4.8 / 4.7 / 4.6 与 Sonnet 4.6 配合 beta 头 `output-300k-2026-03-24` 可支持最高 **300k** 输出。
>
> `max_tokens: 0` 是特殊值——只填充 prompt 缓存不生成回复。

### 8.2 context window 与 token 计费关系

各模型上下文窗口：

| 模型 | 上下文窗口 |
|------|----------|
| Claude Opus 4.8 / 4.7 / 4.6 | 1M token |
| Claude Sonnet 4.6 | 1M token |
| Claude Fable 5 / Mythos 5 | 1M token |
| Claude Haiku 4.5 | 200k token |
| Claude Sonnet 4.5 / Opus 4.5 / Opus 4.1 | 200k token |

- 上下文窗口 = 输入 token + 输出 token 的总预算。请求的 `messages` + `system` + `tools` 占用的输入 token 加上 `max_tokens` 不能超过上下文窗口。
- 注意 Opus 4.7 起换了新 tokenizer，**相同文本产生的 token 数比旧模型多约 30%**——从老模型迁移时上下文预算会变小。
- 计费与限流都基于 `usage`：输入 token（含缓存读 / 缓存写）按输入价计，输出 token 按输出价计，服务端工具按次另计。

### 8.3 `system` 与 `messages` 的区别

- `system` 是**全局指令层**：为整个对话设定角色、规则、上下文（如「你是法律助手，只回答法律问题」）。不参与 user/assistant 轮次。
- `messages` 是**对话层**：必须是 user/assistant 交替。**没有 `"system"` 角色的输入消息**——想插入中途系统指令用 `mid_conv_system` block。
- 缓存前缀层级顺序：`tools` → `system` → `messages`。打缓存断点时按这个顺序。

### 8.4 message 顺序约束

- 第一个消息通常是 `user`。
- user 与 assistant 必须交替（连续相同角色会被合并为同一轮）。
- 工具调用闭环：模型返回 `tool_use`（`stop_reason: "tool_use"`）后，下一轮 `messages` 末尾必须是 `user` 角色且包含对应 `tool_result` 块，否则模型无法继续。
- 若启用 extended thinking，**最新 assistant 消息里的 `thinking` / `redacted_thinking` 块必须原样回传**，不能编辑、重排、过滤或重建，否则返回 400 `invalid_request_error`。即便 `thinking` 字段为空也要原样保留。

### 8.5 请求体大小限制

| 端点类型 | 最大请求体 |
|---------|----------|
| Messages API | 32 MB |
| Token Counting API | 32 MB |
| Message Batches API | 256 MB |
| Files API | 500 MB |

超出返回 413 `request_too_large`（直连 API 时由 Cloudflare 在到达后端前返回）。

---

## 9. 常见坑与最佳实践

### 9.1 Prefill（预填 assistant 消息）在新模型上已被禁用

在 `messages` 末尾放一条 `assistant` 消息让模型「接着写」是常见的输出约束手法，但**以下模型已不支持 prefill**，会返回 400 `invalid_request_error`：

- Claude Fable 5、Claude Mythos 5、Claude Mythos Preview
- Claude Opus 4.8、4.7、4.6
- Claude Sonnet 4.6

错误信息：`"Prefilling assistant messages is not supported for this model."`

**替代方案**：用结构化输出（`output_config.format` 的 `json_schema`）、系统提示约束、或选择仍支持 prefill 的模型。

### 9.2 thinking 块不可篡改

多轮工具调用 + 扩展思考时，必须把上一次 assistant 回复里的 `thinking` 和 `redacted_thinking` 块**原样**带回下一轮。常见的坑是按 `type` 过滤 content block 时把 thinking 块丢掉，导致 400。如果应用层有「按类型过滤」的逻辑，要显式把 `thinking` 和 `redacted_thinking` 加回白名单。

### 9.3 缓存命中的 20-block 回看窗口

打 `cache_control` 断点后，系统在断点处计算前缀哈希找缓存；找不到就**向前回看最多 20 个 block**。因此：

- 把易变内容（最新用户消息、动态参数）放在断点**之后**，稳定内容（系统提示、工具定义、长文档）放在断点**之前**。
- 1h 缓存条目必须在 5m 缓存条目之前，否则混 TTL 行为异常。
- 最多 4 个 cache 断点，超过会报错。

### 9.4 `max_tokens` 别盲目调大

非流式请求默认 10 分钟超时（SDK 会校验），网络中间设备可能在空闲后断连。**生成超 10 分钟的请求务必用流式或 Batch API**：

- 流式：`stream: true`，可配合 `stream.get_final_message()`（Python）/ `.finalMessage()`（TS）拿完整对象而不手写事件处理。
- Batch API：异步、50% 折扣、适合大批量。
- 也可设 TCP socket keep-alive 缓解空闲断连。

### 9.5 别 string-match 错误信息

错误是 JSON，顶层 `error` 对象含 `type` 与 `message`，外加 `request_id`：

```json
{
  "type": "error",
  "error": {"type": "not_found_error", "message": "The requested resource could not be found."},
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

HTTP 状态码与 `error.type` 映射：

| HTTP | `error.type` | 含义 |
|------|-------------|------|
| 400 | `invalid_request_error` | 请求格式或内容错误（也用于未列出的其他 4XX） |
| 401 | `authentication_error` | API Key / 凭证问题 |
| 402 | `billing_error` | 计费 / 支付信息问题 |
| 403 | `permission_error` | Key 无权访问该资源 |
| 404 | `not_found_error` | 资源不存在 |
| 413 | `request_too_large` | 请求体超限 |
| 429 | `rate_limit_error` | 触发限流（也可能是加速限流） |
| 500 | `api_error` | Anthropic 内部错误 |
| 504 | `timeout_error` | 处理超时（建议改用流式） |
| 529 | `overloaded_error` | API 临时过载 |

**最佳实践**：用 SDK 的类型化异常（Python `anthropic.NotFoundError`、Ruby `Anthropic::Errors::NotFoundError`、Java `NotFoundException` 等），先 catch 最具体的类。`error.type` 枚举会随版本扩张，不要假定集合闭合。重试时建议对 429 / 500 / 529 用指数退避，并配合 `request_id` 排障。

### 9.6 流式响应的错误处理

流式开启后，HTTP 状态码可能是 200，但 SSE 流中途仍可能出错——此时不走标准 HTTP 错误机制，需要监听 SSE 的 `error` 事件。流式事件类型包括：`message_start`、`content_block_start`、`content_block_delta`（含 `text_delta`、`input_json_delta`）、`content_block_stop`、`message_delta`、`message_stop`、`ping`、`error`。

### 9.7 `count_tokens` 预估成本

发起真实请求前用 `POST /v1/messages/count_tokens` 预估 token 数（含 tools / 图像 / 文档），避免超 context window 或超预算。它共享与 `/v1/messages` 相同的 `messages`/`system`/`tools` 结构，但只返回 token 数不真正生成。

### 9.8 模型 ID 用快照而非 alias

从 Claude 4.6 代起，模型 ID 是**固定快照**而非 evergreen 指针。`claude-opus-4-6` 这种 dateless ID 也是快照。alias（如 `claude-sonnet-4-5`）是旧代模型指向具体 dated ID 的便捷指针。**生产环境建议显式锁定快照 ID**（如 `claude-haiku-4-5-20251001`），避免 alias 指向变化导致行为漂移。可用 `GET /v1/models` 查询各模型的 `max_input_tokens`、`max_tokens` 与 `capabilities`。

### 9.9 服务端工具与客户端工具的执行边界

- **客户端工具**（含自定义工具与 bash / text_editor 这类 Anthropic-schema 工具）：模型返回 `stop_reason: "tool_use"` 与 `tool_use` 块，**你的代码执行**，再回传 `tool_result`。
- **服务端工具**（web_search、web_fetch、code_execution、tool_search）：在 Anthropic 基础设施上执行，你直接看到结果，**无需自己执行**。但其结果会在 `usage.server_tool_use` 里计次另收费。

混用时注意：服务端工具的 `tool_use_id` 与客户端工具的配对方式一致，但结果块类型不同（`web_search_tool_result` vs `tool_result`）。

---

## 参考文档

- Messages API 主参考：<https://platform.claude.com/docs/en/api/messages>
- Streaming Messages（SSE）：<https://platform.claude.com/docs/en/api/messages-streaming>
- Tool Use：<https://platform.claude.com/docs/en/docs/build-with-claude/tool-use>
- Prompt Caching：<https://platform.claude.com/docs/en/build-with-claude/prompt-caching>
- API Overview / 认证 / 请求体大小：<https://platform.claude.com/docs/en/api/getting-started>
- Errors（错误码与结构）：<https://platform.claude.com/docs/en/api/errors>
- Models Overview（上下文窗口 / 最大输出 / 定价）：<https://platform.claude.com/docs/en/about-claude/models/overview>
- 旧入口（均已 301 重定向到 platform.claude.com）：
  - <https://docs.anthropic.com/en/api/messages>
  - <https://docs.claude.com/en/api/messages>
