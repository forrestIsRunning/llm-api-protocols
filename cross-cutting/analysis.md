# 跨厂商协议分析：Anthropic Messages vs OpenAI Chat Completions / Responses

> 本文不做字段手册（那是各 provider 官方 reference 的活），只回答「为什么」：
> 为什么各家要有自己的协议？这些字段对一个 Agent runtime 到底意味着什么？为什么 OpenAI 要在 Chat Completions 之外再造一个 Responses API？
> 所有判断以官方文档佐证，必要时给出代码示意。

---

## 1. 为什么各家 provider 都要有自己的协议？

### 1.1 表面差异：字段命名的方言

同样的语义，两家用了不同的词。下表只列最容易踩坑的几个，不追求穷举：

| 语义 | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses |
|---|---|---|---|
| 系统提示 | 顶层 `system`（字符串或数组，可带 cache_control） | `messages` 里 `role: "system"` 的条目 | 顶层 `instructions` |
| 对话历史载体 | `messages`（数组，角色 `user`/`assistant`） | `messages` | `input`（字符串或 typed Items 数组） |
| 输出长度上限 | `max_tokens` | `max_tokens` | `max_output_tokens` |
| 工具定义 | `tools`（含 `input_schema`） | `tools`（含 `function.parameters`） | `tools`（function 工具）+ 内置工具类型 |
| 工具选择策略 | `tool_choice`（`auto`/`any`/`tool`/`none`） | `tool_choice`（同枚举） | `tool_choice`（同枚举） |
| 并行工具调用 | 模型自动多 `tool_use` block | `parallel_tool_calls: bool` | 默认支持，按 Item 输出 |
| 终止原因 | `stop_reason`（`end_turn`/`tool_use`/`max_tokens`/`stop_sequence`/`refusal`...） | `finish_reason`（`stop`/`tool_calls`/`length`/`content_filter`...） | `status`（`completed`/`incomplete`...）+ `incomplete_details` |
| 推理/思考 | `thinking` block（content block 之一，带 `signature`） | `reasoning_effort`（chat） / `reasoning` Item（Responses，可带 `summary` 与 `encrypted_content`） | 同左 |
| 缓存控制 | `cache_control: {type:"ephemeral"}` 显式打点 | 隐式自动缓存 | 隐式自动缓存，比 chat 改进 40–80% |
| 流式增量 | `content_block_delta` 事件 | `choices[0].delta` | typed SSE 事件（`response.output_text.delta` 等） |
| 状态延续 | 无（每次重传 `messages`） | 无（每次重传 `messages`，可选 `store`） | `previous_response_id` + `store`（服务端链式状态） |

字段命名差异看起来是「风格选择」，但下面会看到：每一个命名分歧背后都对应着一条产品哲学或架构取舍。

### 1.2 深层原因 a：模型架构差异决定协议形态

**Anthropic 是「一次性 messages 数组」的无状态协议**。一次请求 = 一次完整的上下文重建。模型本身不记得任何东西，所有状态都由客户端在 `messages` 数组里重新拼装。这与 Claude 的训练/推理范式一致：模型擅长在「全部上下文一次性可见」的前提下做长上下文推理（context window 最高 1M token）。`stop_reason` 返回 `tool_use` 时，客户端拿到 `tool_use` block → 本地执行工具 → 把结果包成 `tool_result` block 追加到 `messages` → 再发一次完整请求。整个 loop 的状态机完全跑在客户端。

**OpenAI Responses 走的是「服务端有状态」路线**。`previous_response_id` 让 provider 记住上一轮的 input/output，客户端只需要传「新的输入」即可续接，旧上下文不必重传。配合 `store: true`（默认）和 Conversations API，可以把 agent 的多轮对话状态外包给 OpenAI。这是为 agentic 长链路场景设计的：一个 agent 可能要做 20 步工具调用，如果每步都重传全部历史，token 与延迟都会爆炸；把状态留在服务端，客户端只负责「输入增量 + 工具结果回传」。

> 形态差异的根因：Anthropic 把模型当成「一个无记忆、强上下文的函数」，状态是调用方的责任；OpenAI 把模型当成「一个有状态的服务」，状态可以托管给 provider。两种哲学都能跑 agent，但适合的负载特征不同。

### 1.3 深层原因 b：产品哲学差异——原生能力暴露 vs 平台化生态

**Anthropic 偏「协议暴露模型的原生能力」**。thinking、tool_use、tool_result 在 Anthropic 协议里都是 **content block 的一等公民**：assistant 回复不是一段字符串，而是一个 block 数组（`[{type:"text",...}, {type:"thinking",...}, {type:"tool_use",...}]`）。这让客户端能精确看到「模型先想了一段，然后调了工具，然后又输出文字」这个内部过程。哲学是：把模型内部的真实结构透明地暴露给调用方，调用方自己决定怎么用。

**OpenAI 偏「平台化、内置工具生态」**。Responses API 把 web search、file search、code interpreter、computer use、image generation、甚至远程 MCP server 都下沉为**协议一等公民的内置工具**——客户端不用自己接搜索、不用自己跑代码沙箱，一个 API 请求内 OpenAI 帮你跑完整个「agentic loop」。哲学是：把 agent 需要的能力做成平台服务，开发者只管描述任务、配好工具，执行细节由平台兜底。

两种哲学折射出对「agent runtime 应该建在哪里」的不同判断：Anthropic 觉得 runtime 在客户端、协议只暴露原语；OpenAI 觉得 runtime 可以长在 provider 侧、协议暴露的是「编排好的能力」。

### 1.4 深层原因 c：商业与生态考量

- **内置工具 = 生态锁定**。一旦 agent 依赖 OpenAI 的 web search / file search / code interpreter，迁到别家意味着要自己实现一整套等价能力。Anthropic 也有 server-side tools（web search / web fetch / code execution），但整体上更克制，强调「client-side tools + MCP connector」的开放路径。
- **服务端状态 = 粘性**。`previous_response_id` + `store` 让历史沉淀在 OpenAI 侧。一旦 agent 依赖这条状态链，换 provider 等于丢失对话记忆，迁移成本陡增。Anthropic 的无状态模型反而天然可移植——状态本来就在客户端手里。
- **缓存 = 成本护城河**。两家都做 prompt caching，但实现路径不同：Anthropic 是显式 `cache_control` 打点（开发者精确控制缓存边界），OpenAI 走隐式自动缓存（Responses 比 chat 改进 40–80%）。哪个更便宜、更省心，往往就直接决定 agent 选哪家。

### 1.5 深层原因 d：演进路径锁定（一旦上线就无法改字段）

API 字段一旦发布、被生产代码依赖，就几乎不可能改名。`max_tokens` 已经在 Chat Completions 里跑了两年，OpenAI 想统一成 `max_output_tokens` 更准确，也只能在新的 Responses API 里改，老 API 必须保持兼容。这就导致：

- 同一家 provider 内部出现 `max_tokens` / `max_output_tokens` / `max_completion_tokens` 多种说法并存；
- `messages` vs `input`、`finish_reason` vs `stop_reason` vs `status`、`tool_calls` vs `tool_use` block 这些「方言」会长期共存，不是设计能力问题，而是「先发协议无法回头」的结构性后果。
- 新能力只能往新协议里堆，老协议靠打补丁（如 Chat Completions 加 `reasoning_effort`、加 `store`），最终老协议臃肿、新协议割裂。

方言不是懒，是 API 演进的物理约束。

### 1.6 深层原因 e：安全与对齐策略差异

- **Refusal 的表达**：Anthropic 用 `stop_reason: "refusal"` + 显式 refusal content，把「模型拒绝」做成一等状态；OpenAI 用 `finish_reason: "content_filter"` 表达类似语义。前者更偏「把对齐行为协议化、可被 agent 显式处理」，后者更偏「过滤层干预」。
- **Thinking signature / encrypted reasoning**：Anthropic 的 `thinking` block 带 `signature`，要求多轮对话里原样回传 thinking block（否则视为篡改），这是为了防止「伪造思考过程」攻击；OpenAI Responses 在 `store:false`（ZDR 场景）下提供 `reasoning.encrypted_content`，把推理 token 加密回传、下次解密续用——同样是「不让客户端随意篡改推理过程」，但实现走加密而非签名。
- **ZDR（Zero Data Retention）**：Anthropic 把「这个功能是否符合零留存」做成每个 feature 的属性（表格里明确标注 ZDR eligible / not），是合规优先的设计；OpenAI 通过 `store:false` + encrypted reasoning 给出等价路径，但更像「在 stateful 协议上打补丁」。

对齐策略的差异，最终都沉淀进了字段语义里。

---

## 2. 对于 Agent 中的 model 调用，这些字段到底意味着什么？

从一个 Agent runtime 的视角，每个字段都不是「配置项」，而是驱动 agent loop 的**控制信号**。下表用「字段（两家对照）| Agent 中的语义 | 为什么 Agent 需要它」三栏说清楚。

| 字段（两家对照） | Agent 中的语义 | 为什么 Agent 需要它 |
|---|---|---|
| `system`（Anthropic） / `instructions`（Responses） / system message（Chat Completions） | 设定 agent 的人格、角色、约束、可用工具的使用规范 | agent 的「身份」与「行为边界」。同一个模型，system 不同就是两个不同的 agent；把工具使用规范写进 system 还能稳定触发工具的概率 |
| `messages`（Anthropic/Chat） / `input`（Responses） | 对话历史与状态注入：user 任务、assistant 已输出、tool 调用与结果 | agent 的「工作记忆」。ReAct loop 的全部轨迹都在这里，agent 每一步决策都基于这段历史的最后几条 |
| `tools` + `tool_choice` + `parallel_tool_calls` | agent 的**动作空间**（tools 列表）与**决策权**（tool_choice：auto=模型自己决定、any=必须调工具、none=纯对话、tool=指定某工具） | 没有 `tools`，agent 只能聊天不能行动；`tool_choice` 是 runtime 控制「这一步该不该动手」的开关，对应 agent 的「思考-行动」切换 |
| `stop_reason`（Anthropic） / `finish_reason`（Chat） / `status`（Responses） | agent loop 的「该不该继续」信号 | **这是 agent loop 的核心状态机入口**：`tool_use`/`tool_calls` → 执行工具 → 回传结果 → 继续循环；`end_turn`/`stop` → 任务完成、退出 loop；`max_tokens`/`length` → 触发截断或重试；`refusal`/`content_filter` → 触发安全分支 |
| `max_tokens` / `max_output_tokens` + `usage` | 成本与上下文预算控制：单步输出上限 + 实际消耗 | agent 必须在「每步花多少」「整个任务还能花多少」之间做预算分配；usage 也是判断「是否该 compaction / 是否该结束」的依据 |
| `thinking`（Anthropic）/ `reasoning`（Responses） | agent 的**内部思考**是否可见、是否可缓存、是否可回传 | 可见思考让 agent 能「展示推理链」给用户/下游 agent；可缓存意味着长 system + 工具定义的推理前缀能省钱；signature/encrypted 版本保证思考不可被篡改（对齐安全） |
| `previous_response_id` + `store`（Responses 独有） | 把状态外包给 provider，简化 agent 状态管理 | 长链路 agent 不必在客户端维护/重传整个 messages 数组，直接用 response id 续接。代价是状态锁在 provider 侧、可观测性下降 |
| `cache_control`（Anthropic）/ 自动缓存（OpenAI） | 长 system prompt + 工具定义 + few-shot 例子的**降本关键** | agent 的 system 与工具定义通常固定且巨大（数 K token），每轮重传全价计费不可接受；缓存命中后 input 成本降一个量级、首 token 延迟也显著降低 |
| `stream` + delta 事件 | agent 的实时反馈与早期工具调用拦截 | 流式让 agent 能「边生成边展示」给用户；更关键的是**早期拦截**：检测到模型要调危险工具时可在 tool 参数流到一半时打断/校验，不必等整轮结束 |

### 2.1 一个标准 agent loop 如何由这些字段驱动

以 Anthropic 风格的 tool-calling loop（本质就是 ReAct）为例，字段如何驱动每一步：

```
1. 构造请求：
   system = agent 人格 + 工具使用规范
   messages = [user 任务]   # 首轮；后续轮会追加 assistant 回复 + tool_result
   tools = [可用工具定义]    # 动作空间
   cache_control 打在 system 和 tools 上  # 降本
   max_tokens = 单步预算
   stream = true             # 想早期拦截就开流式

2. 调用 → 拿到 assistant 回复（content blocks 可能含 text / thinking / tool_use）

3. 读 stop_reason：
   - tool_use     → 解析 tool_use block，本地执行工具，
                    把结果包成 tool_result block 追加到 messages，
                    回到第 1 步（继续 loop）
   - end_turn     → 任务完成，输出 text block，退出 loop
   - max_tokens   → 单步超预算，决定重试/压缩/放弃
   - refusal      → 走安全分支，向用户解释或换策略
```

OpenAI Responses 的 loop 形态一致，差异只在：状态可以靠 `previous_response_id` 续接而不必每轮重传 messages；工具调用与结果以 `function_call` / `function_call_output` Item 出现，靠 `call_id` 关联；`status: "completed"` 对应 `end_turn`，`incomplete` + `incomplete_details` 对应 `max_tokens` 之类的非正常结束。

关键洞察：**`stop_reason`/`finish_reason`/`status` 是 agent loop 的状态机入口**——它决定了「继续循环 / 退出循环 / 走异常分支」。其他所有字段都是为这个状态机提供输入与约束。理解了这一点，就理解了为什么这些字段必须存在、为什么各家都要有一个「本轮为什么停」的显式信号。

---

## 3. 为什么 OpenAI 要走向 Responses API？

### 3.1 Chat Completions 的历史包袱

Chat Completions 是为「聊天补全」设计的，不是为「agent」设计的。它在 agentic 时代的痛点：

- **Stateless**：每次请求都要客户端重传完整 `messages` 数组。多轮工具调用时，messages 越滚越大，token 与延迟线性膨胀。
- **工具全靠 function calling 手搓**：web search、code execution、file retrieval 这些 agent 几乎必备的能力，在 Chat Completions 里都得客户端自己实现并接入，每个开发者重复造轮子。
- **状态管理全在客户端**：客户端要自己存对话历史、自己做 compaction、自己处理 tool_calls 与结果的配对（靠 `tool_call_id`）。
- **reasoning 是打补丁**：`reasoning_effort` 之类参数是后来加的，reasoning 不是一个一等 Item 类型，难表达「这是推理、那是消息、那是工具调用」。

### 3.2 Agentic 时代的痛点

agent 需要的是：长链路工具调用（几十步）、状态延续、内置能力（搜索/代码/文件/计算机使用）、推理能力的协议化暴露。Chat Completions 的表达力撑不住——它只有「messages + tool_calls」两个轴，没有「内置工具」「服务端状态」「推理 Item」这些维度。继续在 Chat Completions 上打补丁会越来越扭曲（见 1.5 的演进路径锁定）。

### 3.3 Responses API 的顶层设计动机

a) **内置工具一等公民**：web search / file search / code interpreter / computer use / image generation / 远程 MCP，全部在协议层声明，OpenAI 服务端帮你跑完整个 agentic loop，一次请求内完成。开发者接入成本从「自己实现一套搜索+一套沙箱」降到「在 tools 里加一项」。

b) **服务端状态（previous_response_id + store）**：上下文与状态外包给 provider，客户端只传增量输入。配合 Conversations API，多轮长链路 agent 不必本地膨胀 messages 数组。ZDR 场景下用 `store:false` + `reasoning.encrypted_content` 把推理 token 加密回传、下次解密续用——状态外移但合规可走。

c) **Reasoning as first-class**：o 系列的推理能力被协议化暴露为 `reasoning` Item（带 `summary`、可带 `encrypted_content`），与 message、function_call 平级。这让 agent 能精确知道「这一步模型先推理了什么、再调了什么工具」。

d) **统一 agentic 接口，取代碎片化的 Assistants API**：Assistants API 是上一代「平台化」尝试，但与 Chat Completions 割裂、概念臃肿。Responses 用一套更干净的「typed Items + 内置工具 + 服务端状态」统一了 agentic 接口，官方定位是「新的 API 原语、Chat Completions 的演进」。

官方文档佐证的几条量化收益：reasoning model 在 Responses 上比 Chat Completions SWE-bench 高约 3%；缓存利用率提升 40–80%。

### 3.4 风险与权衡

- **Vendor lock-in 加深**：内置工具 + 服务端状态 = 双重锁定。agent 依赖 OpenAI 的搜索/沙箱/状态链后，迁移意味着重写能力栈 + 重建对话状态。这是用「省事」换「被绑」。
- **状态外移的可观测性挑战**：messages 不在客户端手里，调试、审计、回放都依赖 provider 暴露的接口。出了 bug，客户端很难独立复现完整上下文。
- **与 Anthropic stateless 哲学的路线分歧**：Anthropic 坚持「状态在客户端、协议暴露原语」，可移植性更好但要求调用方自己建 runtime；OpenAI 走「状态在服务端、协议暴露编排」，省心但绑得深。两条路短期内不会收敛，跨厂商 agent 框架必须同时兼容两种模型。
- **旧协议不会消失**：Chat Completions 仍是大量现有集成的基础，Responses 是「面向未来」的新原语。开发者面临「要不要迁移、迁移多少、什么时候迁移」的决策，而不是「一刀切换掉」。

---

## 4. 两家协议对照速查表

| 维度 | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses |
|---|---|---|---|
| 端点 | `POST /v1/messages` | `POST /v1/chat/completions` | `POST /v1/responses` |
| 认证 header | `x-api-key` + `anthropic-version` | `Authorization: Bearer <key>` | `Authorization: Bearer <key>` |
| 上下文载体 | `messages`（role: user/assistant） | `messages`（role: system/user/assistant/tool） | `input`（字符串或 typed Items） |
| 系统提示 | 顶层 `system` | `messages` 里 system role | 顶层 `instructions` |
| 状态管理 | **无状态**，每次重传 messages | **无状态**（可选 `store`） | **服务端有状态**，`previous_response_id` 链式续接 + `store` |
| 工具模型 | `tools` + content block `tool_use`/`tool_result` | `tools`(function) + `tool_calls` + role `tool` 消息 | `tools` + typed Items `function_call`/`function_call_output`，靠 `call_id` 关联 |
| 内置工具 | server-side: web_search / web_fetch / code_execution；client-side: bash / computer_use / text_editor / memory | 无原生内置（全靠 function calling 手搓） | 一等公民：web_search / file_search / code_interpreter / computer_use / image_generation / 远程 MCP |
| 流式事件风格 | typed content_block 事件（`content_block_delta` 等） | `choices[0].delta` 增量块 | typed SSE 事件（`response.output_text.delta` / `response.completed` 等） |
| 输出长度上限字段 | `max_tokens` | `max_tokens` | `max_output_tokens` |
| token 用量字段 | `usage.{input,output,cache_read,cache_creation}` | `usage.{prompt,completion,total}` | `usage.{input,output,total}` + reasoning 细分 |
| thinking / reasoning | `thinking` content block（带 `signature`，多轮须原样回传） | `reasoning_effort` 参数（补丁式） | `reasoning` Item（带 `summary`，ZDR 下可带 `encrypted_content`） |
| 缓存机制 | 显式 `cache_control: {type:"ephemeral"}` 打点（5m / 1h）；另有自动缓存 | 隐式自动缓存 | 隐式自动缓存，比 chat 改进 40–80% |
| 终止原因字段 | `stop_reason`：end_turn / tool_use / max_tokens / stop_sequence / refusal | `finish_reason`：stop / tool_calls / length / content_filter | `status`：completed / incomplete + `incomplete_details` |
| 批处理 | Message Batches API（异步，便宜 50%） | Batch API | Batch API |
| 状态延续 | 无（客户端自管） | 无（客户端自管，可选 `store`） | `previous_response_id` + Conversations API |
| 安全/对齐表达 | `stop_reason: refusal` + thinking `signature` 防篡改；每 feature 标注 ZDR | `finish_reason: content_filter`；ZDR 靠 `store:false` + encrypted reasoning | `status` + `incomplete_details`；`store:false` + `reasoning.encrypted_content` |
| 典型适用场景 | 想完全自控 runtime、追求可移植性、长上下文一次性推理、需要透明 thinking 的 agent | 已有大量既有集成、简单对话/补全、不依赖内置工具 | 长链路 agentic 工作流、想用内置搜索/沙箱、想把状态托管给 provider、o 系列推理模型 |

---

## 参考 URL

- OpenAI：Responses vs Chat Completions（迁移指南）
  https://developers.openai.com/api/docs/guides/migrate-to-responses
  （旧地址 https://platform.openai.com/docs/guides/responses-vs-chat-completions 已 301 重定向至此）
- Anthropic：Build with Claude 总览
  https://platform.claude.com/docs/en/build-with-claude/overview
  （旧地址 https://docs.claude.com/en/docs/build-with-claude/overview 已 302 重定向至此）
- Anthropic：Extended thinking / Adaptive thinking
  https://platform.claude.com/docs/en/build-with-claude/extended-thinking
- Anthropic：Prompt caching
  https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Anthropic：Tool use
  https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
