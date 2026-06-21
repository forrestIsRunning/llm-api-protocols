# 00 · 心智模型入口：5 分钟看懂三家 LLM API 协议

> 这份文档不是字段手册（那是各 provider 官方 reference 的活），而是让你「**先懂再记**」的 framing。
> 假设你听过 LLM、能写 HTTP 请求，但没读过任何一家的 API 文档。
> 读完后你不会背字段，但会知道：每次调用在做什么、三家在哪里长得一样、在哪里长得不同、为什么不同。
>
> 事实依据：`cross-cutting/analysis.md`、`README.md`。本文不发明字段。

---

## 0. 一句话心智模型

所有 LLM API 本质都是同一件事：

> **「把上下文喂进去 → 模型思考 → 吐出一个停止信号 + 一段输出」**

Anthropic Messages、OpenAI Chat Completions、OpenAI Responses —— 三家协议的所有差异，都是在这个骨架上的三种变体。骨架只有一个：

```mermaid
flowchart LR
    subgraph IN["① 上下文喂进去"]
        S["system / instructions<br/>人格 + 约束"]
        M["messages / input<br/>对话历史 + 工具结果"]
        T["tools<br/>动作空间"]
    end
    MODEL[("模型<br/>思考")]
    subgraph OUT["② 吐出来"]
        STOP["停止信号<br/>stop_reason / finish_reason / status"]
        O["输出<br/>text / tool_use / reasoning"]
    end
    IN --> MODEL --> OUT
    OUT -. "停止信号决定<br/>是否再回到 IN" .-> IN
```

记住这张图。后面所有的「字段差异」「协议变体」，都是这张图上某个环节的换装。

---

## 1. 三个不变的核心动作

不管你调哪家 API，每一次请求都在做三件事。顺序不能颠倒：

```mermaid
flowchart TD
    A["① 注入上下文<br/>context in"] --> B["② 模型生成<br/>model thinks"]
    B --> C["③ 解读停止信号<br/>stop signal"]
    C -->|"tool_use / tool_calls"| A
    C -->|"end_turn / stop / completed"| Z["任务完成<br/>退出 loop"]
    C -->|"max_tokens / length / refusal"| E["异常分支<br/>重试 / 压缩 / 安全处理"]

    style A fill:#e8f0fe,color:#000
    style B fill:#fff4e8,color:#000
    style C fill:#fde8e8,color:#000
    style Z fill:#e8fde8,color:#000
```

### ① 注入上下文（context in）

模型自己什么都不记得。每一次调用，你都要把三样东西重新交代清楚：

- **人格与约束** —— Anthropic 叫顶层 `system`，Chat Completions 塞在 `messages` 里 `role:"system"`，Responses 叫顶层 `instructions`。名字不同，作用一样：告诉模型「你是谁、能干什么、不能干什么」。
- **对话历史** —— Anthropic / Chat 都叫 `messages`，Responses 叫 `input`。里面装着 user 的任务、assistant 上一步的输出、以及工具调用的结果。
- **可用工具** —— 三家都叫 `tools`，定义「模型这一步能动哪些手脚」。没有这一项，模型只能聊天不能行动。

### ② 模型生成（model thinks）

模型不是吐一段字符串就完事。它吐出来的是一个**结构化的输出包**，可能包含三类东西：

- 一段文字（最终回答 / 中间解释）
- 一个或多个工具调用意图（「帮我查一下天气」）
- 一段内部推理（thinking / reasoning，有些模型会暴露）

Anthropic 把这三类东西都做成 content block 数组（`text` / `tool_use` / `thinking` 平级）；OpenAI Chat 用 `choices[0].message` + `tool_calls` 分开表达；Responses 用 typed Items（`message` / `function_call` / `reasoning` 平级）。**表达方式不同，本质都是同一个「输出包」。**

### ③ 解读停止信号（stop signal）—— 最容易被忽略、最关键

每次模型停下来，都会附带一个「我为什么停」的信号：

| Anthropic | OpenAI Chat | OpenAI Responses | 意思 |
|---|---|---|---|
| `stop_reason: end_turn` | `finish_reason: stop` | `status: completed` | 任务做完，收工 |
| `stop_reason: tool_use` | `finish_reason: tool_calls` | `status: completed`（带 function_call Item） | 我要调工具，去执行 |
| `stop_reason: max_tokens` | `finish_reason: length` | `status: incomplete` | 被你给的预算截断了 |
| `stop_reason: refusal` | `finish_reason: content_filter` | （对齐层处理） | 我拒绝/被过滤了 |

**这个信号是 agent loop 的方向盘。**

- `tool_use` / `tool_calls` → 客户端去执行工具，把结果塞回上下文，**继续循环**
- `end_turn` / `stop` / `completed` → 任务完成，**退出循环**
- `max_tokens` / `length` / `incomplete` → 预算不够，**触发截断或重试**
- `refusal` / `content_filter` → 安全分支，**走异常处理**

很多人读 API 文档会盯着「怎么调工具」「怎么流式」这些细节，反而忽略了：**没有停止信号，agent loop 就不知道该不该继续跑。** 它是整个状态机的入口。把这一点刻进脑子，三家协议的骨架你就懂了一半。

---

## 2. 三家协议的三条变体轴

骨架相同，差异落在哪里？三条轴。每条轴上，三家站在不同位置。

```mermaid
flowchart TB
    subgraph AXIS1["轴一：状态放哪？"]
        direction LR
        A1["Anthropic / Chat<br/>stateless<br/>每次重传全部历史"]
        A2["Responses<br/>stateful<br/>previous_response_id 续接"]
    end
    subgraph AXIS2["轴二：工具从哪来？"]
        direction LR
        B1["Anthropic / Chat<br/>全靠你手搓<br/>模型只产出调用意图"]
        B2["Responses<br/>平台内置一等公民<br/>web_search / code_interpreter / file_search…"]
    end
    subgraph AXIS3["轴三：推理是否暴露？"]
        direction LR
        C1["Anthropic<br/>thinking block + signature"]
        C2["Chat<br/>reasoning_effort（不暴露）"]
        C3["Responses<br/>reasoning Item + encrypted_content"]
    end
```

### 轴一：状态放哪？

| | Anthropic Messages | OpenAI Chat | OpenAI Responses |
|---|---|---|---|
| 状态 | **无状态**，客户端自管 | **无状态**，客户端自管 | **服务端有状态**，`previous_response_id` 链式续接 |
| 每轮要传什么 | 完整 `messages` 数组 | 完整 `messages` 数组 | 只传「新的输入」+ 工具结果 |

**类比**：stateless 像你每次打电话给客服，都要把前情提要重新讲一遍；stateful 像你给客服一个会话编号，对方自己记得刚才聊到哪。

- Anthropic 把模型当成「无记忆、强上下文的函数」—— 状态是调用方的责任，可移植性好。
- Responses 把模型当成「有状态的服务」—— 状态托管给 OpenAI，长链路 agent 不必每步重传整个历史，token 与延迟都省。

**选 A 还是 B 取决于**：你是否需要完全自控历史（审计 / 回放 / 迁移 provider）？要 → stateless；如果优先省 token、agent 链路很长（20 步以上）→ stateful。

### 轴二：工具从哪来？

| | Anthropic / Chat | OpenAI Responses |
|---|---|---|
| 工具来源 | 你自己实现 function / tool，模型只产出「调用意图」 | 平台内置 `web_search` / `code_interpreter` / `file_search` / `computer_use` / 远程 MCP 等，一等公民 |

**类比**：Anthropic / Chat 像「**自带工具箱**」—— 模型说「我要用扳手」，你自己从兜里掏扳手出来用；Responses 像「**用平台提供的共享车间**」—— 你只要在 tools 里勾选「车间」，OpenAI 服务端帮你跑完搜索、跑代码、查文件、操纵浏览器，一次请求内完成整个 agentic loop。

- Anthropic 也有 server-side tools（web search / web fetch / code execution），但整体克制，强调「client-side tools + MCP connector」的开放路径。
- Chat Completions 完全没有原生内置工具，全靠 function calling 手搓。
- Responses 把内置能力下沉到协议层，接入成本从「自己实现一套搜索 + 一套沙箱」降到「tools 里加一项」。

**选 A 还是 B 取决于**：你要不要被锁死在这家平台上？要可移植、自建能力栈 → Anthropic / Chat 手搓；要省事、用现成的搜索/沙箱/计算机使用 → Responses 内置工具。**代价是 vendor lock-in 加深**——一旦依赖 OpenAI 的搜索/沙箱/状态链，迁到别家等于重写一整套能力。

### 轴三：推理是否暴露？

| | Anthropic | OpenAI Chat | OpenAI Responses |
|---|---|---|---|
| 推理表达 | `thinking` content block，带 `signature` | `reasoning_effort` 参数，**不暴露思考文本** | `reasoning` Item，带 `summary`，ZDR 下可带 `encrypted_content` |
| 防篡改 | 多轮须原样回传 thinking block（签名校验） | 无 | 加密回传，下次解密续用 |

**类比**：推理像模型的「草稿纸」。

- Anthropic：草稿纸摊开给你看，但你不能改一字（带签名，改了视为篡改）。
- Chat：草稿纸收走，只让你调「思考多用力」（`reasoning_effort`）这个旋钮。
- Responses：草稿纸加密给你看，下次原样带回解密（`encrypted_content`），既不让你改、又能跨轮续用。

**选 A 还是 B 取决于**：你需要让 agent / 用户看到「模型先想了什么」吗？要透明、要做推理链展示 → Anthropic thinking 或 Responses reasoning；只想要推理带来的效果、不在乎过程 → Chat 的 `reasoning_effort` 就够。

---

## 3. 一个统一的 Agent Loop 骨架

把三家放到同一张图上，长这样（以 Anthropic 风格为主，括号标出另两家的对应物）：

```mermaid
sequenceDiagram
    participant C as 客户端 (Agent Runtime)
    participant M as 模型 API

    C->>M: ① system + messages/input + tools<br/>(Anthropic: messages + 顶层 system)<br/>(Chat: messages 含 system role)<br/>(Responses: input + 顶层 instructions)
    M-->>C: ② 输出包 + 停止信号<br/>(Anthropic: tool_use block + stop_reason: tool_use)<br/>(Chat: tool_calls + finish_reason: tool_calls)<br/>(Responses: function_call Item + status: completed)
    Note over C: 停止信号 = tool_use/tool_calls → 继续循环
    C->>C: 本地执行工具
    C->>M: ③ 回传工具结果<br/>(Anthropic: tool_result block 追加进 messages)<br/>(Chat: role:"tool" 消息，靠 tool_call_id 配对)<br/>(Responses: function_call_output Item，靠 call_id 关联)
    M-->>C: ④ 又一轮输出 + 停止信号
    Note over C: 停止信号 = end_turn/stop/completed → 退出循环
    C->>C: 任务完成
```

### 这张图上「长得一样」的地方

- 三段式节奏：**喂上下文 → 拿输出 → 看停止信号决定下一步**，完全一致。
- 工具调用的闭环结构一致：模型产出「调用意图」→ 客户端执行 → 回传「调用结果」→ 再请求。
- 停止信号驱动的状态机入口一致：`tool_*` 继续，`end_turn/stop/completed` 退出。

### 这张图上「长得不同」的地方

| 环节 | Anthropic | OpenAI Chat | OpenAI Responses |
|---|---|---|---|
| 工具调用载体 | `tool_use` / `tool_result` content block | `tool_calls` + `role:"tool"` 消息 | `function_call` / `function_call_output` Item |
| 调用与结果配对 | block 顺序 / `tool_use_id` | `tool_call_id` | `call_id` |
| 状态续接 | 每轮重传全部 `messages` | 每轮重传全部 `messages` | `previous_response_id` 链式续接，只传增量 |
| 工具是否可能由平台代跑 | 否（客户端执行） | 否（客户端执行） | 是（内置工具由 OpenAI 服务端跑完） |
| 推理是否在这一轮出现 | `thinking` block 可见 | 不暴露 | `reasoning` Item 可见 |

**关键洞察**：agent loop 的**形状**三家一致，**状态承载**和**能力来源**三家不同。理解了「形状一致」，你就知道为什么跨厂商 agent 框架（LangChain、LlamaIndex 之类）能抽象出一套统一接口；理解了「承载不同」，你就知道为什么真正的迁移从来不是「换个 base URL」那么简单。

---

## 4. 读到这你应该知道的 5 件事

1. **所有 LLM API 都是同一个骨架**：上下文进 → 模型想 → 停止信号 + 输出出。三家协议的所有差异都是这个骨架上的换装。

2. **停止信号是 agent loop 的方向盘**。`tool_use`/`tool_calls` → 继续循环；`end_turn`/`stop`/`completed` → 退出。忽略它，你的 agent 要么死循环、要么提前收工。

3. **三家协议的差异落在三条轴上**：状态放哪（stateless vs stateful）、工具从哪来（手搓 vs 平台内置）、推理是否暴露（签名 / 不暴露 / 加密）。

4. **Anthropic 和 Chat Completions 形态更接近**：都 stateless、都靠手搓工具；**Responses 是另一种哲学**：状态托管 + 内置工具 + 推理一等公民，省心但绑得深。

5. **字段命名差异不是设计随意，是演进锁定的物理约束**。`max_tokens` / `max_output_tokens`、`messages` / `input`、`stop_reason` / `finish_reason` / `status` 这些「方言」会长期共存——先发的协议无法回头改名，新能力只能往新协议里堆。

---

## 5. 下一步去哪读

按 `README.md` 的由浅入深路径走：

1. **先建立协议骨架** → `anthropic/messages-api.md` §1-4、`openai/chat-completions.md` §1-5
2. **看动态行为** → `anthropic/streaming-and-tools.md`、`openai/chat-completions.md` §6-7
3. **看高级能力** → `anthropic/advanced-features.md`、`openai/responses-api.md`
4. **理解为什么** → `cross-cutting/analysis.md`

读完这份心智模型再看上面四步，你会发现：所有具体字段，都是在第 0 节那张骨架图的某个环节上「换了个名字」或「多加了维度」。带着这个 framing 读，不会迷路。

---

> 快照日期：2026-06-21。字段与枚举以官方在线 Reference 为准。
