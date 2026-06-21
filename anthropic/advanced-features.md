# Anthropic（Claude）高级子协议调研

本文档整理 Anthropic Claude 平台在基础 Messages API 之上提供的四类高级子协议：Prompt Caching（提示缓存）、Message Batches（批量处理）、多模态（Vision / PDF / Document）、Extended Thinking（扩展思考）。所有内容均来自官方文档取证，并尽量保留原始 JSON 结构与计费口径。

> 官方源在 2024 年下半年由 `docs.claude.com` 重定向至 `platform.claude.com/docs`，下文 URL 以最终落地地址为准。

---

## 1. Prompt Caching（提示缓存）

### 1.1 为什么需要、底层逻辑

每一次 Messages API 调用，模型都要重新计算 prompt 前缀的注意力表示（KV cache）。对于重复使用同一份 system prompt、长工具定义、长文档或长会话历史的场景，这部分计算成本是浪费的。Prompt Caching 让 Anthropic 在服务端把前缀的中间表示缓存下来，后续请求只要前缀逐字节匹配，就直接复用已缓存的 KV，从而：

- 降低首 token 延迟（跳过前缀的 prefill 阶段）；
- 降低成本（读取缓存比正常输入便宜约 10 倍）；
- 在缓存写入与读取之间，保留 5 分钟或 1 小时的有效期。

### 1.2 cache_control 参数结构

`cache_control` 是一个加在 content block（或顶层 system/tools）上的标记字段，告诉服务端“到此位置为止，写成一个缓存前缀”。

| 字段 | 取值 | 说明 |
|------|------|------|
| `cache_control.type` | `"ephemeral"` | 目前唯一支持的类型，表示“短暂缓存” |
| `cache_control.ttl` | `"5m"`（默认）/ `"1h"` | 显式指定存活时间。不写则默认 5 分钟 |

可加 `cache_control` 的位置：

- 顶层 `cache_control`（自动缓存整个 system + tools + messages）
- `system` 数组中的某个 text block
- `tools` 数组中的某个 tool 定义
- `messages` 中某条消息的某个 content block

```json
{
  "type": "text",
  "text": "You are an expert software engineer ...",
  "cache_control": {"type": "ephemeral"}
}
```

### 1.3 4 个缓存断点（breakpoint）机制

每个请求最多只能有 **4 个缓存断点**（cache breakpoints）。

- 缓存前缀按层级顺序建立：`tools` → `system` → `messages`。
- 任意一层发生变化，该层及其后所有层的缓存全部失效。
- 写入只发生在断点处；读取会向前回溯寻找之前写入过的前缀。
- 每个断点的回溯窗口为 **20 个 block**（含断点本身）。
- 使用顶层 `cache_control`（自动缓存）会占用 4 个断点中的 1 个。

混合使用“顶层自动缓存 + 显式 block 断点”时：

```json
{
  "model": "claude-opus-4-8",
  "max_tokens": 1024,
  "cache_control": {"type": "ephemeral"},
  "system": [
    {
      "type": "text",
      "text": "You are a helpful assistant.",
      "cache_control": {"type": "ephemeral"}
    }
  ],
  "messages": [{"role": "user", "content": "What are the key terms?"}]
}
```

### 1.4 TTL 选项

| TTL | 写入计费倍率 | 适用场景 |
|-----|------------|--------|
| 5 分钟（默认） | 1.25× 基础输入价 | 高频复用，命中时刷新不另收费 |
| 1 小时 | 2× 基础输入价 | 请求间隔大于 5 分钟的低频场景 |

混用 TTL 的约束：

- 1 小时缓存条目必须出现在所有 5 分钟条目之前；
- 计费位置划分为 A（最高命中点）、B（A 之后最高的 1h 断点）、C（最后一个断点）；
- 计费：A 部分按读取计费，B−A 部分按 1h 写入计费，C−B 部分按 5m 写入计费。

### 1.5 计费：写入 vs 读取

| 用量字段 | 含义 | 倍率（相对基础输入价） |
|---------|------|--------------------|
| `input_tokens` | 最后一个断点之后、不可缓存的输入 token | 1× |
| `cache_creation_input_tokens` | 写入缓存的 token | 5m: 1.25×；1h: 2× |
| `cache_read_input_tokens` | 命中缓存读取的 token | 0.1× |
| `output_tokens` | 输出 token | 标准输出价 |

> 价格倍率可与 Batch API 50% 折扣、数据驻留附加费叠加。

部分模型单价（每百万 token，USD）：

| 模型 | 基础输入 | 5m 写入 | 1h 写入 | 缓存命中 |
|------|---------|--------|--------|---------|
| Claude Opus 4.8 | $5 | $6.25 | $10 | $0.50 |
| Claude Opus 4.5 | $5 | $6.25 | $10 | $0.50 |
| Claude Sonnet 4.6 / 4.5 | $3 | $3.75 | $6 | $0.30 |
| Claude Haiku 4.5 | $1 | $1.25 | $2 | $0.10 |
| Claude Opus 4.1（已弃用） | $15 | $18.75 | $30 | $1.50 |

可缓存 token 的下限（低于下限不报错，按普通方式处理）：

| 模型 | 最小可缓存 token |
|------|----------------|
| Claude Opus 4.8 | 1,024 |
| Claude Sonnet 4.6 / 4.5 | 1,024 |
| Claude Opus 4.6 / 4.5 | 4,096 |
| Claude Haiku 4.5 | 4,096 |

### 1.6 请求 / 响应示例

请求（顶层自动缓存 + 1 小时 TTL）：

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-8",
    "max_tokens": 1024,
    "cache_control": {"type": "ephemeral", "ttl": "1h"},
    "system": "You are an AI assistant analyzing long documents ...",
    "messages": [
      {"role": "user", "content": "Analyze the major themes in Pride and Prejudice."}
    ]
  }'
```

响应（混合 5m / 1h 写入）：

```json
{
  "usage": {
    "input_tokens": 2048,
    "cache_read_input_tokens": 1800,
    "cache_creation_input_tokens": 248,
    "output_tokens": 503,
    "cache_creation": {
      "ephemeral_5m_input_tokens": 148,
      "ephemeral_1h_input_tokens": 100
    }
  }
}
```

> `cache_creation_input_tokens` = `cache_creation` 对象内两个字段之和。

总输入 token 的关系：

```
total_input_tokens = cache_read_input_tokens
                   + cache_creation_input_tokens
                   + input_tokens
```

### 1.7 预热缓存（pre-warming）

把 `max_tokens` 设为 `0` 可以仅把 prompt 写入缓存、不生成输出，避免被计费输出 token：

```python
prewarm = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=0,
    system=[
        {
            "type": "text",
            "text": "You are an expert software engineer ...",
            "cache_control": {"type": "ephemeral"},
        }
    ],
    messages=[{"role": "user", "content": "warmup"}],
)
# stop_reason: "max_tokens", content: []
```

`max_tokens: 0` 在以下场景会被拒绝：开启 `stream: true`、开启 Extended Thinking、结构化输出、`tool_choice` 为 `{"type": "tool"}` 或 `{"type": "any"}`、以及 Message Batches 请求内部。

### 1.8 什么能 / 不能缓存

| 类型 | 是否可缓存 |
|------|----------|
| `tools` 数组中的工具定义 | 可 |
| `system` 内容块 | 可 |
| user / assistant 的文本消息 | 可 |
| 图片与文档（user 轮） | 可 |
| 工具调用与工具结果 | 可 |
| `thinking` 块直接挂 `cache_control` | 不可（但作为前一轮 assistant 内容一起缓存是允许的） |
| citation 子内容块 | 不可（应缓存顶层 document 块） |
| 空 text 块 | 不可 |

### 1.9 缓存失效触发

| 变更项 | tools 层失效 | system 层失效 | messages 层失效 |
|-------|-----------|-------------|---------------|
| 工具定义修改 | 是 | 是 | 是 |
| Web search 开关 | 是 | 否 | 否 |
| Citations 开关 | 是 | 否 | 否 |
| Speed（Fast mode）开关 | 是 | 否 | 否 |
| tool_choice | 是 | 是 | 否 |
| 增删图片 | 是 | 是 | 否 |
| thinking 参数 | 是 | 是 | 否 |

### 1.10 缓存隔离

- 组织级隔离（始终生效）；
- Workspace 级隔离：自 2026 年 2 月 5 日起在 Claude API、Claude Platform on AWS、Microsoft Foundry（beta）生效；
- Bedrock 与 Vertex AI 仅组织级隔离；
- 命中缓存需要前缀 **100% 精确匹配**。

---

## 2. Message Batches（批量处理）

### 2.1 场景与定位

Message Batches API 用于异步、非实时、批量处理大量 Messages 请求。典型场景：

- 大规模评测（成千上万测试用例）；
- 内容审核（批量分析用户生成内容）；
- 数据分析、摘要、抽取；
- 任何“不需要立刻拿到结果”的离线任务。

收益：

- **成本降低 50%**（所有用量按标准 API 价格的 50% 计费）；
- 提高吞吐；
- 大多数 batch 在 1 小时内完成。

> 不支持 Zero Data Retention（ZDR）；batch 内数据按特性默认保留策略留存。

### 2.2 端点

| 操作 | 方法 + 路径 |
|------|----------|
| 创建 batch | `POST /v1/messages/batches` |
| 查询单个 batch | `GET /v1/messages/batches/{id}` |
| 列出所有 batch | `GET /v1/messages/batches` |
| 取消 batch | `POST /v1/messages/batches/{id}/cancel` |
| 获取结果 | `GET /v1/messages/batches/{id}/results`（即响应中的 `results_url`） |

### 2.3 请求结构

`requests` 数组中每一项由两部分组成：

| 字段 | 说明 |
|------|------|
| `custom_id` | 1–64 字符，仅允许 `[a-zA-Z0-9_-]`（正则 `^[a-zA-Z0-9_-]{1,64}$`），用于在本条结果里识别该请求 |
| `params` | 一个标准 Messages API 请求体（`model`、`max_tokens`、`messages` 等） |

约束：

- 单个 batch 最多 **100,000 条请求** 或 **256 MB**（先到者为准）；
- 每条请求 `max_tokens` 至少为 `1`；
- `max_tokens: 0`（缓存预热）在 batch 内不支持——因为缓存写入后到后续请求执行前，5 分钟缓存很可能已过期，建议改用 1 小时 TTL；
- batch 内不同请求可混合不同 model / 不同参数类型。

**不支持**的参数（包含会返回校验错误）：

| 不支持参数 | 原因 |
|----------|------|
| `stream: true` | batch 结果以单个文件返回，非流式 |
| `speed`（Fast mode） | Fast mode 调优的是同步延迟，与异步 batch 无关 |
| `store` / `previous_thread_event_id`（Threads） | Threads 有状态，batch 无状态 |

### 2.4 生命周期状态

`processing_status` 字段表示 batch 处理阶段：

| 状态 | 含义 |
|------|------|
| `in_progress` | 创建后初始状态，正在处理 |
| `canceling` | 用户已发起取消，正在停止 |
| `ended` | 所有请求处理完毕，结果已就绪 |

> 官方在 `processing_status` 层面使用 `in_progress` / `canceling` / `ended`；用户指南中提及的单条请求结果状态用 `canceled`（美式拼写，等同 cancelled）。

时间约束：

- batch 创建后 24 小时内必须处理完成；超过 24 小时未处理的请求标记为 `expired`；
- 结果在 batch 创建后 **29 天**内可下载；29 天后仍可查看 batch 元数据，但结果不可再下载；
- batch 作用域绑定到 API key 所属的 Workspace。

### 2.5 创建 batch 示例

```bash
curl https://api.anthropic.com/v1/messages/batches \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "requests": [
      {
        "custom_id": "my-first-request",
        "params": {
          "model": "claude-opus-4-8",
          "max_tokens": 1024,
          "messages": [
            {"role": "user", "content": "Hello, world"}
          ]
        }
      },
      {
        "custom_id": "my-second-request",
        "params": {
          "model": "claude-opus-4-8",
          "max_tokens": 1024,
          "messages": [
            {"role": "user", "content": "Hello again"}
          ]
        }
      }
    ]
  }'
```

创建响应：

```json
{
  "id": "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d",
  "type": "message_batch",
  "processing_status": "in_progress",
  "request_counts": {
    "processing": 2,
    "succeeded": 0,
    "errored": 0,
    "canceled": 0,
    "expired": 0
  },
  "ended_at": null,
  "created_at": "2024-09-24T18:37:24.100435Z",
  "expires_at": "2024-09-25T18:37:24.100435Z",
  "cancel_initiated_at": null,
  "results_url": null
}
```

### 2.6 轮询状态

```bash
until [[ $(curl -s "https://api.anthropic.com/v1/messages/batches/$MESSAGE_BATCH_ID" \
          -H "x-api-key: $ANTHROPIC_API_KEY" \
          -H "anthropic-version: 2023-06-01" \
          | grep -o '"processing_status":[[:space:]]*"[^"]*"' \
          | cut -d'"' -f4) == "ended" ]]; do
  echo "Batch $MESSAGE_BATCH_ID is still processing..."
  sleep 60
done
```

### 2.7 获取结果

batch 结束后，每条请求的结果类型有 4 种：

| 结果类型 | 说明 | 是否计费 |
|---------|------|---------|
| `succeeded` | 成功，包含 message 结果 | 是 |
| `errored` | 失败（无效请求或服务端错误），未生成 message | 否 |
| `canceled` | 用户在请求发往模型前取消了 batch | 否 |
| `expired` | batch 达到 24 小时上限时仍未发送的请求 | 否 |

`request_counts` 字段汇总这 4 类计数。结果通过 batch 对象上的 `results_url` 字段下载；官方建议以流式（JSONL）方式逐条读取，避免一次性载入大文件。

每行结果示例：

```json
{"custom_id":"my-first-request","result":{"type":"succeeded","message":{"id":"msg_...","type":"message","role":"assistant","content":[{"type":"text","text":"Hi there!"}],"model":"claude-opus-4-8","stop_reason":"end_turn","usage":{"input_tokens":10,"output_tokens":7}}}}
{"custom_id":"my-second-request","result":{"type":"errored","result":{"error":{"type":"invalid_request_error","message":"..."}}}}
```

解析示例（Python）：

```python
for result in client.messages.batches.results("msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"):
    match result.result.type:
        case "succeeded":
            print(f"Success! {result.custom_id}")
        case "errored":
            if result.result.error.error.type == "invalid_request_error":
                print(f"Validation error {result.custom_id}")  # 需修复请求体后重发
            else:
                print(f"Server error {result.custom_id}")    # 可直接重试
        case "expired":
            print(f"Request expired {result.custom_id}")
```

---

## 3. 多模态（Vision + PDF + Document）

Claude 支持在 `messages` 的 `content` 数组里混排 `text` / `image` / `document` 等不同类型 content block。多图、图文、图 + PDF 混排都允许。

### 3.1 image content block

| 字段 | 取值 | 说明 |
|------|------|------|
| `type` | `"image"` | 内容块类型 |
| `source.type` | `"base64"` / `"url"` | 来源方式（Bedrock / Vertex AI 仅支持 base64） |
| `source.media_type` | `image/jpeg` / `image/png` / `image/gif` / `image/webp` | 仅 base64 来源需要 |
| `source.data` | base64 字符串 | 仅 base64 来源需要 |
| `source.url` | 公网可访问 URL | 仅 url 来源需要 |

支持的格式与大小限制：

| 维度 | 限制 |
|------|------|
| 支持格式 | JPEG、PNG、GIF、WebP |
| 单张最大尺寸（base64） | 10 MB（Claude API 直接）；5 MB（Bedrock / Vertex AI） |
| 单张最大分辨率 | 8000×8000 px |
| 多图严格限制（>20 张） | 每张任一边 ≤ 2000 px，否则被拒 |
| 单消息图片数 | claude.ai：20；API（200k 上下文模型）：100；其它模型：600 |

视觉 token 计算：Claude 按 28×28 px 的 patch 看图，每张图消耗 `⌈width / 28⌉ × ⌈height / 28⌉` 个 visual token。

- 多数模型：上限 1568 token、长边 ≤ 1568 px；
- Claude Opus 4.7 / 4.8、Fable 5、Mythos 5（高分辨率）：上限 4784 token、长边 ≤ 2576 px。

base64 示例：

```json
{
  "model": "claude-opus-4-8",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "image",
          "source": {
            "type": "base64",
            "media_type": "image/jpeg",
            "data": "<BASE64_DATA>"
          }
        },
        {"type": "text", "text": "Describe this image."}
      ]
    }
  ]
}
```

URL 示例：

```json
{
  "type": "image",
  "source": {
    "type": "url",
    "url": "https://upload.wikimedia.org/wikipedia/commons/a/a7/Camponotus_flavomarginatus_ant.jpg"
  }
}
```

多图（直接在 `content` 数组里放多个 image block）：

```json
{
  "role": "user",
  "content": [
    {"type": "image", "source": {"type": "url", "url": "https://.../ant.jpg"}},
    {"type": "image", "source": {"type": "url", "url": "https://.../bee.jpg"}},
    {"type": "text", "text": "Compare these two insects."}
  ]
}
```

> 建议把图片放在文本之前，效果更稳定。

### 3.2 document content block（PDF）

| 字段 | 取值 | 说明 |
|------|------|------|
| `type` | `"document"` | 内容块类型 |
| `source.type` | `"base64"` / `"url"` / `"file"` | 来源方式 |
| `source.media_type` | `application/pdf` | 仅 base64 需要 |
| `source.data` | base64 字符串 | 仅 base64 需要 |
| `source.url` | 公网可访问 PDF URL | 仅 url 需要 |
| `source.file_id` | Files API 返回的 id | 仅 file 来源需要 |
| `cache_control` | `{"type":"ephemeral"}` | 可选，配合 Prompt Caching |

PDF 限制：

| 维度 | 限制 |
|------|------|
| 单请求最大 | 32 MB（随平台略有差异） |
| 最大页数 | 600 页（200k 上下文模型为 100 页） |
| 格式 | 标准 PDF（不可加密 / 不可有密码） |

PDF 处理流程：每页被转成一张图片 + 抽取的文本，Claude 同时分析两者。token 消耗：

- 文本：约 1,500–3,000 token / 页（视内容密度）；
- 图片：按上述视觉 token 规则计费。

URL 方式示例：

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-8",
    "max_tokens": 1024,
    "messages": [{
      "role": "user",
      "content": [
        {
          "type": "document",
          "source": {
            "type": "url",
            "url": "https://assets.anthropic.com/m/1cd9d098ac3e6467/original/Claude-3-Model-Card-October-Addendum.pdf"
          }
        },
        {"type": "text", "text": "What are the key findings in this document?"}
      ]
    }]
  }'
```

base64 + 缓存示例（同一 PDF 被反复分析时）：

```json
{
  "type": "document",
  "source": {
    "type": "base64",
    "media_type": "application/pdf",
    "data": "<BASE64_PDF>"
  },
  "cache_control": {"type": "ephemeral"}
}
```

Files API 方式（适合反复使用大 PDF）：

```bash
# 1. 上传
curl -X POST https://api.anthropic.com/v1/files \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: files-api-2025-04-14" \
  -F "file=@document.pdf"

# 2. 用 file_id 引用
{
  "type": "document",
  "source": {"type": "file", "file_id": "file_abc123"}
}
```

### 3.3 图文 + PDF 混排

`content` 数组内可任意混排 image / document / text：

```json
{
  "role": "user",
  "content": [
    {"type": "document", "source": {"type": "url", "url": "https://.../report.pdf"}},
    {"type": "image", "source": {"type": "url", "url": "https://.../chart.png"}},
    {"type": "text", "text": "Summarize the PDF and explain the chart."}
  ]
}
```

### 3.4 Amazon Bedrock 上的 PDF

Converse API 提供两种模式：

| 模式 | 能力 | token / 3 页 | 条件 |
|------|------|-------------|------|
| Converse Document Chat（默认） | 仅文本抽取，不分析图 / 表 | ~1,000 | citations 未开启时自动使用 |
| Claude PDF Chat（新模式） | 完整视觉分析（图、表、版式） | ~7,000 | **必须开启 citations** |

> InvokeModel API 可在不强制 citations 的情况下使用完整视觉分析。

---

## 4. Extended Thinking（扩展思考）

### 4.1 thinking 参数结构

| 字段 | 取值 | 说明 |
|------|------|------|
| `thinking.type` | `"enabled"` | 手动开启，固定 token 预算 |
| `thinking.type` | `"adaptive"` | 自适应思考（模型自行决定是否思考、思考多少） |
| `thinking.budget_tokens` | 整数 | 手动模式的最大思考 token 上限，**必须 < `max_tokens`** |
| `thinking.display` | `"summarized"` / `"omitted"` | 控制返回的 thinking 文本（可选） |
| `thinking.effort` | 级别 | 自适应模式下控制思考深度 |

手动模式示例：

```json
{
  "thinking": {
    "type": "enabled",
    "budget_tokens": 10000,
    "display": "summarized"
  }
}
```

`display` 行为：

| 取值 | 行为 |
|------|------|
| `"summarized"` | 返回摘要后的 thinking 文本（Claude Opus 4.6 / Sonnet 4.6 及更早 Claude 4 的默认值） |
| `"omitted"` | `thinking` 字段为空字符串，仅返回 `signature`（Fable 5、Mythos 5、Opus 4.8 / 4.7、Mythos Preview 的默认值）；首 token 延迟更低 |

`budget_tokens` 弃用说明：

- 在 Claude Opus 4.6、Sonnet 4.6 上已弃用，未来版本将移除，改用 adaptive + `effort`；
- 在 Opus 4.7 / 4.8 上完全不支持（传入 `{"type":"enabled","budget_tokens":N}` 会返回 400 错误）；
- Opus 4.8 / 4.7 / Fable 5 / Mythos 5 **必须**使用 `{"type":"adaptive"}`；传入 `{"type":"disabled"}` 在 Fable 5 / Mythos 5 上会报错。

例外：在 **interleaved thinking + tools** 场景下，`budget_tokens` 允许超过 `max_tokens`，此时 token 上限变为整个上下文窗口。

### 4.2 响应中的 thinking content block

```json
{
  "content": [
    {
      "type": "thinking",
      "thinking": "Let me analyze this step by step ...",
      "signature": "WaUjzkypQ2mUEVM36O2TxuC06KN8xyfbJwyem2dw3URve/op91XWHOEBLLqIOMfFG/UvLEczmEsUjavL...."
    },
    {
      "type": "text",
      "text": "Based on my analysis ..."
    }
  ]
}
```

| 字段 | 说明 |
|------|------|
| `type` | `"thinking"` |
| `thinking` | 摘要或省略后的思考文本；`display: "omitted"` 时为 `""` |
| `signature` | 加密的完整思考内容。无论 summarized 还是 omitted 都**相同**；多轮对话与工具调用时必须**原样**回传，不可修改 |

关于 summarized thinking 的关键点：

- 仍按**完整 thinking token** 计费，而不是按摘要 token；
- 计费 output token 数 ≠ 响应中可见 token 数；
- 摘要由**另一个模型**生成，目标模型看不到摘要内容；
- Claude 4 系列前几行会更详细，便于 prompt engineering 调试。

omitted thinking：仍按完整 thinking token 计费（降低延迟但不降成本）；流式时不会发 `thinking_delta`，只发 `signature_delta` 后直接出文本。

### 4.3 max_tokens 约束

- `budget_tokens` 必须 < `max_tokens`（interleaved thinking + tools 例外）；
- Extended Thinking 不能与 `max_tokens: 0`（缓存预热）同用；
- 各模型 output token 上限：

| 模型 | 最大 output token |
|------|----------------|
| Claude Opus 4.8 / 4.7 / 4.6、Mythos Preview | 128k |
| Claude Sonnet 4.6、Haiku 4.5 | 64k |
| Message Batches（`output-300k-2026-03-24` beta） | Opus 4.8 / 4.7 / 4.6、Sonnet 4.6 可达 300k |

### 4.4 计费

| 项 | 计费 |
|----|------|
| thinking token | 按 **output token** 计费（按实际生成的完整 token，不是摘要） |
| 命中缓存的 thinking 块 | 作为 **input token** 计费（按缓存读取价 0.1×） |
| API 只对实际展示给模型的 thinking 块计费（自动过滤） | — |

> omitted thinking 降低延迟但**不降低成本**。

### 4.5 与 tool use 的配合

约束：

1. `tool_choice` 只能是 `{"type":"auto"}` 或 `{"type":"none"}`；使用 `{"type":"any"}` 或 `{"type":"tool","name":"..."}`（强制工具调用）会报错。
2. **必须**把上一条 assistant 消息里的 `thinking` 块连同 `tool_use` 块**原样、完整**回传；修改或丢失会返回 400 `invalid_request_error`。

工具调用多轮示例：

```python
messages = [
    {"role": "user", "content": "What's the weather in Paris?"},
    # 把 thinking 块与 tool_use 块一起回传
    {"role": "assistant", "content": [thinking_block, tool_use_block]},
    {
        "role": "user",
        "content": [
            {
                "type": "tool_result",
                "tool_use_id": tool_use_block.id,
                "content": "Current temperature: 88°F"
            }
        ]
    },
]
```

关键规则：

- 一段 assistant 回合内所有连续的 `thinking` 块必须与模型原始输出完全一致，不能重排或修改；
- 早期 assistant 回合的 thinking 块可以省略，但**最后一条** assistant 消息的所有 thinking 块必须回传；
- 修改 thinking 块最常见的原因是应用代码按类型过滤 content block 时丢掉了 `redacted_thinking` 块。

### 4.6 Interleaved Thinking（工具调用间穿插思考）

默认情况下模型只在回合开始思考一次；开启 interleaved thinking 后，模型可在每次工具结果返回后再次思考。

| 模型 | interleaved thinking 状态 |
|------|------------------------|
| Opus 4.8 / 4.7 | 自适应模式下自动启用，无需 beta header |
| Opus 4.6 | 自适应模式下自动启用；`interleaved-thinking-2025-05-14` header 已弃用且被忽略 |
| Sonnet 4.6 | 自适应模式下自动启用（推荐）；header + 手动 thinking 仍可用但已弃用 |
| Opus 4.5、Sonnet 4.5 等 | 需 `interleaved-thinking-2025-05-14` beta header |
| Mythos Preview | 自动启用，不支持也无需 header |

### 4.7 中途切换 thinking 模式

- 一个 assistant 回合（从 user 消息到模型最终回复，含多次工具调用 / 结果）内**不能**切换 thinking 开关；
- 开启 thinking → 该回合以 thinking 块开头；关闭 → 全程无 thinking 块；
- 中途冲突会**静默关闭** thinking（不报错），同时使该消息历史的 prompt cache 失效；
- Opus 4.5+ / Sonnet 4.6+ 默认保留历史 thinking 块；更早 Opus / Sonnet 与所有 Haiku 会从上下文中剥离 thinking 块。

### 4.8 流式事件

`display: "summarized"` 事件序列：

```
event: message_start
event: content_block_start  (type: thinking, thinking: "", signature: "")
event: content_block_delta (type: thinking_delta, thinking: "I need to find ...")
event: content_block_delta (type: thinking_delta, thinking: "...GCD = 21")
event: content_block_delta (type: signature_delta, signature: "EqQBCgIYAhIM ...")
event: content_block_stop
event: content_block_start (type: text, text: "")
event: content_block_delta (type: text_delta, text: "The greatest common divisor ...")
event: content_block_stop
event: message_delta        (stop_reason: "end_turn")
event: message_stop
```

`display: "omitted"` 时只发 `signature_delta`，随后立刻进入 text_delta。

---

## 参考 URL

- Prompt Caching：https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Message Batches（指南）：https://platform.claude.com/docs/en/build-with-claude/message-batches
- Message Batches（API）：https://platform.claude.com/docs/en/api/creating-message-batches
- Vision：https://platform.claude.com/docs/en/build-with-claude/vision
- PDF Support：https://platform.claude.com/docs/en/build-with-claude/pdf-support
- Extended Thinking：https://platform.claude.com/docs/en/build-with-claude/extended-thinking
- Files API：https://platform.claude.com/docs/en/build-with-claude/files
- Rate Limits：https://platform.claude.com/docs/en/api/rate-limits#message-batches-api
