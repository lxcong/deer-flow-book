# 第 5 章 ThreadState 与 Prompt 工程：Prefix Cache 友好的动态上下文

> 前置章节：第 3 章（Lead Agent 与 LangGraph 编排）、第 4 章（Middleware 编排）
> 核心源码锚点：`backend/packages/harness/deerflow/agents/thread_state.py`、`backend/packages/harness/deerflow/agents/lead_agent/prompt.py`、`backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py`

写一个 LLM agent 的 prompt 看似简单：拼一段 system prompt，把工具描述塞进去，再追加几条用户消息就行。但当你把这套东西放到生产里跑，账单会很快教你重新读一遍 Anthropic 和 OpenAI 的 prompt caching 文档：**只要 system prompt 改一个字，前面 10K token 的 KV cache 就全部作废**。在 sub-agent、长任务、IM 群聊这种动辄几十轮对话的场景下，"system prompt 不动"几乎决定了月度开销的数量级。

这一章讲 DeerFlow 是怎么把"agent 必须感知 current_date / 用户记忆 / 上传文件 / 当前 todo / 已加载 skills"这堆**天然动态**的信息，硬塞进一个**完全静态**的 system prompt 里去的。它的解法不是某种全新发明，而是把"frozen-snapshot reminder"、"ID swap 替身"、"后台线程预热缓存"这几个朴素技巧组合得很整齐——整齐到值得专门拆一章讲。

## 5.1 LangGraph AgentState 的扩展点：ThreadState

LangGraph 自己定义了一个最小的 `AgentState`，里面只有 `messages` 这一个 reducer。任何能在多轮之间持久化的字段，都必须挂到这个 state 上——因为 checkpointer（不管是 PostgreSQL、SQLite 还是内存）只会序列化 state 字典本身，不会管你在 middleware 实例里偷偷塞了什么对象。

DeerFlow 在 `thread_state.py:48-55` 用 `class ThreadState(AgentState)` 给 LangGraph 加了 7 个字段：

```python
class ThreadState(AgentState):
    sandbox: NotRequired[SandboxState | None]
    thread_data: NotRequired[ThreadDataState | None]
    title: NotRequired[str | None]
    artifacts: Annotated[list[str], merge_artifacts]
    todos: NotRequired[list | None]
    uploaded_files: NotRequired[list[dict] | None]
    viewed_images: Annotated[dict[str, ViewedImageData], merge_viewed_images]
```

每个字段都对应一个明确的"谁写、谁读"契约：

| 字段 | 写入者 | 读取者 | 持久化语义 |
| --- | --- | --- | --- |
| `sandbox.sandbox_id` | `SandboxMiddleware`（acquire 后写） | 所有 sandbox tool（bash/read_file 等） | 同一线程所有轮共享 sandbox 实例 |
| `thread_data` | `ThreadDataMiddleware`（首轮写入 workspace/uploads/outputs 路径） | sandbox tools、UploadsMiddleware | 写一次冻结 |
| `title` | `TitleMiddleware`（首轮 after_model 生成一次） | 前端线程列表 | 持久化到 checkpointer |
| `artifacts` | sandbox 工具产生输出文件时追加 | `present_files` 工具 | 用 `merge_artifacts` 合并去重 |
| `todos` | `TodoListMiddleware`（plan mode 下） | 前端 plan UI、模型 prompt | 每轮覆写 |
| `uploaded_files` | `UploadsMiddleware`（每次发现新文件时） | 前端文件面板 | 每轮覆写 |
| `viewed_images` | `ViewImageMiddleware`（view_image 工具调用后） | 模型下一轮 vision 输入 | 用 `merge_viewed_images` 合并，空 dict 表示清空 |

注意两个用了 `Annotated[..., reducer]` 的字段：`artifacts` 和 `viewed_images`。在 LangGraph 里，没有 reducer 注解的字段默认是"覆盖语义"——middleware 返回 `{"artifacts": ["a.png"]}` 就会把之前的列表整个换掉。DeerFlow 显式声明了 `merge_artifacts`（`thread_state.py:21-28`，dict.fromkeys 顺序去重）和 `merge_viewed_images`（`thread_state.py:31-45`，dict 合并 + 空 dict 表示清空），让多个 middleware 可以独立"追加"而不必关心彼此的写入顺序。**reducer 选错一次，下游就会出现"图片偶发丢失"或者"输出文件列表越变越短"的灵异 bug**——这是用过 LangGraph 的人都踩过的坑。

### 5.1.1 设计权衡：state 还是 thread_meta？

LangGraph 同时提供了 `thread.metadata`（一个任意 dict）和 `state.values`（受 checkpointer 管的结构化字典）。两者都能存"线程级"信息，但语义完全不同：

- **state**：每轮 `add_messages` 之后做快照，支持时间旅行，被 LangGraph 核心机制管理。
- **metadata**：附在 thread 对象上，更新时机由调用方决定，没有快照、不进 reducer。

DeerFlow 的选择很明确：**所有需要"模型可见 / 前端可见 / 可回放"的状态都进 state，metadata 只存外部入口标识（比如 IM 渠道映射 `channel_name:chat_id` → `thread_id`）。**

`backend/docs/AUTO_TITLE_GENERATION.md` 第 218-228 行直接列了一张对比表：state 支持持久化、版本控制、TypedDict 类型安全、时间旅行，metadata 这些全没有。`title` 选 state 的代价是"前端要从 `state.values.title` 读而非 `thread.metadata.title`"，但换来"通过 checkpointer 自动持久化、跟随 state 一起做时间回溯"。这是个典型的"宁可前端多写一行代码，也要让后端的不变量更强"的取舍。

## 5.2 Prompt 工程的核心矛盾

主流大模型的 prompt caching 规则非常简单粗暴：

- **Anthropic**：cache breakpoint 之前的 token 必须**逐字节**一致，否则缓存失效。
- **OpenAI**：prompt 前缀按 1024 token 块对齐，前缀变了缓存就 miss。
- **DeepSeek / Kimi / 通义**：同样是前缀逐字节匹配。

而一个真实 agent 系统天然需要**每轮都不一样**的信息：

1. `current_date` —— 跨午夜会变。
2. 用户长期记忆 —— 上一轮可能刚 update 过。
3. 上传文件清单 —— 用户随时可能新传一个 PDF。
4. todo 列表 —— plan mode 下每轮都在变。
5. viewed_images 的 base64 —— 模型需要看到原始图。

把这五样东西原样拼进 system prompt，结果就是：用户每发一条消息，前面所有缓存全部作废，每轮都付完整的 input token 钱。一个跑 30 轮的研究任务，账单可能直接乘以 5。

DeerFlow 的解法在 `lead_agent/prompt.py:809-823` 的注释里写得很清楚：

> Build and return the fully static system prompt. Memory and current date are injected per-turn via DynamicContextMiddleware as a `<system-reminder>` in the first HumanMessage, keeping this prompt identical across users and sessions for maximum prefix-cache reuse.

**核心心法只有一句：把所有动态信息从 system prompt 挪到第一个 HumanMessage 里**，让 system prompt 成为可以跨用户、跨线程、跨日期复用的"金身"。

```
传统做法：
[system: "你是 agent，今天是 2026-05-10，用户记忆…"]   ← 每天变
[user: "帮我查 X"]                                      ← 缓存失效

DeerFlow 做法：
[system: 完全静态的 super-prompt]                       ← 永远不变 ✓ 缓存命中
[human(reminder, hidden): "<current_date>2026-05-10</current_date>…"]
[human: "帮我查 X"]                                      ← 用户真实输入
```

这个 reminder HumanMessage 同时扛了三件事：

1. 让模型看到当前日期、用户记忆等动态信息；
2. 它本身用 `additional_kwargs.hide_from_ui = True` 标记，前端不渲染；
3. 用 `dynamic_context_reminder = True` 这个内部 flag，让其他 middleware（比如 TitleMiddleware）能识别并跳过它（见 `dynamic_context_middleware.py:57-59`）。

## 5.3 DynamicContextMiddleware：frozen-snapshot 模式

`DynamicContextMiddleware` 全文不到 100 行（`dynamic_context_middleware.py:81-204`），但每一段都为"prefix cache 不动"服务。

### 5.3.1 首轮注入：把动态信息冻结成历史

中间件在 `before_agent` 钩子里做的第一件事是扫一遍历史消息，找有没有已经注入过的 reminder（`_last_injected_date`，`dynamic_context_middleware.py:62-73`）：

```python
def _last_injected_date(messages: list) -> str | None:
    for msg in reversed(messages):
        if is_dynamic_context_reminder(msg):
            content_str = msg.content if isinstance(msg.content, str) else str(msg.content)
            return _extract_date(content_str)
    return None
```

如果一条都没找到，说明这是首轮——构建一个完整的 reminder（包含 `<memory>` 和 `<current_date>`），用 ID-swap 技巧塞进消息流（`dynamic_context_middleware.py:131-154`）：

```python
@staticmethod
def _make_reminder_and_user_messages(original, reminder_content):
    stable_id = original.id or str(uuid.uuid4())
    reminder_msg = HumanMessage(
        content=reminder_content,
        id=stable_id,                        # ← 占用原 ID
        additional_kwargs={"hide_from_ui": True, "dynamic_context_reminder": True},
    )
    user_msg = HumanMessage(
        content=original.content,
        id=f"{stable_id}__user",            # ← 派生 ID
        ...
    )
    return reminder_msg, user_msg
```

这里有一个不起眼但关键的设计：reminder 复用了原 user 消息的 ID，而真正的 user message 用 `{id}__user` 这个派生 ID。LangGraph 的 `add_messages` reducer 是按 ID 去重 + 替换的，所以这两条 message 加进去的效果是"在原 user 消息**之前**插了一条 reminder"，而不是"消息列表多出一条"。这种位置控制是 LangGraph 状态机里少有的"安全插入"手法。

注入完成后这条 reminder 会被 checkpointer 持久化进历史。**第二轮以后，`_last_injected_date` 总能在历史里找到它，于是中间件直接 return None，什么都不做**——这就是注释里说的 frozen-snapshot：注入一次，永久冻结。

### 5.3.2 跨日期更新：唯一的例外

唯一会破坏 frozen-snapshot 的场景是用户在凌晨发一条消息，导致历史里 `<current_date>` 显示昨天。这时 `last_date != current_date`，中间件会在**当前**用户消息前再插一条轻量 reminder（`dynamic_context_middleware.py:189-196`）：

```
<system-reminder>
<current_date>2026-05-10, Saturday</current_date>
</system-reminder>
```

注意这里的工程取舍：date-update reminder **不重写历史里的旧 reminder**，只在当前 turn 之前追加。这意味着模型看到的对话流是"昨天的 reminder + 今天的 reminder"，prefix cache 在前 N-1 轮仍然命中，只有最新一轮多出几十个 token 的开销。如果硬要"修正历史"，前面所有缓存就全废了——这是用一点点冗余换大量缓存命中的标准 trade-off。

这种 frozen-snapshot 还有一个隐性代价：**用户记忆的更新不会立即作用于当前线程**。用户上一轮告诉 agent "我以后想用日语回复"，memory updater 异步把这条事实写进 `memory.json`，但当前线程里的 `<memory>` 块仍然是首轮的快照。要等到下一个线程才能生效。`backend/CLAUDE.md` 里专门提到 memory 是"per-thread debounce"的，正是因为这个特性。

### 5.3.3 消息序列示意图

首轮（用户首次输入 "帮我研究 X"）：

```
[SystemMessage(完全静态的 super-prompt, ~8K tokens)]
[HumanMessage(reminder, hidden, id=u1)
   <system-reminder>
   <memory>Work: ...; Personal: ...; Facts: ...</memory>
   <current_date>2026-05-10, Saturday</current_date>
   </system-reminder>]
[HumanMessage(content="帮我研究 X", id=u1__user)]
```

第二轮（同一天）：

```
[SystemMessage(同上，缓存命中)]
[HumanMessage(reminder, hidden, id=u1)]              ← 历史，原样
[HumanMessage("帮我研究 X", id=u1__user)]            ← 历史
[AIMessage("好的，我先列大纲…")]                       ← 历史
[HumanMessage(content="第二个问题", id=u2)]           ← 新输入，无 reminder
```

跨午夜的第三轮：

```
[SystemMessage(同上，缓存命中)]
[历史略]
[HumanMessage(date-update reminder, hidden, id=u3)
   <system-reminder>
   <current_date>2026-05-11, Sunday</current_date>
   </system-reminder>]
[HumanMessage(content="今天天气怎样", id=u3__user)]
```

## 5.4 静态 System Prompt：apply_prompt_template 的解剖

既然 system prompt 要保持完全静态，那它必须把所有"半静态"的内容都吃进来：role 描述、SOUL（agent 人格）、skills 列表、subagent 介绍、deferred tools 名单、工作目录说明、引用规范……一段一段拼起来。

`apply_prompt_template`（`lead_agent/prompt.py:768-823`）就是这个组装过程：

```python
return SYSTEM_PROMPT_TEMPLATE.format(
    agent_name=agent_name or "DeerFlow 2.0",
    soul=get_agent_soul(agent_name),
    self_update_section=_build_self_update_section(agent_name),
    skills_section=skills_section,
    deferred_tools_section=deferred_tools_section,
    subagent_section=subagent_section,
    subagent_reminder=subagent_reminder,
    subagent_thinking=subagent_thinking,
    acp_section=acp_and_mounts_section,
)
```

模板本身在 `lead_agent/prompt.py:363-551`，从 `<role>` 到 `<critical_reminders>` 共 14 个 XML 区段。XML 标签不是花架子——Anthropic 在 prompt engineering 文档里反复强调"用结构化标签让 Claude 准确分块"，DeerFlow 几乎照单全收：`<role>`、`<thinking_style>`、`<clarification_system>`、`<skill_system>`、`<subagent_system>`、`<working_directory>`、`<response_style>`、`<citations>`、`<critical_reminders>`。

值得专门拎出来讲的是两个**真静态的大段文本**：

### 5.4.1 SOUL.md：自定义 agent 的人格

`get_agent_soul`（`lead_agent/prompt.py:659-664`）从用户目录加载一段 markdown，包成 `<soul>...</soul>` 注入。这段内容由用户的 `setup_agent`/`update_agent` 工具持久化到 `users/{user_id}/agents/{agent_name}/SOUL.md`，对一个具体的 custom agent 来说**整个生命周期都不会变**。把它放在 `<role>` 之后、其它系统区段之前，既能让模型从一开始就进入角色，又因为它是静态文件，缓存可以一路命中到 SOUL 之后所有内容。

### 5.4.2 Skills：disk I/O + YAML parse 的热路径杀手

更有讲究的是 skills 区段。每个 skill 是 `skills/{public,custom}/<name>/SKILL.md`，frontmatter 包含 name/description/license/allowed-tools。一个 lead agent 启动可能要扫 30+ 个 skill，每个都要 stat 文件 + 读取 + parse YAML。**这个动作放在 hot path（每次 agent factory 调用）上是灾难**——LangGraph 每次新对话都会重建 agent，意味着用户每点一次"新建会话"就触发一遍全量扫描。

DeerFlow 用三层缓存把这个开销摊平（`lead_agent/prompt.py:18-165`）：

1. **进程级 list 缓存**：`_enabled_skills_cache: list[Skill] | None`（第 21 行）。读时直接返回 list，O(1)。
2. **后台线程刷新**：`_start_enabled_skills_refresh_thread`（第 32-37 行）启动 daemon 线程做磁盘扫描，主线程从不阻塞。`_ensure_enabled_skills_cache`（第 65-78 行）保证只有一个刷新任务在跑，并发请求都拿到同一个 `threading.Event`。
3. **prompt section 的 lru_cache**：`_get_cached_skills_prompt_section`（第 594-623 行）按 `(skill_signature, available_skills_key, container_base_path, evolution_section)` 元组做 key，避免相同输入下再次拼接 XML。

最妙的是 `prime_enabled_skills_cache`（第 98-99 行）和 `warm_enabled_skills_cache`（第 102-107 行）：服务启动时由 Gateway 主动调用一次 prime，让后台线程提前做磁盘扫描；第一个用户请求来时，缓存已经 warm 好。**这是把"系统启动那 1 秒的磁盘 I/O"从 hot path 上彻底剥离**，对 prefix cache 命中率的意义是：每次构造 system prompt 都拿到完全相同的 skills 区段字符串，缓存逐字节匹配。

`clear_skills_system_prompt_cache`（第 159-160 行）在用户通过 Gateway API 启用/禁用 skill 时调用，触发版本号自增 + lru_cache 清空——只有这种"配置真的变了"的时刻才会让缓存失效，正常对话路径上不会。

## 5.5 TitleMiddleware：归一化文本的小心思

Title 生成只跑一次，性能不是大事，但它有两个工程细节值得讲。

第一是触发条件（`title_middleware.py:69-89`）：

```python
def _should_generate_title(self, state):
    if not config.enabled: return False
    if state.get("title"): return False
    messages = state.get("messages", [])
    if len(messages) < 2: return False
    user_messages = [m for m in messages if self._is_user_message_for_title(m)]
    assistant_messages = [m for m in messages if m.type == "ai"]
    return len(user_messages) == 1 and len(assistant_messages) >= 1
```

注意 `_is_user_message_for_title` 会过滤掉 `dynamic_context_reminder` —— 否则历史里 reminder 也算一条 human message，触发条件永远不成立。这是 middleware 之间互相"知道彼此存在"的一个小例子：TitleMiddleware 必须显式 import `is_dynamic_context_reminder`（`title_middleware.py:12`）才能正确数 user 消息数量。

第二是 `_normalize_content`（`title_middleware.py:46-63`）。LangChain 的 message content 可以是 `str`、`list[dict]`、嵌套 block——多模态消息尤其常见。如果直接 `str(content)` 拼到 prompt 里，会得到形如 `[{'type': 'text', 'text': '...'}, {'type': 'image', ...}]` 的 Python repr，那对 title 生成模型来说就是噪声。`_normalize_content` 递归把 `list` join 成 `\n` 分隔的纯文本、把 `dict` 解出 `text` / `content` 字段，确保送给 title 模型的永远是干净文本。`backend/docs/AUTO_TITLE_GENERATION.md` 第 14 行也专门提到了这个设计。

Title 生成完直接 `return {"title": title}`，由 LangGraph 写进 state，跟随 checkpointer 持久化（见 5.1 关于 state vs metadata 的讨论）。

## 5.6 UploadsMiddleware：文件清单作为 system-reminder 的近邻

上传文件信息也是动态的，但它走的不是 DynamicContextMiddleware 的 reminder 通道，而是直接修改"当前 user message"的 content（`uploads_middleware.py:262-288`）：

```python
files_message = self._create_files_message(new_files, historical_files)
if isinstance(original_content, str):
    updated_content = f"{files_message}\n\n{original_content}"
elif isinstance(original_content, list):
    files_block = {"type": "text", "text": f"{files_message}\n\n"}
    updated_content = [files_block, *original_content]
```

格式如下（`uploads_middleware.py:121-147`）：

```
<uploaded_files>
The following files were uploaded in this message:

- report.pdf (1.2 MB)
  Path: /mnt/user-data/uploads/report.pdf
  Document outline (use `read_file` with line ranges to read sections):
    L1: Executive Summary
    L42: Methodology
    L88: Results
    ...
</uploaded_files>
```

为什么不走 reminder？因为 uploads 是**用户当前输入这一刻**才知道的——绑在用户消息上语义最自然，前端的 `additional_kwargs.files` 也是逐条 message 携带的。把 uploads 信息嫁接到 reminder 上反而要解决"reminder 已经被 frozen 了，怎么让它继续追加新文件"的复杂问题。

注意这里的 outline 提取（`uploads_middleware.py:22-57`）：上传管线把 PDF/PPT/Excel/Word 转成同名 `.md`，UploadsMiddleware 用 `extract_outline` 解析出标题层级，写进 prompt 让模型可以**先用 read_file + 行号定位章节，而不是把整个 PDF 灌进 context**。这是一个朴素但极其有效的"上下文压缩"手法——大文件的 outline 通常 100 行以内，正文动辄几万字，省下来的 token 全都是钱。

## 5.7 TodoListMiddleware：plan mode 的 prompt 注入

Plan mode 下激活的 `TodoListMiddleware` 提供 `write_todos` 工具，并在每轮把当前 todos 注入 prompt 让模型对齐进度。它的 prompt 注入策略和 uploads 类似：直接修改当前 user message 的 content，而不污染 system prompt。todos 在 `ThreadState.todos` 里也走 state 持久化路线，前端可以从 stream 里实时拿到 plan 进度。

虽然 TodoListMiddleware 的实现细节留到第 4 章 middleware 编排里展开，但本章想强调的是它和 UploadsMiddleware、DynamicContextMiddleware 是同一种工程语言写出来的：**有变化的东西放进 user message / state，从来不动 system prompt**。

## 5.8 一份 prefix-cache 友好的 prompt 工程清单

把 DeerFlow 这套打法抽象成可复用的模式，给读者带走：

1. **System prompt 必须 100% 静态**。任何随用户、线程、时间变化的字段都不允许进 system。
2. **大段静态文本放最前**。SOUL、skills、subagent 描述这种几千 token 的块放在 system prompt 顶部，让缓存覆盖最大面积。
3. **频繁变化的字段（current_date / memory）走 system-reminder HumanMessage**。注入一次，frozen 一辈子；只有真正必须修正（跨日期）才追加新 reminder，绝不重写历史。
4. **Reminder 用专门的标志位识别**（`additional_kwargs.dynamic_context_reminder`），不要靠 substring 匹配——用户消息里也可能出现 `<system-reminder>` 字样。
5. **当前 turn 才知道的信息（uploads / todos）写到当前 user message**，不要扩散到历史。
6. **Disk I/O / YAML parse 必须缓存**。skills 列表、SOUL 文件这种"几乎不变"的内容用进程级缓存 + 后台线程刷新，hot path 只做 dict 查表。
7. **缓存失效时机要保守**。只有"配置真的变了"（用户改了 skill 启用状态、改了 SOUL）才让缓存失效，正常聊天路径不允许触发。
8. **State vs metadata 二选一时优先 state**。能进 checkpointer 的字段才能享受时间旅行、回放、版本一致性。
9. **自定义 reducer 要写齐**。`merge_artifacts`、`merge_viewed_images` 这种合并语义如果忘了写，多 middleware 并发写入时会丢数据。
10. **省下来的钱看得见**。一个跑 30 轮的 agent，system prompt 8K token，按 Anthropic 缓存价格算，命中率 90% vs 0% 的差距是 5-10 倍。这不是"优化"，这是"能不能上线"的问题。

DeerFlow 在 prompt 工程上的克制，本质上是把"模型 API 计费规则"当成一等约束来设计——而不是写完功能跑通了才回头优化。这种"先尊重物理"的工程姿态，在 2026 年的 LLM agent 项目里仍然是少数派。

下一章我们进入 Sandbox 系统，看 DeerFlow 是怎么用一套虚拟路径把"本地 / Docker / Kubernetes"三种执行后端套进同一个抽象的——同样会看到大量"先尊重边界，再设计接口"的取舍。
