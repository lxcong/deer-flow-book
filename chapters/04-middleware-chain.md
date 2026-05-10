# 第 4 章 Middleware 链：18 个中间件的执行流与设计学

> "时序就是契约。Middleware 之间不直接通信，它们通过 state 交换数据；
> 而 state 在每个时刻应该处于什么状态——这件事完全由顺序决定。"

LangChain 1.0 把"Agent middleware"作为一等公民引入：每个 middleware 不再只是一个函数，而是一个可以挂接到 Agent 生命周期中四个不同时刻、并且可以包裹模型调用与工具调用的对象。
DeerFlow 没有客气，把这个机制用到了极致——主 agent 默认装载 14 个 middleware，加上可选/共享部分一共有 18 个之多。

本章把这 18 个 middleware 当成一个整体来读：执行流、数据契约、设计权衡、删掉一个会发生什么。

---

## 4.1 LangChain Agent Middleware 模型回顾

`langchain.agents.create_agent` 接受一个 `middleware: list[AgentMiddleware]` 参数。每个 `AgentMiddleware` 子类可以实现以下五类钩子的任意组合：

| 钩子 | 何时触发 | 一次会话执行几次 |
|------|---------|-----------------|
| `before_agent` | 整轮 invoke 开始前 | 1 次 |
| `before_model` | 每次调用模型之前 | 每个 model call 1 次 |
| `after_model` | 每次模型返回之后 | 每个 model call 1 次 |
| `after_agent` | 整轮 invoke 结束之前 | 1 次 |
| `wrap_tool_call` | 包裹每个工具调用（栈式包裹） | 每个 tool call 1 次 |
| `wrap_model_call` | 包裹每次模型调用（栈式包裹） | 每个 model call 1 次 |

对应的 `abefore_*` / `aafter_*` / `awrap_*` 是 async 版本，默认会回退到同步实现。

### 关键执行规则

LangChain 内部用同一个 list 决定五类钩子的相对顺序，但每类钩子的方向不同：

```
chain = [M0, M1, M2, ..., MN]

before_agent / before_model:  M0 → M1 → M2 → ... → MN   （正序）
after_model  / after_agent:   MN → ... → M2 → M1 → M0   （反序）
wrap_tool_call / wrap_model_call:  M0 包 M1 包 M2 ... 包 handler  （栈式包裹）
```

`wrap_*` 是真正的洋葱模型——`M0.wrap_*` 最外层、`MN.wrap_*` 最内层、handler 在最内核。
而 `before_*` / `after_*` 不是洋葱：每个 middleware 只负责自己那一刻的副作用，并不嵌套。这是 DeerFlow middleware 链的第一个反直觉点。

```mermaid
graph LR
    subgraph "正序：进入"
        BA["before_agent<br/>0→N"]
        BM["before_model<br/>0→N"]
    end
    subgraph "栈式：包裹"
        WMC["wrap_model_call<br/>0(外) … N(内)"]
        WTC["wrap_tool_call<br/>0(外) … N(内)"]
    end
    subgraph "反序：退出"
        AM["after_model<br/>N→0"]
        AA["after_agent<br/>N→0"]
    end
    BA --> BM --> WMC --> AM --> AA
    AM -.tool call.-> WTC -.-> AM
```

> **核心心智模型**：列表位置 = 离 model 的距离。
> 位置 0 = 最外层；位置 N = 最贴近 model；钩子方向决定"从外到内"还是"从内到外"。

---

## 4.2 DeerFlow 18 个 Middleware 全景表

按 **lead agent 实际装配顺序**（`tool_error_handling_middleware.py:129` 的 `build_lead_runtime_middlewares` + `lead_agent/agent.py:240` 的 `_build_middlewares`）排列。
"Hook" 列表示该 middleware 实际挂接的钩子；"Lead/Sub" 表示是否进入主 agent / subagent 链。

| # | Middleware | 文件 | Hook 类型 | Lead | Sub | 触发条件 |
|---|-----------|------|----------|:---:|:---:|---------|
| 1 | `ThreadDataMiddleware` | `thread_data_middleware.py` | `before_agent` | ✓ | ✓ | 始终 |
| 2 | `UploadsMiddleware` | `uploads_middleware.py` | `before_agent` | ✓ | ✗ | lead-only |
| 3 | `SandboxMiddleware` | `sandbox/middleware.py` | `before_agent` + `after_agent` | ✓ | ✓ | 始终 |
| 4 | `DanglingToolCallMiddleware` | `dangling_tool_call_middleware.py` | `wrap_model_call` | ✓ | ✓ | 始终 |
| 5 | `LLMErrorHandlingMiddleware` | `llm_error_handling_middleware.py` | `wrap_model_call` | ✓ | ✓ | 始终 |
| 6 | `GuardrailMiddleware` | `guardrails/middleware.py` | `wrap_tool_call` | ◆ | ◆ | `guardrails.enabled` |
| 7 | `SandboxAuditMiddleware` | `sandbox_audit_middleware.py` | `wrap_tool_call` | ✓ | ✓ | 始终 |
| 8 | `ToolErrorHandlingMiddleware` | `tool_error_handling_middleware.py` | `wrap_tool_call` | ✓ | ✓ | 始终 |
| 9 | `DynamicContextMiddleware` | `dynamic_context_middleware.py` | `before_agent` | ✓ | ✗ | lead-only |
| 10 | `SummarizationMiddleware` | `summarization_middleware.py` | `before_model` | ◆ | ✗ | `summarization.enabled` |
| 11 | `TodoMiddleware` | `todo_middleware.py` | `before_model` + `after_model` | ◆ | ✗ | `is_plan_mode` |
| 12 | `TokenUsageMiddleware` | `token_usage_middleware.py` | `after_model` | ◆ | ✗ | `token_usage.enabled` |
| 13 | `TitleMiddleware` | `title_middleware.py` | `after_model` | ✓ | ✗ | `title.enabled` |
| 14 | `MemoryMiddleware` | `memory_middleware.py` | `after_agent` | ✓ | ✗ | `memory.enabled` |
| 15 | `ViewImageMiddleware` | `view_image_middleware.py` | `before_model` | ◆ | ◆ | `model.supports_vision` |
| 16 | `DeferredToolFilterMiddleware` | `deferred_tool_filter_middleware.py` | `wrap_model_call` + `wrap_tool_call` | ◆ | ✗ | `tool_search.enabled` |
| 17 | `SubagentLimitMiddleware` | `subagent_limit_middleware.py` | `after_model` | ◆ | ✗ | `subagent_enabled` |
| 18 | `LoopDetectionMiddleware` | `loop_detection_middleware.py` | `after_model` | ◆ | ✗ | `loop_detection.enabled` |
| **末** | `ClarificationMiddleware` | `clarification_middleware.py` | `wrap_tool_call` | ✓ | ✗ | 始终最后 |

✓ = 始终启用；◆ = 配置启用；✗ = 不在该链中。

**主 agent 全开时**：18 个 middleware（Clarification 始终在末位）。
**Subagent**（`build_subagent_runtime_middlewares`）：6 个核心 middleware：ThreadData、Sandbox、DanglingToolCall、LLMErrorHandling、SandboxAudit、ToolErrorHandling，加上可选的 ViewImage（仅 vision 模型）。**Subagent 不需要 Title / Memory / Summarization / Todo / Subagent / Clarification**——这是设计学的体现，4.5 节展开。

---

## 4.3 一次完整 invoke 的执行流

把 18 个 middleware 全开，画一次 invoke 的执行序列：

```mermaid
sequenceDiagram
    participant U as User
    participant TD as ThreadData
    participant UL as Uploads
    participant SB as Sandbox
    participant DC as DynamicContext
    participant DTC as DanglingTC
    participant LLE as LLMError
    participant SUM as Summarization
    participant TODO as Todo
    participant VI as ViewImage
    participant DTF as DeferredFilter
    participant M as MODEL
    participant CL as Clarification
    participant LD as LoopDetect
    participant SL as SubagentLimit
    participant TI as Title
    participant TU as TokenUsage
    participant MEM as Memory

    U->>TD: invoke
    Note over TD,DC: before_agent (正序)
    TD->>UL: 创建/解析 thread 目录
    UL->>SB: 注入 uploaded_files
    SB->>DC: 获取 sandbox
    DC->>SUM: 注入 system-reminder
    Note over SUM,VI: before_model (正序)
    SUM->>TODO: 触发即压缩
    TODO->>VI: 注入 todo 提醒
    VI->>DTF: 注入图片 base64
    Note over DTF,M: wrap_model_call (栈)
    DTF->>DTC: 过滤 deferred tools
    DTC->>LLE: 修补 dangling tool call
    LLE->>M: 重试/熔断包裹
    M-->>LLE: AIMessage
    LLE-->>DTC: ok
    DTC-->>DTF: ok
    Note over CL,TU: after_model (反序)
    DTF-->>CL: 进入 after_model 链
    CL-->>LD: 不是 ask_clarification
    LD-->>SL: 检测重复
    SL-->>TODO: 截断超量 task
    TODO-->>TI: 检测 todos
    TI-->>TU: 生成标题
    TU-->>SUM: 记账 token
    Note over SB,MEM: after_agent (反序)
    SB-->>MEM: 释放 sandbox
    MEM->>U: 入队记忆 + response
```

**注意三个层次**：

1. `before_agent` / `after_agent`：每次 invoke 各跑一次，分布在最外层。
2. `before_model` / `after_model`：tool call 循环里每轮都跑。
3. `wrap_*`：栈式包裹，在 model/tool 调用瞬间形成洋葱。

`SandboxMiddleware` 是少数同时实现 `before_agent` 和 `after_agent` 的 middleware，因此天然形成 acquire/release 对称。其余 17 个中间件几乎都是单向：要么 inject、要么 observe、要么 transform。

---

## 4.4 逐个拆解：18 个 Middleware 的职责与位置

### [1] ThreadDataMiddleware — 一切的起点

文件：`thread_data_middleware.py:24`
钩子：`before_agent`

为每个线程创建一组隔离目录：`workspace`、`uploads`、`outputs`，并把虚拟路径写入 `state["thread_data"]`。同时把 `run_id` 和 `timestamp` 注入到最后一个 `HumanMessage` 的 `additional_kwargs`，这样下游能识别"这是哪一次 run 发的消息"。

为什么必须最早？后面所有依赖 `thread_data` 的 middleware（Uploads 读 uploads 目录、Sandbox 用 thread_id 调度容器、Memory 落盘到 user 目录）都靠这一步先跑完。

> **如果删掉它**：`SandboxMiddleware.before_agent` 拿不到 `thread_data`，sandbox 落盘路径会回退到全局 cwd，多线程互相覆盖工作区——这是一个非常隐蔽的数据污染 bug。

### [2] UploadsMiddleware — 把"已上传文件"翻译成 prompt

文件：`uploads_middleware.py:66`
钩子：`before_agent`

扫描两类来源：（a）当前 HumanMessage 的 `additional_kwargs.files`，（b）uploads 目录里"先前上传仍可访问"的文件。把它们渲染成 `<uploaded_files>...</uploaded_files>` 块，prepend 到最后一条用户消息内容前。同时为每个文件抽取 outline（基于 `<stem>.md` 的 sibling 文件）作为导航锚点。

放在 ThreadData 之后是必须的——它要读 `_paths.sandbox_uploads_dir(thread_id, user_id)`。

> **如果删掉它**：模型完全感知不到"用户上传了一份 PDF"。哪怕文件物理上在 sandbox 里，agent 也得自己 `ls /mnt/user-data/uploads/` 才能发现，多消耗 1-3 轮工具调用。

### [3] SandboxMiddleware — 唯一对称的 acquire/release

文件：`sandbox/middleware.py:21`
钩子：`before_agent` + `after_agent`

`before_agent` 调 `provider.acquire(thread_id)` 写入 `state["sandbox"]["sandbox_id"]`；`after_agent` 调 `provider.release(sandbox_id)`。lazy_init 模式下，acquire 推迟到首个工具调用（节省冷启动，减少空跑容器），release 不变。

由于 `after_agent` 反序执行，列表第 3 位的 release 比第 14 位的 Memory 后跑——这是合理的：先记完 Memory（用 sandbox 里的最终 state），再释放 sandbox。

> **如果删掉它**：每个 thread 依然能跑（命令直接落到 host），但完全失去隔离——thread A 的 `rm -rf` 会影响 thread B 的工作区，安全模型崩塌。

### [4] DanglingToolCallMiddleware — 修补不一致的历史

文件：`dangling_tool_call_middleware.py:29`
钩子：`wrap_model_call`（注意：不是 `after_model`）

扫描 `request.messages`：如果某个 `AIMessage.tool_calls[i].id` 在后续 messages 里找不到对应的 `ToolMessage`（用户中途打断、cancellation 等），就在那条 AIMessage **紧后面**插入一条占位 ToolMessage（content = `"[Tool call was interrupted and did not return a result.]"`，status=error）。

为什么用 `wrap_model_call` 而不是 `before_model`？源码里写得很直白：`before_model` 配合 `add_messages` reducer 会把补丁 append 到列表尾部，破坏正确的相对顺序——而 OpenAI / Moonshot 等 provider 严格要求 `tool_call → tool_message` 必须紧邻。`wrap_model_call` 可以拿到 `request.messages` 直接构造一份新列表传给 handler。

> **如果删掉它**：用户在 tool 执行中按 ESC，下一轮调 model 时 provider 直接报 `tool_call_ids did not have response messages`，整个 thread 报废。

### [5] LLMErrorHandlingMiddleware — 重试 + 熔断

文件：`llm_error_handling_middleware.py:66`
钩子：`wrap_model_call`

包了一层 `try/except` + 指数退避重试 + Circuit Breaker。429 / 503 / "服务繁忙" / `LD_PRELOAD` 之类的错误识别成可重试，失败次数超阈值则进入 OPEN 状态快速失败。重试事件通过 LangGraph 的 stream writer 发到前端，让用户看到"正在重试 (3/5)"。

放在 DanglingToolCall 之后：先把历史修干净，再重试 model 调用，避免每次重试都暴露同一个不一致状态。

> **如果删掉它**：model 偶发 429 直接抛异常，整个 invoke 失败；高并发场景下用户体验严重下滑。

### [6] GuardrailMiddleware — 工具调用前的授权层

文件：`guardrails/middleware.py`（可选）
钩子：`wrap_tool_call`

通过可插拔的 `GuardrailProvider`（内置 `AllowlistProvider` 零依赖、或 `aport-agent-guardrails` 之类策略引擎、或自研 provider）评估每个工具调用，被拒就返回错误 `ToolMessage`、`fail_closed=true` 时遇到 provider 异常也直接拒绝。

放在 `SandboxAudit` 和 `ToolError` 之前：先做"该不该让你调用"的策略判断，再做"调用了会不会出事"的审计。这样 deny 永远不会触发底层副作用。

> **如果删掉它**：所有工具策略只能靠系统提示词，模型一旦越权调用 `bash rm -rf` 就直接执行，"事前阻止"退化为"事后哭泣"。

### [7] SandboxAuditMiddleware — bash 命令安全审计

文件：`sandbox_audit_middleware.py`
钩子：`wrap_tool_call`

只关心 `bash` 工具。把命令拆成子命令（quote-aware），用一组正则匹配高/中风险特征（fork bomb、`/dev/tcp/`、`LD_PRELOAD`、`base64 -d | sh`、`rm -rf /`、命令替换中跑 `curl|sh`）。匹配高风险命令返回错误 ToolMessage 直接拒绝；中风险（`chmod 777`、`pip install`、`sudo`）只记录审计日志、放行。

为什么放在 ToolErrorHandling **之前**？因为审计是"扣分"，不是 exception；它返回 ToolMessage 而非 throw，因此放在 ToolErrorHandling 内层只有性能差异，没有语义差异。但放在 Guardrail 之后是必要的：Guardrail 决策"能不能"，SandboxAudit 决策"安全不安全"。

> **如果删掉它**：模型生成的 bash 命令完全裸跑——provisioner 模式下因为容器隔离影响有限，local sandbox 下相当于把整台开发机交给 LLM 玩。

### [8] ToolErrorHandlingMiddleware — 把 exception 变 ToolMessage

文件：`tool_error_handling_middleware.py:21`
钩子：`wrap_tool_call`

`try { return handler(request) } except Exception { return ToolMessage(status='error') }`。例外是 `GraphBubbleUp`——LangGraph 的控制流信号（中断/暂停）必须穿透这一层。

最贴近 model 的 `wrap_tool_call` 包裹（在 SandboxAudit 之后），所以**它捕获的是真正进入 tool 执行后抛出的异常**，而不是上层 Guardrail/Audit 的 deny ToolMessage——后者本就是合法返回值。

> **如果删掉它**：MCP server 偶尔 503，整个 thread 直接抛异常退出；模型连"这个工具坏了，换一个"的机会都没有。

### [9] DynamicContextMiddleware — 把动态信息塞进 system-reminder

文件：`dynamic_context_middleware.py:81`
钩子：`before_agent`

把 `<current_date>` 和（可选的）`<memory>...</memory>` 包成 `<system-reminder>` 块，作为一条 `additional_kwargs.dynamic_context_reminder=True` 的 HumanMessage **插入到第一条用户消息前**。第二轮以后会读取消息里的旧日期判断"是否跨夜"，跨夜则在当前 turn 前补一条只含 `<current_date>` 的轻量 reminder。

这个设计的灵魂是 **prefix cache 友好**：system_prompt 永远 100% 静态，动态信息走 HumanMessage 通道。前缀 cache 可以一直命中。

放在 sandbox/uploads 之后、summarization 之前：上传文件信息要先注入到原 HumanMessage（Uploads 改 content），再被 DynamicContext 包一层（用同 ID 替换原消息以保持位置）。

> **如果删掉它**：模型不知道今天几号、不知道用户偏好，回复质量下降；或者把 memory 塞进 system_prompt，导致 cache miss，每轮多花数千 token。

### [10] SummarizationMiddleware — 上下文压缩

文件：`summarization_middleware.py`（继承 `langchain.agents.middleware.SummarizationMiddleware`）
钩子：`before_model`

每次进 model 前检查 token 数，超过阈值就把早期 messages 摘要成一条 summary message 留下来，把 `RemoveMessage(REMOVE_ALL_MESSAGES)` 和保留段一起返给 reducer。DeerFlow 在原版基础上做了三件事：保留最近 N 条 skill 文件读取的 ToolMessage（`_partition_with_skill_rescue`）、保留 dynamic-context reminder（避免日期/memory 被洗掉）、提供 `BeforeSummarizationHook`（被 `memory_flush_hook` 用来在压缩前 flush 一次记忆）。

放在 DynamicContext 之后，是为了：DynamicContext 注入的 reminder 已经在 messages 里了，Summarization 在压缩时能识别并保留它。

> **如果删掉它**：长对话直接撞 model 的 context 上限报 4xx；或者每轮请求都是几十 K 入参，token 账单爆炸。

### [11] TodoMiddleware — Plan 模式的 todo 工具

文件：`todo_middleware.py:58`（继承 LangChain 的 `TodoListMiddleware`）
钩子：`before_model` + `after_model`

`is_plan_mode=True` 时启用，把 `write_todos` 工具注入给 model。DeerFlow 加了两层保险：（a）`before_model` 检测 `state.todos` 不为空但 messages 里看不到 `write_todos` 的痕迹（被 Summarization 洗掉了），就 inject 一条提醒；（b）`after_model` 检测"模型停止 tool call 但 todos 还有未完成项"，inject 完成提醒并跳回 model 节点强制再 reason 一轮。

放在 Summarization 之后：Summarization 可能洗掉 todo 信息，Todo 在洗后立刻补救。

> **如果删掉它**：长任务 plan 模式失去结构化追踪，model 自由发挥导致进度漂移、半途而废。

### [12] TokenUsageMiddleware — 给每条 AIMessage 打"归因标签"

文件：`token_usage_middleware.py`
钩子：`after_model`

把 `usage_metadata` 写入 `additional_kwargs.token_usage_attribution`，并把"这条 model output 隶属于哪个 todo"的归因关系记录下来（基于上一条 `write_todos` 的状态机）。这一步只读不改 messages 内容，只追加 metadata。

放在 Title 之前是为了：Title 也调一次 model（生成标题），但它的 token 消耗用 `tags=["middleware:title"]` 标记走自己的归因。TokenUsage 只关心 lead model 的输出。

> **如果删掉它**：用户在 UI 看不到"这一段花了多少 token"、"这个 todo 用了多少 budget"，运营和成本核算缺数据。

### [13] TitleMiddleware — 首轮生成线程标题

文件：`title_middleware.py:29`
钩子：`after_model`

判断当前是不是"第一次完整对话"（用户消息 1 条 + 助手消息 ≥ 1 条 + state.title 还为空），是的话异步调一次 model 生成 ≤ 6 个字的标题。同步路径走 fallback（截取用户消息前 50 字）。生成失败也走 fallback，绝不影响主流程。

放在 Memory 之前：标题写入 state 后，Memory 在 after_agent 阶段就能拿到完整 state（包括 title）一起入队。

> **如果删掉它**：所有线程都叫 "New Conversation"，UI 列表完全无法区分。

### [14] MemoryMiddleware — 异步入队记忆更新

文件：`memory_middleware.py:28`
钩子：`after_agent`

在 invoke 完全结束后，把 messages 过滤成 user + final AI（去掉中间的 tool 来回），加上 `correction_detected` / `reinforcement_detected` 信号，丢进一个全局的 debounce queue。30 秒内如果没新消息就触发后台 LLM extract，更新 `users/{user_id}/memory.json`。

为什么放 `after_agent` 而不是 `after_model`？因为只有 invoke 真正结束时才有"final AI response"的概念——中间轮的 AI 都是 reasoning，不该入记忆。同时它在 `after_agent` 反序里位置 14（接近末位），意味着比 SandboxRelease 先跑——先把内存里的 sandbox 状态记账了，再释放容器。

`user_id` 必须在主线程同步取得（`get_effective_user_id()`）然后塞进 queue payload 里，因为后台 timer 线程拿不到 contextvar——这是源码里 `# Capture user_id at enqueue time...` 那条注释的来历。

> **如果删掉它**：每次新对话都是冷启动，agent 不记得用户三天前说过"我用 Python 不用 JS"，提问体验严重退化。

### [15] ViewImageMiddleware — 图片注入（仅 vision 模型）

文件：`view_image_middleware.py:19`
钩子：`before_model`

只在 `model.supports_vision=True` 时启用。检测最后一条 AIMessage 是否调用了 `view_image` 工具且所有 tool call 都返回了，是的话把 `state["viewed_images"]` 里的 base64 数据组装成多模态 content blocks（`{type: image_url, image_url: ...}`）作为新 HumanMessage 注入。

放在 Title/Memory 之后、DeferredToolFilter 之前是约定俗成的位置。它本身没硬依赖。

> **如果删掉它**：vision 模型看不到图，agent 只能拿到 `view_image` 返回的"图片元数据"文本——多模态退化为单模态。

### [16] DeferredToolFilterMiddleware — 隐藏 deferred tool schema

文件：`deferred_tool_filter_middleware.py:26`
钩子：`wrap_model_call` + `wrap_tool_call`

`tool_search` 启用时，MCP 工具被注册到 `DeferredToolRegistry`：ToolNode 仍然持有它们的执行入口，但 model 在 `bind_tools` 时不该看到它们的 schema（节省 context token）。这个 middleware 在 `wrap_model_call` 里把 `request.tools` 过滤掉 deferred 部分；同时在 `wrap_tool_call` 里拦截"模型瞎猜出 deferred 工具名"的非法调用，返回错误 ToolMessage 让它先 `tool_search`。

> **如果删掉它**：model 每轮请求都带几百个 MCP 工具的完整 JSON Schema，input token 暴涨；或者工具搜索机制完全失效。

### [17] SubagentLimitMiddleware — 截断超量并行 task

文件：`subagent_limit_middleware.py:25`
钩子：`after_model`

`subagent_enabled=True` 时启用。检查 model 输出里的 `task` tool calls，超过 `max_concurrent`（clamp 到 [2,4]）的部分直接从 `tool_calls` 里删掉，clone 成新的 AIMessage 替换。比"在 prompt 里写 'don't call task more than 3 times'"可靠 100 倍——纯粹的 after-the-fact 截断。

> **如果删掉它**：model 心血来潮 fan-out 20 个并行 subagent，executor 池被打爆、API rate limit 触发、整个 invoke 卡死。

### [18] LoopDetectionMiddleware — 检测重复工具调用循环

文件：`loop_detection_middleware.py`
钩子：`after_model`

把每个 tool call 的 `(name, salient_args)` hash 进一个滑动窗口。同一 hash 出现 ≥ 3 次：在最后一条 AIMessage 的 content 末尾追加"你在重复，请收尾"的警告（注意——不是 inject HumanMessage，那样会破坏 tool_call/tool_message 的紧邻性）。出现 ≥ 5 次：清空 `tool_calls`（同时清 `additional_kwargs.tool_calls` 防止 provider 透传），强制 model 下一轮只能输出文本。

放在 SubagentLimit 之后：先把超量 task 截掉再统计，避免把"截断的那 17 个 task"也计入循环。

> **如果删掉它**：bug 模式触发后 agent 会在 `read_file('/foo')` → 工具失败 → `read_file('/foo')` 这种循环里跑到 LangGraph 的 recursion limit（默认 25）才停，浪费一大笔 token。

### [末] ClarificationMiddleware — 必须最后

文件：`clarification_middleware.py:25`
钩子：`wrap_tool_call`

只关心 `ask_clarification` 工具：拦截、提取问题、格式化、`Command(goto=END)` 中断整个 graph。其它工具调用直接放行。

它必须是 `wrap_tool_call` 类型，并且**必须是列表最后一个**——这样 `wrap_tool_call` 栈式包裹时它在最内层（最后包裹 handler），是真正决定"工具到底要不要执行"的最终守门人。

> **如果删掉它**：model 调 `ask_clarification` 后，tool 真的会执行（返回一个普通文本结果），而不是中断流程让用户回答——交互模型彻底坏掉。

---

## 4.5 顺序的工程含义：为什么乱序 = 灾难

DeerFlow 链条里的硬依赖只有几个，但这些硬依赖背后藏着真实 bug。

```mermaid
graph LR
    TD[ThreadData] -->|提供 thread_data| UL[Uploads]
    TD --> SB[Sandbox]
    UL -->|改最后 HumanMessage| DC[DynamicContext]
    DC -->|加 reminder| SUM[Summarization]
    SUM -->|可能洗掉 todos| TODO[Todo]
    TI[Title] -->|写 state.title| MEM[Memory]
    SL[SubagentLimit] -->|截掉超量| LD[LoopDetect]
    DTC[DanglingTC] -->|修干净| LLE[LLMError]
    LLE -->|实际重试| DTF[DeferredFilter]
    DTF -->|过滤后| MM([model.invoke])
    GR[Guardrail] -->|放行| SA[SandboxAudit]
    SA -->|放行| TE[ToolError]
    TE -->|可能抛| TOOL([handler])
    CL[Clarification] -.最内层.-> TOOL
```

### 反例 1：ThreadData 在 Sandbox 之后

`SandboxMiddleware.before_agent` 会读 `runtime.context.thread_id`——还能跑。但 `LocalSandboxProvider` 调度时如果想要绑定 thread 工作目录就拿不到——会回退到 cwd，多线程相互覆盖。隐蔽到能跑 100 次都不出错，第 101 次数据没了。

### 反例 2：DanglingToolCall 在 Summarization 之后

`Summarization.before_model` 在 token 超阈值时压缩 messages。如果先压缩再补 dangling，被压缩段里的"半截 tool call"会进入 summary 文本里——summary 被认为是合法 HumanMessage，不会被 Dangling 修补。下次再压缩时这段 summary 又被往下传。最终 model 收到的对话历史里有"模型说调了工具但没结果"的 narrative，还是会糊涂。

DeerFlow 把 Dangling 放在 `wrap_model_call`（位置 4），而 Summarization 是 `before_model`（位置 10）——`wrap_model_call` 是栈式包裹，最外层先进入；`before_model` 是正序。所以 **每次进 model 之前，Dangling 都最后一个改 messages**，永远修在已经被 Summarization 处理过的列表上。这是源码注释里"insert at correct positions, not appended to the end"那句话的真实含义。

### 反例 3：Clarification 不在最后

如果 `LoopDetection` 排到 Clarification 后面，那么 `after_model` 反序时 LoopDetection 会先跑——它可能在检测到"重复调用 ask_clarification"时把 `tool_calls` 清空，导致 Clarification 永远拦不到那个 tool call，用户永远收不到澄清问题。

DeerFlow 在 `factory.py:294` 用一段 invariant 检查兜底：

```python
clar_idx = next(i for i, m in enumerate(chain) if isinstance(m, ClarificationMiddleware))
if clar_idx != len(chain) - 1:
    chain.append(chain.pop(clar_idx))
```

> **不变量**：无论用户怎么用 `extra_middleware` / `@Next` / `@Prev` 折腾，Clarification 永远在末位。

### 反例 4：Memory 在 Sandbox release 之后

`after_agent` 反序时 Sandbox release 在位置 3、Memory 在位置 14——意味着反序里 **Memory 先跑、Sandbox 后跑**。这是对的：Memory 入队需要的是"完整 state 的快照"（包含 title、artifacts、todos），还需要 sandbox 还活着以供后续异步任务读取——如果先 release 了 sandbox，30 秒后 timer 触发的 LLM extract 一旦还想 lookup sandbox 状态就空了。

---

## 4.6 Subagent 为什么只用 6 个 middleware？

`build_subagent_runtime_middlewares`（`tool_error_handling_middleware.py:139`）只装：

1. ThreadData — 共用 thread 目录
2. Sandbox — 共用 sandbox（acquire/release 同一个）
3. DanglingToolCall — subagent 也会被打断
4. LLMErrorHandling — 同样要重试 + 熔断
5. SandboxAudit — 同样要审计 bash
6. ToolErrorHandling — 同样要兜底
7. ViewImage — 仅当 subagent 也用 vision 模型时

主 agent 才需要的部分被刻意排除：

| 排除项 | 原因 |
|--------|------|
| **Title** | subagent 没有"线程"概念，是父 thread 的子任务，标题归父 |
| **Memory** | subagent 的对话不是用户记忆——只是任务执行细节，不应入库 |
| **Summarization** | subagent 任务粒度小（≤15 分钟），通常打不到 token 上限 |
| **Todo** | 父 agent 持有 plan，subagent 只执行单个分包 |
| **SubagentLimit** | subagent 不能再 spawn subagent（没有 `task` 工具） |
| **LoopDetection** | 父 agent 已经做过；subagent 时间短，极少进入无限循环 |
| **Clarification** | subagent 不能问用户——它是后台执行的 |
| **DynamicContext / Uploads** | 系统提示词由父 agent 直接通过 prompt 参数传入；上传文件信息也已注入 |

**设计学**：middleware 是"角色赋予"。给 subagent 装上 Title 的瞬间，它就被语义上提升成"用户能感知的会话"。砍掉这 12 个 middleware，subagent 就守住了"沉默工人"的角色边界。

---

## 4.7 拓展接口：如何安全注入自定义 middleware

### 接入点 1：`extra_middleware` 参数

`create_deerflow_agent` 接受 `extra_middleware: list[AgentMiddleware]`。这些 middleware 通过 `factory.py:306` 的 `_insert_extra` 算法插入到链里：

- 没有 anchor 的 → 全部塞到 ClarificationMiddleware **之前**（位置 N-1）
- 用 `@Next(SomeMiddleware)` 装饰 → 插入到 SomeMiddleware **之后**
- 用 `@Prev(SomeMiddleware)` 装饰 → 插入到 SomeMiddleware **之前**
- 同一 anchor 不允许两个 next，也不允许 next + prev 冲突
- 解析失败（anchor 不存在 / 循环依赖）→ 抛 ValueError

最后一段 invariant 兜底确保 Clarification 永远在末位。

### 接入点 2：`RuntimeFeatures` 替换内置实现

`RuntimeFeatures` 的每个字段（`sandbox`、`auto_title`、`memory`、`summarization`、`vision`、`subagent`、`loop_detection`、`guardrail`）支持三种值：

- `False` → 跳过
- `True` → 用内置默认实现（部分字段不允许，必须传实例）
- `AgentMiddleware` 实例 → 用你的实现替换内置

例如要替换 Title 实现：

```python
features = RuntimeFeatures(auto_title=MyCustomTitleMiddleware())
agent = create_deerflow_agent(model=m, tools=ts, features=features)
```

替换不会改变位置——你的 MyCustomTitle 还是占位置 8。

### 接入点 3：Full Takeover

如果你不想要任何自动装配，直接传 `middleware=[...]`，DeerFlow 一字不改地用你的链。但代价是：你必须自己保证 ThreadData → Sandbox 顺序、Clarification 末位、所有 hard invariant。

---

## 4.8 设计学总结：三个隐含原则

### 原则 1：单一职责到偏执

18 个 middleware，没有一个是"几件事一起做"的混合体。Title 不管 Memory，Memory 不管 Token，Token 不管归因到 Todo 之外的任何东西。每个文件 100-400 行，docstring 里只说一件事。

代价是有些功能被人为切成两份（DanglingToolCall 和 ToolErrorHandling 都管异常工具消息，但前者管 history 修补、后者管 runtime 兜底）。收益是：每个 middleware 可以独立测试、独立替换、独立删除——架构韧性远高于"一个大 reducer"。

### 原则 2：Hook 类型即语义层级

| Hook | 语义 |
|------|------|
| `before_agent` / `after_agent` | "进入会话"、"离开会话" — 资源申领与归还 |
| `before_model` / `after_model` | "model 看到什么"、"model 说了什么" — 内容塑形 |
| `wrap_model_call` | "model 怎么被调用" — 重试/容错/请求改写 |
| `wrap_tool_call` | "tool 怎么被调用" — 授权/审计/拦截 |

DeerFlow 的 18 个 middleware 在这四个语义层级上分布得非常均匀：4 个 `before_agent`、3 个 `before_model`、6 个 `after_model`、2 个 `after_agent`、3 个 `wrap_tool_call`、3 个 `wrap_model_call`（DeferredFilter 占两个）。这种分布说明：每个语义层级都有真实需求，没有哪个层级被滥用。

### 原则 3：时序就是数据契约

middleware 之间通过 state 通信，但 state 在哪一刻处于什么状态，**由顺序决定**。这意味着：

- ThreadData 写 `thread_data` → Uploads 读它
- Title 写 `title` → Memory 读它
- DynamicContext 写 reminder → Summarization 必须保留它
- DanglingToolCall 修 messages → 紧接着 LLMErrorHandling 才能正确重试

把这层契约写进单元测试很难（每个 middleware 单独 mock 太弱、整链集成又太重）。DeerFlow 选择的是：**用注释和 docstring 把约束讲透，用 `_build_middlewares` 的注释块逐行说明每个位置的理由，再用 `factory.py` 的 invariant 兜底关键不变量**。

> "不要让顺序变成隐式知识。把它写在代码里，写在注释里，写在文档里。一个 middleware 的位置就是它的 API。"

这就是 DeerFlow middleware 链最深的工程学：**顺序优先于实现**。一个 middleware 的功能再强，放错位置就是一个看似工作但偶发崩溃的定时炸弹。
