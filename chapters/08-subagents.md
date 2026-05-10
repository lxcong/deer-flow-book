# 第 8 章 Subagent 执行引擎：隔离事件循环与 Task 工具

## 8.1 Subagent 是什么、不是什么

在 DeerFlow 中，**Subagent 是 lead agent 在同一个 thread 内向自己派生的子任务执行单元**。它共享父 agent 的 sandbox、thread_data、artifacts、user_id 与 trace 上下文，但拥有完全独立的 messages 历史和独立的工具子集。

理解这一点的关键在于区分三种"独立":

- **不是新开 thread**：所有 subagent 仍归属于发起调用的那个 `thread_id`，写入的文件落在同一个 `/mnt/user-data/workspace`，写出的 artifacts 计入同一个对话。
- **不是新开 LangGraph run**：subagent 不走 `RunManager` / `StreamBridge`，不在 LangGraph 的 checkpoint 体系里登记。
- **是消息隔离 + 工具隔离的子调用**：父 agent 的 messages 看不到 subagent 内部的 tool call 和 reasoning，subagent 的 messages 也看不到父 agent 的历史 — 它只看到一条 `HumanMessage(content=task)`。

这是一种典型的"上下文窗口隔离"工程模式：当一个子任务可能产生大量噪声（例如 grep 几千行日志、跑测试输出几百行 stack trace），把它隔离到 subagent 里执行，最终只把摘要回传给父 agent，主对话窗口因此保持干净。

源码入口在 `backend/packages/harness/deerflow/subagents/__init__.py`：模块对外暴露 `SubagentExecutor`、`SubagentResult`、`get_subagent_config` 等三个核心 API。Lead agent 永远不直接构造 `SubagentExecutor`，它通过 `task` 工具触发；这是本章的第二个主题。

## 8.2 task 工具与 LLM 体验

DeerFlow 的 `task` 工具有过一次重要的设计迁移，记录在 `backend/docs/task_tool_improvements.md`。理解这次迁移，是理解整个 subagent 系统工程目标的关键。

**旧设计**：`task(...)` 立即返回 `task_id`，LLM 必须周期性地调用 `task_status(task_id)` 来轮询完成状态。看上去这是一个标准的"异步 API"，但站在 LLM agent 的视角，它有一个致命问题 —— **每一次 tool call 都意味着一次完整的 LLM 调用**。轮询 30 次就是 30 次 LLM 推理、30 次 token 消耗、30 次延迟叠加。这些调用里 99% 的内容是"还没好，再等等"，纯粹的资源浪费。

**新设计**：`task(...)` 在 backend 内部完成轮询，**tool call 阻塞直到 subagent 完成或超时**，结果一次性返回。LLM 一共只需要一次 tool call、一次 LLM 推理读结果。

迁移后的代码在 `backend/packages/harness/deerflow/tools/builtins/task_tool.py:179-264`：

```python
task_id = executor.execute_async(prompt, task_id=tool_call_id)
# Poll for task completion in backend (removes need for LLM to poll)
while True:
    result = get_background_task_result(task_id)
    if result.status == SubagentStatus.COMPLETED:
        ...
        return f"Task Succeeded. Result: {result.result}"
    await asyncio.sleep(5)
```

这个改造的工程哲学非常 LLM-friendly：**tool call 提供同步外观，掩盖异步执行细节**。对 LLM 而言，task 看起来像一个普通的"会跑很久的函数"；对后端而言，它仍是 thread pool + future 的真正异步执行。两边各取所需。

```mermaid
sequenceDiagram
    participant LLM as Lead Agent (LLM)
    participant Tool as task_tool
    participant Exec as SubagentExecutor
    participant Loop as Isolated Event Loop
    participant SubAg as Subagent (LLM)

    LLM->>Tool: tool_call("task", subagent_type, prompt)
    Tool->>Exec: execute_async(prompt, task_id)
    Exec->>Loop: submit coroutine via run_coroutine_threadsafe
    Loop->>SubAg: agent.astream(state)
    Note over Tool: backend polling loop<br/>(asyncio.sleep 5s)
    loop every 5s
        Tool->>Exec: get_background_task_result(task_id)
        Exec-->>Tool: status=RUNNING, ai_messages=[...]
        Tool-->>LLM: stream_writer({"type": "task_running", ...})
    end
    SubAg-->>Loop: final AIMessage
    Loop->>Exec: SubagentResult(status=COMPLETED, result=...)
    Tool->>Exec: get_background_task_result(task_id)
    Exec-->>Tool: status=COMPLETED
    Tool-->>LLM: ToolMessage("Task Succeeded. Result: ...")
```

注意一个细节：尽管 LLM 只看到一次同步的 tool call，期间 `task_tool` 仍然通过 `get_stream_writer()` 把 `task_started` / `task_running` / `task_completed` 事件实时推到前端 SSE 流。前端用户能看到 subagent 的实时进度，LLM 看到的是干净的最终结果——两个视角都被照顾到了。

## 8.3 执行引擎架构

`SubagentExecutor` 定义在 `backend/packages/harness/deerflow/subagents/executor.py:221-717`。它管理三类资源：

- **状态机**：`SubagentStatus` 枚举有 `PENDING / RUNNING / COMPLETED / FAILED / CANCELLED / TIMED_OUT` 六种状态（`executor.py:39-47`）。
- **结果容器**：`SubagentResult` dataclass 持有 `task_id`、`trace_id`、`status`、`result`、`ai_messages`、`cancel_event`（`executor.py:50-78`）。
- **后台任务表**：`_background_tasks: dict[str, SubagentResult]` + `_background_tasks_lock`，是 backend polling 能查到结果的全局存储（`executor.py:82-83`）。

最值得讨论的是**事件循环管理**。`execute_async` 在 `_scheduler_pool`（3 个 worker 的线程池）上调度任务（`executor.py:86, 716`），但真正跑 `agent.astream(...)` 的协程并不在那个 worker 线程里跑——它被 submit 到了一个**专门的、长生命周期的、独立线程内运行的事件循环**。

为什么要这么做？来看 `_get_isolated_subagent_loop` 的注释（`executor.py:88-94`）：

> Persistent event loop for isolated subagent executions triggered from an already-running parent loop. Reusing one long-lived loop avoids creating a fresh loop per execution and then closing async resources bound to it.

这背后有两个非常具体的工程困难：

1. **嵌套 asyncio.run 会爆炸**：父 agent 本身已经在 LangGraph 的事件循环里跑，subagent 又要跑 `asyncio.astream(...)`。如果直接在父 loop 里 `await`，那么 `task_tool` 的 polling 循环会和 subagent 的执行抢同一个 loop，互相阻塞——polling sleep 期间 subagent 跑得慢，subagent IO 期间 polling 又在 sleep。更糟糕的是，多个并发 `task` 调用全部挤在同一个 loop 上，调度公平性消失。
2. **共享 async 资源不能跟着 loop 死**：httpx client、MCP client 这些资源是绑定到 loop 的。如果每次 subagent 调用都 `asyncio.new_event_loop()` 然后用完关掉，loop 关闭时会同时关闭所有绑定的 async 客户端，下一次执行又得重建。**复用一个长生命周期 loop**避免了这个问题。

实现见 `executor.py:97-188`：

- `_run_isolated_subagent_loop`：在 daemon 线程里 `loop.run_forever()`。
- `_get_isolated_subagent_loop`：懒启动 + 健康检查（线程活着、loop 没关闭、还在 running）。
- `_submit_to_isolated_loop_in_context`：用 `asyncio.run_coroutine_threadsafe` 把协程从外部线程注入到这个 loop。

最后一个关键细节是**contextvars 跨线程传递**：

```python
parent_context = copy_context()
future = _submit_to_isolated_loop_in_context(
    parent_context,
    lambda: self._aexecute(task, result_holder),
)
```

`copy_context()` 把当前线程的全部 ContextVar（logging trace_id、`user_context.user_id`、`app_config` 等）打包，然后通过 `context.run(...)` 在隔离 loop 里恢复。没有这一步，subagent 线程的日志会丢失 trace_id、memory 系统会查不到 user_id、配置缓存会读到错误的 app_config。这是嵌套 agent 的常见坑，这里被显式封堵了。

## 8.4 SubagentConfig 与注册中心

`SubagentConfig`（`subagents/config.py:10-35`）是描述一个 subagent 类型的不可变 dataclass：

| 字段 | 含义 |
| --- | --- |
| `name` | 唯一标识（`"general-purpose"` / `"bash"` / 自定义） |
| `description` | 给 lead LLM 看的"什么时候该委托给我" |
| `system_prompt` | subagent 自己的 system prompt |
| `tools` | 工具白名单，`None` 表示继承父 agent 全部工具 |
| `disallowed_tools` | 工具黑名单，默认包含 `["task"]` 防递归嵌套 |
| `skills` | skill 白名单，`None` 表示继承所有启用的 skills，`[]` 表示不加载 |
| `model` | 模型名，`"inherit"` 表示用父 agent 的模型 |
| `max_turns` | LangGraph `recursion_limit` |
| `timeout_seconds` | 整体执行超时（默认 900s = 15 分钟） |

注册查找逻辑在 `subagents/registry.py:50-116`，遵循三层覆盖：

1. **内置查找**：`BUILTIN_SUBAGENTS.get(name)` — 命中 `general-purpose` / `bash`。
2. **回退到 custom_agents**：从 `config.yaml` 的 `subagents.custom_agents` 段构造 `SubagentConfig`。
3. **应用 per-agent 覆盖**：`config.yaml` 的 `subagents.agents.<name>` 可以单独 override `timeout_seconds` / `max_turns` / `model` / `skills`。

注意 registry 对**全局默认值**和**自定义 agent**的处理边界：全局 `subagents.timeout_seconds` 只对内置 agent 生效，custom_agents 自己声明的 timeout 不受全局覆盖污染。这个设计避免了"我给某个自定义 agent 配了 1200s，结果被全局默认 900s 偷偷盖掉"的迷惑现象（见 `registry.py:77-99` 的 `is_builtin` 判断）。

## 8.5 内置 subagents

DeerFlow 出厂只内置两个 subagent，它们体现了两种典型的隔离动机：

**bash agent**（`subagents/builtins/bash_agent.py`）：
- `tools=["bash", "ls", "read_file", "write_file", "str_replace"]` — 只允许 sandbox 工具。
- 极简 system prompt，专注"执行命令、清晰汇报"。
- `disallowed_tools=["task", "ask_clarification", "present_files"]`。

bash agent 解决"verbose 命令输出污染主上下文"的问题。一段 `npm test` 输出几千行日志，让 lead agent 直接看会爆 context；委托给 bash agent，最后只回传"测试通过/失败 + 关键错误"摘要。

**general-purpose agent**（`subagents/builtins/general_purpose.py`）：
- `tools=None` — 继承父 agent 全部工具。
- system prompt 强调"自主完成、不要追问、返回清晰摘要"。
- `max_turns=100`（比 bash 的 60 更多，因为研究类任务步数多）。

general-purpose 是 Explore / 研究 / 多步混合任务的默认选择，类似"开一个新的 LLM 会话单独跑这件事，跑完只把结论给我"。

注意两个 builtin 都禁用了 `task` 自己 — 这是**防止递归嵌套**：subagent 不能再 spawn subagent。如果允许，三层嵌套就能爆掉 thread pool；这个限制在 `task_tool.py:154-158` 也通过 `subagent_enabled=False` 在工具层强制了一次。

## 8.6 subagent 自己也是 LangChain agent

这是一个关键认知：**subagent 不是某种特殊的执行原语，它就是一个用 `create_agent` 构造的、和 lead agent 同源的 LangGraph agent**。看 `executor.py:274-292`：

```python
def _create_agent(self, tools: list[BaseTool] | None = None):
    app_config = self.app_config or get_app_config()
    model = create_chat_model(name=self.model_name, ..., app_config=app_config)
    middlewares = build_subagent_runtime_middlewares(
        app_config=app_config, model_name=self.model_name, lazy_init=True,
    )
    return create_agent(
        model=model,
        tools=tools if tools is not None else self.tools,
        middleware=middlewares,
        system_prompt=self.config.system_prompt,
        state_schema=ThreadState,
    )
```

它用同一个 `create_agent` 工厂、同一个 `ThreadState` schema、同一个 model factory。差别只在两处：

1. **system_prompt 完全替换**：用 `SubagentConfig.system_prompt`，而不是 lead agent 那个长 prompt 模板。
2. **middleware 链精简**：`build_subagent_runtime_middlewares` 返回的链比 lead agent 少很多——没有 `MemoryMiddleware`、没有 `TitleMiddleware`、没有 `ClarificationMiddleware`、没有 `SubagentLimitMiddleware`（subagent 自己不能再 spawn subagent，没必要限并发）。第 4 章已经详述过这条精简后的中间件链。

被保留的是 sandbox 相关、tool error handling、summarization 等"执行必需"的中间件。这种"父子同构、链路精简"的设计让 subagent 复用了大量代码，又避免了无意义的开销。

`_build_initial_state`（`executor.py:356-386`）负责把父 agent 的 `sandbox_state`、`thread_data` 透传到子 agent 的 state，并把 skills 内容作为 SystemMessage 注入到 messages 头部、然后追加 `HumanMessage(content=task)` —— 这是 subagent 看到的全部历史。

## 8.7 SubagentLimitMiddleware：并发上限的硬编码

LLM 偶尔会一次性发出 5 个、10 个并发的 `task` 调用。每个 task 是一次完整的 agent 执行，10 个并发意味着 10 倍的 token 消耗、10 倍的 sandbox 操作压力，还可能撑爆隔离 loop 的调度。

`SubagentLimitMiddleware`（`agents/middlewares/subagent_limit_middleware.py`）在 `after_model` 钩子里强制约束：

```python
task_indices = [i for i, tc in enumerate(tool_calls) if tc.get("name") == "task"]
if len(task_indices) <= self.max_concurrent:
    return None
indices_to_drop = set(task_indices[self.max_concurrent:])
truncated_tool_calls = [tc for i, tc in enumerate(tool_calls) if i not in indices_to_drop]
```

策略很暴力但有效：**保留前 N 个 task 调用，直接丢弃多余的**。`MAX_CONCURRENT_SUBAGENTS = 3`（`executor.py:720`），可在 `[2, 4]` 范围内 clamp。

为什么用截断而不是排队？因为 LangGraph agent 的 tool 调用是 step-level 并行的——一旦 AIMessage 包含 N 个 tool_calls，框架会 `asyncio.gather` 全部跑完才回到 model。如果不截断，这 N 个全部塞到隔离 loop 里同时跑，会瞬间把 thread pool 资源吃光。截断后多余调用直接消失，模型在下一轮看到 ToolMessage 反馈时会自动决定"那批没跑的我要不要重发"——这比排队简单且失败更显式。

## 8.8 取消、超时、错误处理

subagent 是后台线程上跑的协程，**Python 不能强制 kill 一个正在执行的线程**。所以取消必须是协作式的。

**协作式取消**通过 `cancel_event: threading.Event` 实现。父侧调用 `request_cancel_background_task(task_id)`（`executor.py:723-738`）会 set 这个 event；subagent 协程在 `agent.astream` 的每次 chunk 边界检查它（`executor.py:436-458`）：

```python
async for chunk in agent.astream(state, ...):
    if result.cancel_event.is_set():
        result.status = SubagentStatus.CANCELLED
        result.error = "Cancelled by user"
        return result
```

这意味着取消的粒度是"下一次 chunk 边界"，正在跑的一次 LLM 调用或一次 tool call 不会被打断——但任何 chunk 之间都会响应。task_tool 在 `asyncio.CancelledError` 时会先 `request_cancel_background_task`，再调度一个 deferred cleanup 协程在终态时清理 `_background_tasks` 表（`task_tool.py:265-301`），优雅处理"用户中途按下停止"的场景。

**超时**通过 `Future.result(timeout=...)` 实现（`executor.py:692`）：scheduler 线程在 isolated loop 上 submit 协程后等结果，超时直接 `FuturesTimeoutError`。捕获后把 status 设为 `TIMED_OUT`、set cancel_event、调用 `future.cancel()`（`executor.py:699-708`）。这是个"双保险"：cancel_event 让协程自己优雅退出，future.cancel() 阻止还未开始执行的部分。

**异常处理**走 try/except：任何执行期异常被捕获后转成 `SubagentStatus.FAILED` + `error=str(e)`，再由 task_tool 转成 ToolMessage `f"Task failed. Error: {result.error}"` 回给 lead agent。lead agent 看到的是一条结构化的 ToolMessage，可以决定重试、换工具或汇报给用户——异常**永远不会**冒泡到主对话循环。

## 8.9 结果回写：两个视角

subagent 完成后，会发生一次有趣的"视角转换"：

**Subagent 视角**：自己跑出了一个完整的 LangGraph 对话——一连串 AIMessage（含 tool_calls）和 ToolMessage 交错。`_aexecute` 在 streaming 过程中把每条新的 AIMessage `model_dump()` 后追加到 `result.ai_messages`（`executor.py:467-481`），最终 `result.result` 是最后一条 AIMessage 的纯文本提取。

**Lead agent 视角**：只看到一条 ToolMessage：

```
"Task Succeeded. Result: <subagent 的最终回复文本>"
```

中间几轮 reasoning、几次 grep、几次 bash —— 全部隐藏。这正是"subagent 上下文隔离"的核心价值：**详细过程可以在前端 UI 展示**（通过 `task_running` 流事件实时推送 `result.ai_messages`），**但不进入 lead agent 的 message history**，主对话窗口因此保持精简。

`task_tool.py:212-225` 是这个分发的源头：每次 polling 发现 `ai_messages` 长度增长，就用 `stream_writer` 给前端 push 一条 `task_running` 事件携带新增的那条 message；最终 ToolMessage 只携带 `result.result` 一字符串。

## 8.10 工程启示

把第 8 章浓缩成几条工程经验：

1. **task = function call but async**。给 LLM 提供"看起来同步"的工具外观，把所有异步细节藏到 backend；这是减少 LLM 推理次数最直接的手段，每减一次 polling 就是省一次完整的模型调用。
2. **隔离事件循环是嵌套 agent 的现实方案**。父 loop 里直接跑子 agent 会引发资源争抢；每次新建 loop 又会让共享 async 客户端反复重连。**长生命周期独立 loop + run_coroutine_threadsafe + copy_context** 是经过实战检验的中间方案，建议任何需要嵌套 agent 的系统都参考。
3. **协作式取消优于强制中断**。Python 没有线程级强制取消，但 LangGraph stream 天然提供 chunk 级 yield 点，把 `threading.Event` 检查塞在 yield 之间就能做到几秒级响应的取消。
4. **同一套 create_agent 复用是最大化代码复用的捷径**。subagent 不应该是"另一个执行引擎"，它就是"system_prompt 不一样、middleware 链精简的同型 agent"。这让 subagent 自动继承所有 lead agent 已经修好的 bug 和优化。
5. **截断 > 排队**。当 LLM 行为偏离预期（一次发 10 个并发 task），直接截断是最稳的兜底；让 LLM 自己在下一轮看到现实后调整，比 backend 默默排队更透明。
6. **LLM 体验改进点 = 减少 tool call 次数 = 减少 token**。`task_tool_improvements.md` 这次重构是整本书里 LLM-friendly 工程改造最典型的案例：几行代码的 backend polling 逻辑，每个 task 调用省下数十次 LLM 推理。**记住：tool call 不是免费的，每一次都对应 N 次 LLM 推理**。

下一章我们会回到工具系统，看 sandbox 是如何把 bash / read_file / write_file 这些"看起来普通"的工具变成 thread-isolated、user-isolated、可审计、可虚拟化的隔离执行环境。
