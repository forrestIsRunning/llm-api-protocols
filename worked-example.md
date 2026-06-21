# 同一个 agent 任务，三家协议逐字节对照演练

> 同一个故事讲三遍：用户问「旧金山明天天气怎么样」，agent 调一次 `get_weather` 工具，拿到结果后回复。三套协议走完整两轮流式 + tool calling，让差异自然浮现。
>
> 全部字段名、事件名、结构均取证自 `anthropic/streaming-and-tools.md`、`openai/chat-completions.md`、`openai/responses-api.md`，未自行编造。

---

## 1. 场景与工具定义

### 1.1 agent 人设

一个天气查询 agent：接收用户的自然语言提问，必要时调用 `get_weather` 工具获取真实天气数据，再用自然语言回应用户。本文聚焦客户端执行的 function 工具，不涉及服务端内置工具。

### 1.2 `get_weather` 工具的统一 schema 思路

三家用同一份 JSON Schema 思路：入参 `location`（必填，城市+州）、`unit`（可选，`celsius` / `fahrenheit`），返回一个温度字符串。但各家「包裹方式」不同：

**Anthropic Messages**（`tools[].input_schema`，schema 直接挂在工具定义上）：

```json
{
  "name": "get_weather",
  "description": "Get the current weather in a given location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
    },
    "required": ["location"]
  }
}
```

**OpenAI Chat Completions**（外部标签：`function` 键包裹，schema 在 `parameters`）：

```json
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get the current weather in a given location",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"},
        "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
      },
      "required": ["location"],
      "additionalProperties": false
    },
    "strict": true
  }
}
```

**OpenAI Responses**（内部标签：`name` / `parameters` 提到顶层，无 `function` 包裹）：

```json
{
  "type": "function",
  "name": "get_weather",
  "description": "Get the current weather in a given location",
  "parameters": {
    "type": "object",
    "properties": {
      "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
    },
    "required": ["location"]
  },
  "strict": true
}
```

一眼可见三家在「schema 放哪」上的分歧：Anthropic 用 `input_schema`、Chat 用 `function.parameters`、Responses 用顶层 `parameters`。

---

## 2. Anthropic Messages 版完整演练

端点 `POST https://api.anthropic.com/v1/messages`，header 带 `x-api-key` 与 `anthropic-version: 2023-06-01`，请求体设 `"stream": true`。事件以 SSE `event:` / `data:` 两行一帧推送，`data` 内 JSON 自带 `type` 字段与 `event:` 名冗余一致。

### Step 1：首次流式请求 → text + tool_use block

请求：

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
      {"role": "user", "content": "旧金山明天天气怎么样"}
    ],
    "stream": true
  }'
```

流式事件流（逐行注释）：

```bash
# 消息开始。content 为空数组，usage 给 input_tokens + 初始 output_tokens(2)
event: message_start
data: {"type":"message_start","message":{"id":"msg_014p7gG3wDgGV9EUtLvnow3U","type":"message","role":"assistant","model":"claude-opus-4-8","stop_sequence":null,"usage":{"input_tokens":472,"output_tokens":2},"content":[],"stop_reason":null}}

# 第 0 个内容块开始：text 块（Claude 先说一句话再调工具）
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

# 保活心跳，可忽略
event: ping
data: {"type":"ping"}

# text_delta 逐片段
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"好的"}}
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":",我来查一下旧金山明天的天气。"}}

# text 块结束
event: content_block_stop
data: {"type":"content_block_stop","index":0}

# 第 1 个内容块开始：tool_use 块。注意 input 初始为 {} 占位符,真实 input 来自后续 input_json_delta
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01T1x1fJ34qAmk2tNTrN7Up6","name":"get_weather","input":{}}}

# input_json_delta：partial_json 字符串片段,需按 index 顺序拼接
event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"location\":"}}
event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":" \"San Francisco, CA\"}"}}

# tool_use 块结束。此时对累积串 JSON.parse 得到 {"location":"San Francisco, CA"}
event: content_block_stop
data: {"type":"content_block_stop","index":1}

# 顶层消息更新:stop_reason=tool_use,usage 为累计值(output_tokens 累计)
event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"tool_use","stop_sequence":null},"usage":{"output_tokens":89}}

# 消息结束
event: message_stop
data: {"type":"message_stop"}
```

**解读**：Anthropic 把文本和工具调用都塞进 `assistant` 消息的 `content` 数组，分别是 `text` 块和 `tool_use` 块。工具入参不是一次性给对象，而是 `input_json_delta.partial_json` 字符串片段拼接，`content_block_stop` 后才能 `JSON.parse`。`content_block_start` 里的 `input:{}` 只是占位符，千万别拿它当真实入参。`stop_reason` 终态值只在 `message_delta` 出现（`message_start` 里是 `null`）。

### Step 2：客户端解析 stop_reason=tool_use

要点:对同一 `index` 的 `input_json_delta.partial_json` 做**字符串拼接**（不是对象合并），`content_block_stop` 后再 `JSON.parse` 得到完整 `input`;`content_block_start` 里的 `input:{}` 是占位符,别用它。分支信号是 `message_delta` 事件里的 `delta.stop_reason == "tool_use"`（`message_start` 里为 `null`）。`message_delta.usage` 是**累计**值不是增量,别叠加到 `message_start.usage` 上。

### Step 3：执行工具，构造 tool_result content block 回传

应用执行 `get_weather({"location": "San Francisco, CA"})` 得到 `"明天多云,最高 18°C"`。然后构造第二轮请求。关键：消息历史必须含「原 user 消息 + 上一步 assistant 的完整 content（含 tool_use 块）+ 新 user 消息（含 tool_result 块）」。Anthropic 没有 `tool` / `function` 角色，`tool_result` 放在 `user` 消息的 `content` 数组里。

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
      {"role": "user", "content": "旧金山明天天气怎么样"},
      {"role": "assistant", "content": [
        {"type": "text", "text": "好的,我来查一下旧金山明天的天气。"},
        {"type": "tool_use", "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6", "name": "get_weather", "input": {"location": "San Francisco, CA"}}
      ]},
      {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6", "content": "明天多云,最高 18°C"}
      ]}
    ],
    "stream": true
  }'
```

**解读**：`tool_result.tool_use_id` 必须精确匹配 `tool_use.id`。`tool_result` 必须紧跟在对应 `tool_use` 所在 assistant 消息之后，且若同一 user 消息里还有 text，`tool_result` 必须排在前面，否则 400。

### Step 4：二次请求 → 流式拿到最终回答 + stop_reason=end_turn

```bash
# 消息开始
event: message_start
data: {"type":"message_start","message":{"id":"msg_01B","role":"assistant","model":"claude-opus-4-8","stop_reason":null,"usage":{"input_tokens":512,"output_tokens":2},"content":[]}}

# 第 0 块:text
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}}
event: content_block_stop
data: {"type":"content_block_stop","index":0}

# stop_reason=end_turn,闭环完成
event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn","stop_sequence":null},"usage":{"output_tokens":40}}
event: message_stop
data: {"type":"message_stop"}
```

**解读**：`stop_reason == "end_turn"` 表示自然结束。若 Claude 认为还需调用别的工具，会再次返回 `tool_use`，循环继续。本轮没有 `tool_use` 块，纯文本回答。

---

## 3. OpenAI Chat Completions 版完整演练

端点 `POST https://api.openai.com/v1/chat/completions`，header `Authorization: Bearer $OPENAI_API_KEY`。流式 SSE 是纯 `data: <json>` 行（没有 Anthropic 的 `event:` 行），每行是一个 `chat.completion.chunk` 对象，以 `data: [DONE]` 终止。

### Step 1：首次流式请求 → assistant.tool_calls

```bash
curl -N https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [
      {"role": "user", "content": "旧金山明天天气怎么样"}
    ],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"}
          },
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }
    }],
    "tool_choice": "auto",
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

流式事件流：

```bash
# 首个 chunk:delta 带 role=assistant(仅首 chunk 出现)
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

# delta.tool_calls 增量:index=0 区分同一轮内不同 call
# id 与 function.name 仅该 call 首个增量出现
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_abc123","type":"function","function":{"name":"get_weather","arguments":""}}]},"finish_reason":null}]}

# arguments 是字符串增量,需累加拼接(类似 Anthropic 的 input_json_delta)
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"{\"loc"}}]},"finish_reason":null}]}
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"ation\":\"San Francisco, CA\"}"}}]},"finish_reason":null}]}

# 终止 chunk:finish_reason=tool_calls(注意是复数)
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

# include_usage=true 时,[DONE] 之前多发一个 choices 为空、带 usage 的 chunk
data: {"id":"chatcmpl-1","object":"chat.completion.chunk","created":1718947200,"model":"gpt-4o","choices":[],"usage":{"prompt_tokens":47,"completion_tokens":22,"total_tokens":69}}

# 流结束标志(固定字符串,非 JSON)
data: [DONE]
```

**解读**：Chat 的流式不像 Anthropic 那样分 `message_start` / `content_block_start` 等多类事件，只有一种 `chat.completion.chunk`，全靠 `delta` 字段的内容区分（`role` / `content` / `tool_calls`）。工具入参的拼接思路与 Anthropic 同源：`function.arguments` 是 JSON 字符串片段，按 `index` 累加，最后 `json.loads`。注意 `content` 在调工具时通常为 `null` 或空字符串，这是合法行为不是错误。终止靠 `finish_reason == "tool_calls"`（复数）+ 末尾 `data: [DONE]`。

### Step 2：客户端解析 finish_reason=tool_calls

要点:对 `delta.tool_calls[]` 按 `index` 累加 `function.arguments` 字符串,`id` 与 `function.name` 仅该 call 首个增量出现。`arguments` 是字符串不是对象,模型可能生成非法 JSON,必须 `json.loads` 后校验。分支信号是末尾 chunk 的 `choices[0].finish_reason == "tool_calls"`（复数）。`include_usage=true` 的最后 usage-only chunk 可能因连接中断收不到,不能依赖它做计费对账。`content` 为 `null`/空串是调工具时的合法行为。

### Step 3：执行工具,用 role=tool 消息回传

执行 `get_weather({"location": "San Francisco, CA"})` 得到 `"明天多云,最高 18°C"`。回传时用独立的 `tool` 角色消息,`tool_call_id` 对应 `assistant.tool_calls[].id`。注意这里与 Anthropic 的根本差异:Anthropic 把结果塞回 `user.content` 数组的 `tool_result` 块,Chat 用独立的 `role: tool` 消息。

```bash
curl -N https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [
      {"role": "user", "content": "旧金山明天天气怎么样"},
      {"role": "assistant", "content": null, "tool_calls": [
        {"id": "call_abc123", "type": "function", "function": {"name": "get_weather", "arguments": "{\"location\":\"San Francisco, CA\"}"}}
      ]},
      {"role": "tool", "tool_call_id": "call_abc123", "content": "明天多云,最高 18°C"}
    ],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {"location": {"type": "string"}},
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }
    }],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

**解读**：并行调用多个工具时,每个 `tool_calls[].id` 都要单独回传一条 `tool` 消息,且 `tool_call_id` 一一对应,漏传/错传会 400。`assistant.content` 在上一轮是 `null` 是正常的,原样回传即可。

### Step 4：二次请求 → 流式拿到最终回答 + finish_reason=stop

```bash
data: {"id":"chatcmpl-2","object":"chat.completion.chunk","created":1718947300,"model":"gpt-4o","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}
data: {"id":"chatcmpl-2","object":"chat.completion.chunk","created":1718947300,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":"旧金山明天多云"},"finish_reason":null}]}
data: {"id":"chatcmpl-2","object":"chat.completion.chunk","created":1718947300,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":",最高气温 18°C,建议带件薄外套。"},"finish_reason":null}]}
data: {"id":"chatcmpl-2","object":"chat.completion.chunk","created":1718947300,"model":"gpt-4o","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}
data: {"id":"chatcmpl-2","object":"chat.completion.chunk","created":1718947300,"model":"gpt-4o","choices":[],"usage":{"prompt_tokens":88,"completion_tokens":18,"total_tokens":106}}
data: [DONE]
```

**解读**：自然结束的信号是 `finish_reason == "stop"`（注意与 Anthropic 的 `end_turn` 命名不同）。本轮 `delta` 里只有 `content` 文本增量,没有 `tool_calls`。

---

## 4. OpenAI Responses 版完整演练

端点 `POST https://api.openai.com/v1/responses`,header 同 Chat。核心变化:`input` 取代 `messages`、`instructions` 取代 system message、`output` 是类型化 item 数组而非 `choices[0].message`、流式用类型化事件而非单一 chunk 类型、支持 `previous_response_id` stateful 续接。

### Step 1：首次流式请求 → function_call output item

```bash
curl -N https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "instructions": "你是一个天气查询助手,需要时调用 get_weather 工具。",
    "input": "旧金山明天天气怎么样",
    "tools": [{
      "type": "function",
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "parameters": {
        "type": "object",
        "properties": {"location": {"type": "string", "description": "The city and state, e.g. San Francisco, CA"}},
        "required": ["location"]
      },
      "strict": true
    }],
    "store": true,
    "stream": true
  }'
```

流式事件流（Responses 用类型化事件,每个事件名带明确语义）:

```bash
# 响应对象创建,status: in_progress
event: response.created
data: {"type":"response.created","response":{"id":"resp_001","object":"response","status":"in_progress","model":"gpt-4o","output":[]}}

# output 数组新增一个 item:function_call
event: response.output_item.added
data: {"type":"response.output_item.added","output_index":0,"item":{"type":"function_call","id":"fc_001","call_id":"call_abc123","name":"get_weather","arguments":""}}

# 函数调用 arguments 增量(独立事件类型,不是塞进 delta.tool_calls)
event: response.function_call_arguments.delta
data: {"type":"response.function_call_arguments.delta","output_index":0,"delta":"{\"loc"}
event: response.function_call_arguments.delta
data: {"type":"response.function_call_arguments.delta","output_index":0,"delta":"ation\":\"San Francisco, CA\"}"}

# arguments 拼装完成,给出完整字符串
event: response.function_call_arguments.done
data: {"type":"response.function_call_arguments.done","output_index":0,"arguments":"{\"location\":\"San Francisco, CA\"}"}

# 该 function_call item 完成
event: response.output_item.done
data: {"type":"response.output_item.done","output_index":0,"item":{"type":"function_call","id":"fc_001","call_id":"call_abc123","name":"get_weather","arguments":"{\"location\":\"San Francisco, CA\"}"}}

# 整个响应完成:status=completed(注意是 completed 不是 stop/end_turn)
# 此时 response.status 是 incomplete,因为 function 需客户端执行后回传才真正闭环
event: response.completed
data: {"type":"response.completed","response":{"id":"resp_001","object":"response","status":"incomplete","model":"gpt-4o","output":[{"type":"function_call","id":"fc_001","call_id":"call_abc123","name":"get_weather","arguments":"{\"location\":\"San Francisco, CA\"}"}],"usage":{"input_tokens":50,"output_tokens":20,"total_tokens":70}}}
```

**解读**：Responses 的 `function_call` 是 output 数组里独立的 item 类型（有 `id` / `call_id` / `name` / `arguments`），不像 Chat 那样嵌在 `assistant.tool_calls[]` 里,也不像 Anthropic 那样是 assistant content 数组里的 `tool_use` 块。`call_id`（如 `call_abc123`）是回传结果时的关联键。`arguments` 同样是 JSON 字符串需 `json.loads`。流式有专门的 `response.function_call_arguments.delta` / `.done` 事件,比 Chat 的「混在 delta.tool_calls 里」更显式。`store: true` 让响应存于服务端,下一步可凭 `previous_response_id` 续接。当 output 含需客户端执行的 function_call 时,`status` 是 `incomplete` 而非 `completed`。

### Step 2：客户端解析 status=incomplete + function_call item

要点:监听 `response.output_item.done`,若 `item.type == "function_call` 则收集（含 `call_id` / `name` / `arguments` 字符串）;`response.completed` 事件给出终态 `response.status`,值为 `incomplete` 表示有 function 待客户端执行。与前两家靠单一 `stop_reason` / `finish_reason` 字符串判断不同,Responses 靠 item 类型 + status 双信号。

### Step 3：执行工具,用 function_call_output input item 回传

执行 `get_weather({"location": "San Francisco, CA"})` 得到 `"明天多云,最高 18°C"`。回传方式有两种,这里先演示「手动 item 回放」（与 Chat/Anthropic 重传上下文思路一致）,再在 Step 4 演示 `previous_response_id` 续接。

手动回放:把上轮的 `function_call` item 和本轮的 `function_call_output` item 都放进 `input` 数组。

```bash
curl -N https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "instructions": "你是一个天气查询助手,需要时调用 get_weather 工具。",
    "input": [
      {"type": "message", "role": "user", "content": "旧金山明天天气怎么样"},
      {"type": "function_call", "call_id": "call_abc123", "name": "get_weather", "arguments": "{\"location\":\"San Francisco, CA\"}"},
      {"type": "function_call_output", "call_id": "call_abc123", "output": "明天多云,最高 18°C"}
    ],
    "tools": [{
      "type": "function",
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "parameters": {
        "type": "object",
        "properties": {"location": {"type": "string"}},
        "required": ["location"]
      },
      "strict": true
    }],
    "store": true,
    "stream": true
  }'
```

**解读**：`function_call_output` 是 input 数组里的独立 item 类型,靠 `call_id` 关联到对应的 `function_call` item。这与 Chat 的「`role: tool` 消息 + `tool_call_id`」、Anthropic 的「`tool_result` 块 + `tool_use_id`」是同一思想的三个不同表达,但 Responses 的类型化 item 让职责更清晰（工具调用和工具结果是两种 item,不再 glued together）。

### Step 4：二次请求 → 流式拿到最终回答,可选 previous_response_id 续接

**方式 A（推荐,stateful 续接,省去重传上下文）**:第一轮已 `store: true`,拿到 `resp_001`。第二轮只需 `previous_response_id` + 新 input,服务端自动把 `resp_001` 的 output 注入本轮上下文。

```bash
curl -N https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "previous_response_id": "resp_001",
    "input": [
      {"type": "function_call_output", "call_id": "call_abc123", "output": "明天多云,最高 18°C"}
    ],
    "stream": true
  }'
```

流式事件流:

```bash
event: response.created
data: {"type":"response.created","response":{"id":"resp_002","object":"response","status":"in_progress","model":"gpt-4o","previous_response_id":"resp_001","output":[]}}

# output 新增 message item
event: response.output_item.added
data: {"type":"response.output_item.added","output_index":0,"item":{"type":"message","id":"msg_002","role":"assistant","content":[]}}

# message 的 content 新增一个 part
event: response.content_part.added
data: {"type":"response.content_part.added","output_index":0,"content_index":0,"part":{"type":"output_text","text":""}}

# 文本增量(独立事件类型)
event: response.output_text.delta
data: {"type":"response.output_text.delta","output_index":0,"content_index":0,"delta":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}

# 文本输出完成
event: response.output_text.done
data: {"type":"response.output_text.done","output_index":0,"content_index":0,"text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}

# part 完成
event: response.content_part.done
data: {"type":"response.content_part.done","output_index":0,"content_index":0,"part":{"type":"output_text","text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}}

# message item 完成
event: response.output_item.done
data: {"type":"response.output_item.done","output_index":0,"item":{"type":"message","id":"msg_002","role":"assistant","status":"completed","content":[{"type":"output_text","text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}]}}

# 整个响应完成:status=completed,含 usage
event: response.completed
data: {"type":"response.completed","response":{"id":"resp_002","object":"response","status":"completed","model":"gpt-4o","previous_response_id":"resp_001","output":[{"type":"message","id":"msg_002","role":"assistant","status":"completed","content":[{"type":"output_text","text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}]}],"usage":{"input_tokens":88,"output_tokens":18,"total_tokens":106},"output_text":"旧金山明天多云,最高气温 18°C,建议带件薄外套。"}}
```

**解读**：`previous_response_id` 让你不用重传整段上下文,服务端自动把上轮 output 当作本轮 input 前置。但注意:上轮 tokens 仍会计入本轮计费,「不重传数据」≠「免费用上下文」。`response.output_text` 是便利字段,把所有 `output_text` part 拼成一个字符串,直接取文本时用它,不用遍历 output。`response.completed` 携带终态 `status == completed`（注意与 Chat 的 `finish_reason: stop`、Anthropic 的 `stop_reason: end_turn` 命名都不同）。

---

## 5. 三家并排对照表

| 步骤/维度 | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses |
|---|---|---|---|
| 端点 | `POST /v1/messages` | `POST /v1/chat/completions` | `POST /v1/responses` |
| 请求载体（历史） | `messages` 数组,role+content 块数组 | `messages` 数组,role+content/tool_calls | `input` item 数组(类型化)+ `instructions`(取代 system) |
| 工具定义 schema 字段 | `tools[].input_schema` | `tools[].function.parameters`(外部 `function` 包裹) | `tools[].parameters`(内部标签,属性在顶层) |
| 工具强制调用 | `tool_choice: {"type":"any"/"tool","name":...}` | `tool_choice: "required"` 或 `{"type":"function","function":{"name":...}}` | `tool_choice: "required"` 或 `{"type":"...","name":...}` |
| 工具调用产出形态 | assistant `content` 数组里的 `tool_use` 块(`type`/`id`/`name`/`input`) | `choices[0].message.tool_calls[]`(`id`/`type`/`function.name`/`function.arguments`) | output 数组里的 `function_call` item(`id`/`call_id`/`name`/`arguments`) |
| 入参是对象还是字符串 | 流式靠 `input_json_delta.partial_json` 字符串拼接,parse 后得对象;非流式直接是对象 | `function.arguments` 始终是 JSON 字符串,需 `json.loads` | `arguments` 始终是 JSON 字符串,需 `json.loads` |
| 流式入参增量事件 | `content_block_delta` + `delta.type=input_json_delta` | `delta.tool_calls[].function.arguments` 字符串片段(混在通用 chunk 里) | 独立 `response.function_call_arguments.delta` / `.done` 事件 |
| 流式基础事件结构 | SSE `event:` + `data:`,多种事件类型(message_start/content_block_start/...) | 纯 `data:` 行,单一 `chat.completion.chunk` 靠 `delta` 内容区分 | SSE `event:` + `data:`,类型化事件(response.created/output_item.added/...) |
| 停止信号字段名 | `stop_reason`（值 `tool_use` / `end_turn`） | `finish_reason`（值 `tool_calls` / `stop`） | `status`（值 `incomplete` / `completed`）+ item 类型判断 |
| 停止信号出现在哪个事件 | `message_delta` 事件的 `delta.stop_reason` | 末尾 chunk 的 `choices[0].finish_reason` | `response.completed` 事件的 `response.status` |
| 回传结果形态 | `user` 消息 `content` 数组里的 `tool_result` 块(`tool_use_id`+`content`) | 独立 `role: tool` 消息(`tool_call_id`+`content`) | input 数组里的 `function_call_output` item(`call_id`+`output`) |
| 回传关联键 | `tool_use_id`（对 `tool_use.id`,形如 `toolu_xxx`） | `tool_call_id`（对 `tool_calls[].id`,形如 `call_xxx`） | `call_id`（对 `function_call.call_id`,形如 `call_xxx`） |
| 第二轮是否需重传上下文 | 是,必须含原 user + 上轮 assistant content(含 tool_use 块) + 新 user(含 tool_result) | 是,必须含原 user + 上轮 assistant(含 tool_calls) + tool 消息 | 否,可用 `previous_response_id` 续接(前提上轮 `store:true`);也可手动回放 items |
| 流式终止标志 | `event: message_stop` | `data: [DONE]` | `event: response.completed` |
| stateful 支持 | 无,纯无状态 | 无,纯无状态(`store` 仅用于 retrieve) | 有,`store:true` + `previous_response_id` |
| usage 获取 | `message_start`(初始 input) + `message_delta`(累计 output) | `include_usage:true` 时末尾单独 chunk | `response.completed` 事件的 `response.usage` |

---

## 6. 读到这你应该感受到的 3 个差异

**1. stateless 重传 vs stateful 续接。** Anthropic 和 Chat Completions 都是无状态的:第二轮必须把完整对话历史（用户提问、上一轮 assistant 的工具调用、工具结果）原样塞回请求体重发,客户端是上下文的唯一保管者。Responses API 多了一条 stateful 路径:第一轮 `store: true` 让响应存于服务端,第二轮只需 `previous_response_id` + 新的 `function_call_output` input item,服务端自动把上轮 output 注入上下文。代价是上轮 tokens 仍计费,省的是「重传数据」而非「重传计费」。

**2. 工具调用的形态三态。** 同一个「模型决定调用 get_weather」,在 Anthropic 里是 assistant `content` 数组里的 `tool_use` 块（`input` 是对象,流式靠 `input_json_delta` 拼字符串）;在 Chat 里是 `assistant.tool_calls[]`（`function.arguments` 永远是 JSON 字符串,需 `json.loads`）;在 Responses 里是 output 数组里独立的 `function_call` item（`arguments` 也是字符串,但有专属的 `response.function_call_arguments.delta` 流式事件）。回传结果也三态:Anthropic 塞回 `user.content` 的 `tool_result` 块、Chat 用独立 `role: tool` 消息、Responses 用 input 里的 `function_call_output` item。关联键的命名也各异:`tool_use_id` / `tool_call_id` / `call_id`。

**3. 停止信号的命名与位置。** 判断「该去执行工具了」这件事,三家用了三个不同的字段名和位置:Anthropic 是 `message_delta` 事件里的 `delta.stop_reason == "tool_use"`（单数）;Chat 是末尾 chunk 的 `choices[0].finish_reason == "tool_calls"`（复数）;Responses 则是「output 含 `function_call` item 且 `status == incomplete`」的双信号,真正闭环靠 `response.completed` 事件里的 `status == completed`。同理「自然结束」分别是 `end_turn` / `stop` / `completed`,没有统一。流式的终止标志也不同:`message_stop` / `data: [DONE]` / `response.completed`。迁移代码时这些命名差异是最容易踩的坑。
