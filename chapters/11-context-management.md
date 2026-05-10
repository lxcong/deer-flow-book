# 第 11 章　Summarization、长期记忆与 Loop Detection

> **核心源码锚点**
> - `backend/docs/summarization.md`（机制总述）
> - `backend/packages/harness/deerflow/agents/middlewares/summarization_middleware.py:98`（`DeerFlowSummarizationMiddleware`）
> - `backend/packages/harness/deerflow/config/summarization_config.py:21`（`SummarizationConfig`）
> - `backend/packages/harness/deerflow/agents/memory/summarization_hook.py:11`（`memory_flush_hook`）
> - `backend/packages/harness/deerflow/agents/middlewares/memory_middleware.py:28`（`MemoryMiddleware`）
> - `backend/packages/harness/deerflow/agents/memory/queue.py:28`（`MemoryUpdateQueue`）
> - `backend/packages/harness/deerflow/agents/memory/updater.py:276`（`MemoryUpdater`）
> - `backend/packages/harness/deerflow/agents/memory/prompt.py:201`（`format_memory_for_injection`）
> - `backend/packages/harness/deerflow/agents/middlewares/loop_detection_middleware.py:144`（`LoopDetectionMiddleware`）

把一个会调用工具的语言模型放进生产环境，三件事会立刻浮出水面：上下文越积越长直到撞穿 context window；用户跨会话回来时它什么都不记得；以及——最危险的一种失败模式——它会卡在某个工具上反复重复，直到 LangGraph 的 `recursion_limit` 把它救出来。DeerFlow 把这三类问题抽象成三层独立的防线：

1. **Summarization**——压缩已经积累的历史，把"当前对话"控制在窗口内；
2. **Memory**——把跨会话有价值的事实外部化成 JSON，下次进来再注回 system prompt；
3. **Loop Detection**——当模型自己也救不了自己时，强制截断 tool_calls 让对话收敛。

它们不是相互替代的方案，而是处理不同时间尺度问题的协同机制。本章按时间轴拆开来讲。

```
                       ┌──────────────────────────────────────────────┐
单次调用前 (before_model)|                                              |
        ↓              | SummarizationMiddleware  (压缩历史)           |
单次调用                | LoopDetectionMiddleware  (after_model 监控)   |
        ↓              | MemoryMiddleware        (after_agent 入队)    |
执行结束 (after_agent) → | MemoryUpdater  (后台 N 秒后真正写盘)            |
        ↓              | 下次进来：DynamicContext 注入 memory.json       |
跨会话                  └──────────────────────────────────────────────┘
```

---

## 11.1 Summarization：把已经发生的对话压缩进窗口

最朴素的做法是"超过 X tokens 就把前面 N 条删掉"。这个做法在工具型 agent 里会立刻翻车，原因有三个：第一，AIMessage 的 `tool_calls` 和后续 ToolMessage 是配对的，OpenAI/Moonshot 等厂商在 strict 模式下会校验 `tool_call_id` 必须有对应 ToolMessage 否则直接 400；第二，agent 刚刚加载进来的 skill 文件如果被截断，它在压缩之后立刻就忘记自己应该怎么做；第三，时间维度的"摘要"如果只是粗粒度删除，会让模型既看不到上下文又意识不到上下文已被截断，从而做出基于半截记忆的错误推理。

DeerFlow 在 LangChain 的 `SummarizationMiddleware` 之上做了三件事——配对完整性、Skill Rescue、before_summarization hook——封装在 `DeerFlowSummarizationMiddleware`（`summarization_middleware.py:98`）中。

### 11.1.1 触发条件：tokens / messages / fraction 三选一

`ContextSize` 是一个 `(type, value)` 二元组：

```python
# config/summarization_config.py:7
ContextSizeType = Literal["fraction", "tokens", "messages"]

class ContextSize(BaseModel):
    type: ContextSizeType
    value: int | float
```

`trigger` 字段允许传**单个** `ContextSize` 或者**一个列表**（`config/summarization_config.py:32`），列表语义是 OR——任一 trigger 命中就触发：

```yaml
summarization:
  trigger:
    - type: tokens
      value: 4000
    - type: messages
      value: 50
```

为什么要 OR 而不是 AND？因为不同对话形态吃不同 trigger：长文本回答容易先撞 token 上限，多轮短问答容易先撞 message 上限，多模型部署里则希望按"模型最大输入的 80%"自动 scale（`fraction` 类型）。任一命中就压缩，是最不容易"漏触发"的策略。

`keep` 描述压缩后保留尾部多少：可以按消息数（默认 20）也可以按 token 数或 fraction（`config/summarization_config.py:39`）。`trim_tokens_to_summarize`（默认 4000）控制送给摘要模型本身的输入上限——这个值容易被忽略，但它直接决定摘要 LLM 的成本。

**反例**：如果只配 `messages` 触发器、不配 `tokens` 触发器，遇到一次特别长的工具结果（比如 `read_file` 读了 5000 行）会出现"才 6 条消息但已经 30k tokens"，等 50 条消息时早就撞窗口了。

### 11.1.2 AI/Tool 配对完整性

`_partition_messages` 选好 cutoff 之后，DeerFlow 通过 LangChain 父类的实现保证：如果 cutoff 落在了一个 AIMessage(tool_calls=...) 与它对应的 ToolMessage 之间，cutoff 会自动后退到这一组的边界。压缩集和保留集都是"完整的工具调用单元"，不会出现 ToolMessage 被切到对侧的情形。

`DeerFlowSummarizationMiddleware._partition_with_skill_rescue`（`summarization_middleware.py:203`）在父类基础上做了一件复杂的事：当一个 AIMessage 的 `tool_calls` 中**部分**是 skill 读取、**部分**不是，它会把 AIMessage **克隆成两份**，一份只携带 skill 相关的 `tool_calls`（去 rescue 集），另一份只携带剩余的 `tool_calls`（继续被压缩）。这是通过 `clone_ai_message_with_tool_calls` 实现的（`summarization_middleware.py:84`）。

如果不做这个拆分，要么 skill 被错误压缩，要么所有同 AIMessage 的非 skill tool 调用也跟着被 rescue（污染保留集）。

### 11.1.3 Skill Rescue：识别"信息载荷"而非"消息"

朴素的截断把所有消息看作等价单位。但在 DeerFlow 里，**刚刚 `read_file('/mnt/skills/foo/SKILL.md')` 进来的内容**和**两轮前的一条客套话**完全不是一个量级的信息密度——前者是 agent 接下来怎么干活的指令书，丢了等于变残废；后者丢了无所谓。

Skill Rescue 的判定逻辑（`summarization_middleware.py:341`）：

```python
def _is_skill_tool_call(self, tool_call, skills_root) -> bool:
    name = tool_call.get("name") or ""
    if name not in self._skill_file_read_tool_names:   # read_file/read/view/cat
        return False
    path = _tool_call_path(tool_call)
    if not path:
        return False
    normalized_root = skills_root.rstrip("/")
    return path == normalized_root or path.startswith(normalized_root + "/")
```

两个条件同时满足才算 skill：（1）工具名在白名单（默认 `["read_file", "read", "view", "cat"]`）；（2）目标路径在 `skills.container_path` 之下（默认 `/mnt/skills`）。两个条件缺一不可——光看工具名会把所有 `read_file` 误鉴定为 skill；光看路径又会把 `bash cat /mnt/skills/...` 漏掉（因为 bash 调用不在白名单里）。

挑选保留哪些 skill bundle 时三条预算（`summarization_middleware.py:313`）按"由新到旧"贪心：

- `preserve_recent_skill_count`（默认 5）：最多保留几个 skill 的最近一次读取；
- `preserve_recent_skill_tokens`（默认 25_000）：所有 rescue 内容的总 token 预算；
- `preserve_recent_skill_tokens_per_skill`（默认 5_000）：单个 skill 一次读取的上限——比这大就不 rescue（这种通常是误命中或异常长的文档，应该让摘要去处理）。

按 `skill_key`（即排序后的路径列表）去重，意味着同一个 skill 反复被读，rescue 只保留**最新一次**。

**反例**：不做 rescue，agent 在 50 轮对话之后，刚加载的 skill 指令被压成"用户加载了某个工具的说明书"这一句话——它彻底失去执行该工具的能力。

### 11.1.4 before_summarization hook 与 memory_flush_hook

`DeerFlowSummarizationMiddleware` 在压缩前会触发 `_fire_hooks`（`summarization_middleware.py:352`），向所有已注册的 `BeforeSummarizationHook` 派发一个 `SummarizationEvent`，事件里包含**即将被压掉**的消息和**保留**的消息。

唯一一个内置 hook 是 `memory_flush_hook`（`memory/summarization_hook.py:11`）：

```python
def memory_flush_hook(event: SummarizationEvent) -> None:
    if not get_memory_config().enabled or not event.thread_id:
        return
    filtered_messages = filter_messages_for_memory(list(event.messages_to_summarize))
    user_messages = [m for m in filtered_messages if getattr(m, "type", None) == "human"]
    assistant_messages = [m for m in filtered_messages if getattr(m, "type", None) == "ai"]
    if not user_messages or not assistant_messages:
        return
    correction_detected = detect_correction(filtered_messages)
    reinforcement_detected = not correction_detected and detect_reinforcement(filtered_messages)
    queue = get_memory_queue()
    queue.add_nowait(...)
```

它的核心意图：**这批消息马上就要被压成一段摘要文本，从结构化数据角度它们就要永久消失了，最后一次机会把里面的事实/纠正/确认提取到长期记忆里**。注意这里调用的是 `add_nowait` 而不是 `add`——压缩是 once-only 事件，不应该再 debounce 30 秒等下一次机会。

这是典型的"两层防线协同"：summarization 之后这部分历史在结构化形态下永远没了，但里面承载的"用户偏好" / "项目约束" / "纠正信息"已经被 memory 收编。

---

## 11.2 Long-term Memory：跨会话的事实外部化

Summarization 解决的是**单次会话内**的窗口问题——它的输出依然是消息历史的一部分。Memory 解决的是另一个量级的问题：用户昨天说"我用 PostgreSQL 16，不要再给我 MySQL 语法"，今天进来开个新 thread，这条偏好怎么自动还原？

DeerFlow 的答案是**外部化到磁盘**：每个用户/agent 维度一个 JSON 文件，每次对话开始把它注回 system prompt。

### 11.2.1 三段式数据结构：User / History / Facts

`create_empty_memory()`（`memory/storage.py:24`）定义了存储 schema：

```python
{
    "version": "1.0",
    "lastUpdated": "...",
    "user": {
        "workContext":     {"summary": "...", "updatedAt": "..."},  # 1-3 句
        "personalContext": {"summary": "...", "updatedAt": "..."},  # 1-2 句
        "topOfMind":       {"summary": "...", "updatedAt": "..."},  # 3-5 句段落
    },
    "history": {
        "recentMonths":        {"summary": "...", "updatedAt": "..."},  # 4-6 句
        "earlierContext":      {"summary": "...", "updatedAt": "..."},  # 3-5 句
        "longTermBackground":  {"summary": "...", "updatedAt": "..."},  # 2-4 句
    },
    "facts": [
        {"id": "fact_xxx", "content": "...", "category": "preference|knowledge|context|behavior|goal|correction",
         "confidence": 0.0-1.0, "createdAt": "...", "source": "thread_id"},
        ...
    ]
}
```

为什么是三段而不是一坨？因为它们的更新频率和注入价值不同：`user.workContext` 几个月才变一次，`topOfMind` 每周变，`facts` 每次对话都可能新增。把它们分开，更新提示（`memory/prompt.py:15` 的 `MEMORY_UPDATE_PROMPT`）就能告诉 LLM "只在有意义的新信息时设 `shouldUpdate=true`"，而不是每次都重写整个文件。

`facts` 的 `category` 是有刻意分层的：`correction` 类（`prompt.py:76`，置信度要求 ≥ 0.95）专门承接"上次干错的事"，下次注入时会显式用 `(avoid: ...)` 提示模型。

### 11.2.2 注入：tiktoken 精确计数 + 按 confidence 降序填充

`format_memory_for_injection`（`memory/prompt.py:201`）负责把 JSON 转换成 system prompt 里的纯文本。token 计数用 `tiktoken` 的 `cl100k_base`（`prompt.py:163`），失败回退到 `len(text) // 4` 的字符近似——后者在英文场景误差可控，中文/日文场景偏差大，所以装上 tiktoken 是隐形的最佳实践。

facts 注入算法（`prompt.py:257`）：

1. 过滤出 `content` 非空的 fact；
2. 按 `confidence` 降序排（`_coerce_confidence` 处理 NaN/inf 兜底）；
3. **增量计数**——先算出 user/history 部分的 token 数作为基线，再一行一行算每条 fact 的 token，加进去如果不超 `max_injection_tokens`（默认 2000）就保留，超了就 break。

为什么是增量计数而不是"每次重新 tokenize 整个字符串"？因为 facts 经常上百条，全量重算是 O(N²) tokens，2000 token 预算下 tiktoken 调用本身能成为热点。

注入格式分别用 `User Context:` / `History:` / `Facts:` 三段标题，facts 行格式：

```
- [preference | 0.95] 用户偏好简体中文回复
- [correction | 0.98] 修复 bug 时优先 root cause 分析 (avoid: 直接 patch)
```

**反例**：如果不按 confidence 排序而是按 createdAt，某次随手记录的 0.7 置信度 fact 会挤掉真正高价值的 0.95 fact——长期使用后 memory 注入质量越来越低。

### 11.2.3 异步 queue + write-behind：MemoryMiddleware 不阻塞 agent

`MemoryMiddleware.after_agent`（`memory_middleware.py:53`）只做一件事——**入队**：

```python
queue.add(
    thread_id=thread_id,
    messages=filtered_messages,
    agent_name=self._agent_name,
    user_id=user_id,
    correction_detected=correction_detected,
    reinforcement_detected=reinforcement_detected,
)
```

这里隐藏了一个微妙的工程决定：`user_id` 是**在入队时通过 `get_effective_user_id()` 主动捕获**并塞进 `ConversationContext`，而不是等到后台线程里再查。原因是 `MemoryUpdateQueue` 用 `threading.Timer` 做 debounce（`queue.py:149`），Timer 回调跑在另一个线程上，Python 的 `ContextVar`（`user_context` 用的就是它）默认不会跨原生线程传播。如果不在入队时捕获，后台线程里 `get_effective_user_id()` 会拿到默认值，导致 user A 的对话被写到 user "default" 的 memory.json 里。

写盘真正发生在 `MemoryUpdateQueue._process_queue`（`queue.py:156`）：

1. debounce 周期默认 30 秒（`memory_config.py:31`），同 thread_id 的更新会合并（`queue.py:118`：`_enqueue_locked` 会先按 thread_id 去重）；
2. 周期到了之后批量调 `MemoryUpdater.update_memory`；
3. 多个 update 之间 `time.sleep(0.5)`（`queue.py:200`）防止把 LLM rate limit 打爆。

`MemoryUpdater._do_update_memory_sync`（`updater.py:396`）有意走**同步 LLM 路径**（`model.invoke`），原因写在源码注释里——如果走 async，会复用 LangChain 全局缓存的 `AsyncClient` 连接池，而那个池子是和 lead agent 共用的；后台线程上跑 async 会出现"跨 event loop 复用连接"的 bug（issue #2615）。所以这里的"看起来不优雅的同步调用"其实是规避上游的 connection pool bug。

如果调用方本身在 event loop 里（比如从 LangGraph node 里），`update_memory`（`updater.py:441`）会把同步任务丢到一个独立的 `_SYNC_MEMORY_UPDATER_EXECUTOR`（`updater.py:34`，4 个 worker 的线程池）去跑——既不阻塞 caller 的 loop，也不重新进入 async path。

写盘是原子的：`FileMemoryStorage.save`（`memory/storage.py:160`）写到 `*.tmp.{uuid}` 然后 `replace` rename——避免任何时刻 memory.json 处于"半写"状态。

### 11.2.4 Per-agent vs Global memory

`MemoryMiddleware` 接受 `agent_name` 参数（`memory_middleware.py:40`）。lead agent 不传，存到 `users/{user_id}/memory.json`；自定义 agent 传自己的名字，存到 `users/{user_id}/agents/{agent_name}/memory.json`。

这个分层的产品意图是：写代码 agent 学到的"用户喜欢 4 空格缩进"不应该污染问数学 agent 的偏好。`FileMemoryStorage._memory_cache` 的 key 是 `(user_id, agent_name)` 二元组（`storage.py:69`），互不干扰。

### 11.2.5 路线图——MVP vs 未来

`backend/docs/MEMORY_IMPROVEMENTS.md` 明确把"已实现"和"计划中"分开：

**已实现（main 分支）**：
- tiktoken 精确 token 计数
- facts 进入 prompt 注入
- 按 confidence 降序排
- 受 `max_injection_tokens` 约束

**计划中**：
- TF-IDF 相似度 + 当前对话 context 联合检索
- `final_score = similarity * 0.6 + confidence * 0.4`
- middleware 在每次 model call 之前重新打分

这种"把路线图写进文档而不是塞进代码"的工程价值在于：用户读 main 分支文档时不会被未实现的能力误导（之前的版本就有过这个错误，文档里写得仿佛 TF-IDF 已经上线，issue #1059）。MVP 用 confidence 单维度，是因为它在没有 query embedding 的前提下能用最少代码达到 70% 的效果——而把检索维度加到两维需要新增 TF-IDF 索引、context 提取、scoring 配置等等一系列模块，工程边界上 MVP 做对了"先有可用的最差版本"。

### 11.2.6 在中间件链里的位置：after_agent 反序最早

回顾第 4 章的中间件 12 层结构，MemoryMiddleware 在常规 lead agent 中处于第 13 位（CLAUDE.md 的中间件清单）。但要注意 LangGraph 的 `after_agent` hook 在所有 middleware 里**反序执行**——也就是说 MemoryMiddleware 的 `after_agent` 实际上在最早一批触发，这保证了"消息还没被后续中间件改写过"时就已经入队，避免被某个上层逻辑（比如 `LoopDetectionMiddleware` 的 hard stop 改写）污染了 memory 内容。

---

## 11.3 Loop Detection：当 LLM 自己救不了自己时

前两层防线都假设模型会"自然终止"。但实际情况里，LLM 一个非常常见的失败模式是：tool 返回报错 → 模型不读报错或读错了 → 重发同一个 tool call → 报错 → 重发……直到 LangGraph 的 `recursion_limit` 把整个 run 杀掉。这种循环不是模型笨，而是**有限上下文 + autoregressive 解码**的固有失败模式——它看到自己上一步那么干了，于是默认下一步还那么干。

`LoopDetectionMiddleware`（`loop_detection_middleware.py:144`）是专门拦截这种行为的最后一道闸。

### 11.3.1 检测策略：tool call hash + 滑动窗口

它在 `after_model` hook 里跑（`loop_detection_middleware.py:420`），每次模型给出 tool_calls 都做两层检测。

**Layer 1：hash-based（相同 tool 调用集）**

`_hash_tool_calls`（`loop_detection_middleware.py:112`）把当次 AIMessage 的所有 tool_calls 序列化成一个 12 字符 md5 prefix。关键点是：

1. **args 规范化**——`_normalize_tool_call_args`（`loop_detection_middleware.py:43`）兼容厂商把 args 序列化成 JSON 字符串的情况（OpenAI 函数调用偶尔这样）；
2. **稳定 key**——`_stable_tool_key`（`loop_detection_middleware.py:69`）按工具类型挑"显著字段"参与 hash，比如 `read_file` 只看 `path` 和**按 200 行分桶后的**`start_line/end_line`（这样翻页 1-200 / 201-400 算两次不同调用，但 1-50 / 1-150 算同一桶——tolerant 但不放过明确循环）；`write_file` 和 `str_replace` 因为同一 path 内容会变所以 hash 全 args（避免 false positive）；其他工具按 `path/url/query/command/pattern/glob/cmd` 七个 salient 字段；
3. **顺序无关**——normalized list 在 hash 之前先 sort（`loop_detection_middleware.py:128`），保证 `[A, B]` 和 `[B, A]` 等价（同一 multiset）。

每个 thread 有自己的 sliding window（默认 20 条 hash 历史，`loop_detection_middleware.py:267`）。每次新 hash 进来 `count = history.count(call_hash)`：

- `count >= warn_threshold (3)`：注入警告但不阻断；
- `count >= hard_limit (5)`：硬停。

**Layer 2：tool 频次（不依赖 args）**

光靠 hash 抓不到"在 40 个不同文件上反复 `read_file`"这种循环——hash 全不同，但本质上是绕同一个工具打转。Layer 2 维护 `_tool_freq[thread_id][tool_name]` 计数器（`loop_detection_middleware.py:303`）：

- 默认 30 次同名 tool 调用 warn，50 次硬停（`config/loop_detection_config.py:51`）；
- 支持 `tool_freq_overrides` 按工具名调整阈值（比如 RNA-seq 流水线里 `bash` 合理调到几百次）。

### 11.3.2 干预手段：warn 与 hard stop 的不同改写

**warn 路径**（`loop_detection_middleware.py:392`）：把警告文字**追加到当前 AIMessage 的 content**，**不动 tool_calls**。tools 节点照常执行。这里有一个上游兼容性的坑写在源码注释里（`loop_detection_middleware.py:392-411`）：本来更"干净"的做法是注入一条独立的 HumanMessage，但 OpenAI/Moonshot 的 strict 校验会因为"AIMessage(tool_calls=...) 之后必须先来 ToolMessage"而拒绝——`tools` 节点尚未运行所以 ToolMessage 还不存在。所以暂时改写 AIMessage content 作为 mitigation，并已在 RFC #2517 里安排走 `wrap_model_call` 的更彻底解法。

**hard stop 路径**（`loop_detection_middleware.py:383`）：

```python
def _build_hard_stop_update(last_msg, content):
    update = {"tool_calls": [], "content": content}
    additional_kwargs = dict(getattr(last_msg, "additional_kwargs", {}) or {})
    for key in ("tool_calls", "function_call"):
        additional_kwargs.pop(key, None)
    update["additional_kwargs"] = additional_kwargs
    response_metadata = deepcopy(getattr(last_msg, "response_metadata", {}) or {})
    if response_metadata.get("finish_reason") == "tool_calls":
        response_metadata["finish_reason"] = "stop"
    update["response_metadata"] = response_metadata
    return update
```

注意三处都要清：（1）结构化的 `tool_calls`；（2）`additional_kwargs` 里厂商 raw 的 `tool_calls` / `function_call`；（3）`response_metadata.finish_reason` 从 `"tool_calls"` 改成 `"stop"`。**任何一处遗漏都会导致 LangGraph 误判这条消息还是想调工具**——下游会再次进入 tools 节点而 hard stop 就失效了。

### 11.3.3 LRU + 线程安全

`_history` 是 `OrderedDict`（`loop_detection_middleware.py:194`），新插入或访问已有 thread 时 `move_to_end` 标记 LRU。超过 `max_tracked_threads`（默认 100）就 popitem(last=False) 驱逐最久未用（`loop_detection_middleware.py:219`）。同步原语是一把全局 `threading.Lock`，所有读写都在 `with self._lock:` 之内——简单粗暴但很可靠（这一类追踪结构通常不是吞吐瓶颈）。

### 11.3.4 工程启示

1. **"无限重试"必须有 hard stop。** 软警告看起来温和，但模型经常无视警告（warn 文字也会被它当成"用户在催"，并不真正改变行为）。`hard_limit` 是兜底；warn 只是提示用户/运维端有问题。
2. **检测要 cheap。** 整套机制的代价就是每次 `after_model` 跑一次 md5 + `OrderedDict.move_to_end` + `list.count`——次线性。如果检测本身很贵，会反过来让 agent 变慢，得不偿失。
3. **检测要无误伤。** Skill rescue 的"两条件 AND"和这里的"分桶 + 稳定 key"是同一类思路——宁可放走一点低危重复，也不能误判合法的批量操作（例如批量 `bash` 命令）。这就是为什么 `tool_freq_overrides` 存在：业务自己最了解哪些工具应该被允许高频。
4. **改 message 必须改全。** 凡是想"骗" LangGraph 改路径的中间件，都得记住消息状态在三个地方维护：`tool_calls` / `additional_kwargs.tool_calls` / `response_metadata.finish_reason`。

**反例**：不做 loop detection，遇到上面那种"重试 read 一个不存在的文件"的循环，agent 会一直跑到 LangGraph `recursion_limit`（默认 25）。25 次调用每次 5k tokens，单次 run 耗费 125k tokens 还啥都没产出。在生产中这就是 bill 失控。

---

## 11.4 三层防线的协同——三种时间尺度

把这三层放在同一张时间轴上看，它们处理的不是"同一个问题的三种实现"，而是**三个不同时间尺度的不同问题**：

| 防线 | 时间尺度 | 触发位置 | 输出 |
|------|---------|---------|------|
| **Loop Detection** | 几秒到几分钟（单步内） | `after_model` 每次模型调用后 | 改写 AIMessage（warn 加文字 / hard stop 清 tool_calls） |
| **Summarization** | 单次会话内（几十轮） | `before_model` 当 token/message 超阈值 | RemoveMessage(REMOVE_ALL) + 摘要 HumanMessage + 保留尾部 |
| **Memory** | 跨会话（小时到月） | `after_agent` 入队 → 30s 后异步写盘 → 下次进来注入 | `users/{user_id}/memory.json` 持久化 + DynamicContext 注入 |

它们在数据流上也是**串联的**：summarization 触发 `memory_flush_hook`，把即将消失的消息抢救进 memory queue；memory queue 写到磁盘后，下一次会话由 DynamicContextMiddleware 把 `format_memory_for_injection` 的输出注回 system prompt；如果某次会话又陷入循环，loop detection 在单次调用层级把它强制收敛——三层各管各的尺度，互不干扰，但互相补位。

工程上这种分层有个副作用：一旦其中一层失效（比如某次摘要 LLM 调用失败），其他两层能局部地保住系统不崩——loop detection 还会切断循环，memory 还能跨会话续上偏好——这是"防御纵深"在 agent 系统里的具体形态。

最后值得一提的是 DeerFlow 在这三层都坚持的两个原则：**所有跨边界状态必须显式传递**（`user_id` 入队前手动捕获、SummarizationEvent 把 thread_id/agent_name/runtime 都打包进事件），以及**所有副作用必须可禁用**（每个机制的 `enabled` 开关都在 config 顶层）。这两个原则保证了三层防线既能协同也能各自被禁用、替换、单独测试——这正是工程化的 agent 系统区别于 demo 系统的核心。
