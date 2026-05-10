# 第 1 章　DeerFlow 全景：从 Deep Research 到 Super Agent Harness

> **核心源码锚点**
> - `README.md`（特别是 "From Deep Research to Super Agent Harness" 段落，第 555-565 行）
> - `backend/CLAUDE.md`（项目根架构说明）
> - `backend/docs/ARCHITECTURE.md`（系统拓扑与组件划分）
> - `backend/packages/harness/deerflow/agents/lead_agent/agent.py`（agent 工厂入口）
> - `backend/packages/harness/deerflow/subagents/executor.py`（sub-agent 执行引擎）

本章是全书的全局视野。读完之后，你应该能回答三个问题：DeerFlow 2.0 与 1.0 的根本差别在哪里？"super agent harness" 这个词到底意味着什么？后面 16 章在讲什么，为什么这样组织？

---

## 1.1 从 v1 到 v2 的范式跃迁

DeerFlow 的故事开始于一个 deep research 框架。早期版本提供了一条相对固定的工作流：用户给一个研究问题，agent 拆解、检索、汇总、生成报告。`main-1.x` 分支至今还在 GitHub 上维护着这条遗产线。

但社区把它用偏了。

`README.md:557-562` 写得很坦白："Since launch, developers have pushed it far beyond research: building data pipelines, generating slide decks, spinning up dashboards, automating content workflows. Things we never anticipated." 这段话背后是一个产品级别的洞察：**用户要的不是 research，是 research 这种形态背后的"基础设施"**——一个可以拆解任务、调度子任务、读写文件、调用工具、记忆上下文、产出 artifact 的运行时。

于是 v2 抛弃了 deep research 的具体工作流，把底层基础设施单独抽出来重写。`README.md:17` 直接给出了这次取舍：

> DeerFlow 2.0 is a ground-up rewrite. It shares no code with v1.

"shares no code"——这是一个非常硬的承诺。它意味着维护者拒绝了"在旧 graph 上小修小补"的渐进式演进，选择推倒重来。代价是 v1 用户必须迁移；收益是 v2 不用背负任何为单一场景定制的设计债。

```
v1 (main-1.x)                       v2 (main)
─────────────────                   ─────────────────
deep_research_graph                 lead_agent (factory)
├─ planner_node                     ├─ middleware chain × 18
├─ researcher_node          ───>    ├─ tool registry (built-in / cfg / MCP)
├─ reporter_node                    ├─ sandbox provider (Local / Aio)
└─ ...                              ├─ sub-agent executor
                                    ├─ skills loader
专为 research 优化                   └─ memory subsystem
                                    通用 harness, 任务无关
```

v1 是一条**为问题定制的轨道**；v2 是一组**任务无关的承载层**。理解这一点，是理解后续所有设计取舍的前提。

---

## 1.2 "Super Agent Harness" 是什么、不是什么

"Harness" 这个词在英文里指马具——把马、车、人三者串起来的承载物。它本身不"跑路"，但没有它，马跑不动车。

DeerFlow 用这个词是精准的。`README.md:12` 给的官方定义是：

> DeerFlow ... is an open-source super agent harness that orchestrates sub-agents, memory, and sandboxes to do almost anything — powered by extensible skills.

把这句话拆开看，harness 在做的事是：

1. **承载 sub-agents**——不是写一个 agent，而是让 agent 可以 spawn 出别的 agent；
2. **承载 memory**——不是塞一个对话历史，而是构建跨会话的长期记忆；
3. **承载 sandbox**——不是给 LLM 加一个 `bash` tool，而是给 agent 一台"自己的电脑"；
4. **承载 skills**——不是把 prompt 写死，而是把能力做成可插拔的 SKILL.md 模块；
5. **承载 tools**——内置工具、配置工具、MCP 工具三轨整合。

它**不是**什么也同样重要：

- **它不是另一个 LangChain**。它依赖 LangChain 和 LangGraph（见 `README.md:563`），但只用它们的原语。LangGraph 提供 graph、middleware、checkpointer、SSE，DeerFlow 在这些原语之上构建产品形态的承载层。
- **它不是另一个 AutoGen / CrewAI**。这些项目主打"多 agent 协作的抽象"，DeerFlow 主打"单个 lead agent 的产品级落地"。Sub-agent 是 lead agent 的工具，而不是平等参与者。
- **它不是 LangGraph Studio 的代替品**。LangGraph Studio 是开发期 IDE；DeerFlow 是部署形态——它把 LangGraph Server 嵌入进 Gateway，再用 Nginx 统一收口（见 `backend/CLAUDE.md` 的 Runtime 段落）。

一句话：**DeerFlow 把 LangGraph 的原语包装成可生产部署的形态**。这正是 harness 的本意。

---

## 1.3 系统拓扑：一张图看懂入口

`backend/docs/ARCHITECTURE.md:7-51` 给出的拓扑可以缩写如下：

```
┌──────────────────────────────────────────────────┐
│            Browser / IM / Embedded Client        │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼
            ┌──────────────────┐
            │  Nginx :2026     │   ← 统一入口
            └─────┬────────────┘
                  │
   ┌──────────────┼──────────────┐
   │ /api/        │ /api/lang…   │ /
   ▼              ▼              ▼
┌────────────┐  ┌────────────┐  ┌──────────┐
│ Gateway    │  │ LangGraph  │  │ Frontend │
│ FastAPI    │  │ Server     │  │ Next.js  │
│ :8001      │  │ (内嵌)     │  │ :3000    │
└─────┬──────┘  └─────┬──────┘  └──────────┘
      │               │
      └───────┬───────┘
              ▼
   ┌─────────────────────┐
   │  packages/harness   │  ← deerflow.* 包
   │  agent runtime      │
   └─────────────────────┘
```

注意 `backend/CLAUDE.md` 的 Runtime 一节里有一句很关键的描述：

> `make dev`, Docker dev, and production all run the agent runtime in Gateway via `RunManager` + `run_agent()` + `StreamBridge`. Nginx exposes that runtime at `/api/langgraph/*` and rewrites it to Gateway's native `/api/*` routers.

这里隐藏了一个重要的工程决策：**LangGraph Server 不是独立进程**——它已经被嵌进 Gateway。Nginx 用路径前缀做协议适配，对外仍然兼容 LangGraph 的 API。这个设计的好处是部署简单（一个 Gateway 容器搞定 agent 运行 + REST API），代价是失去了独立进程的隔离。第 2 章会详细分析这个取舍。

---

## 1.4 核心特性总览

### 1.4.1 Skills & Tools：能力的两种粒度

Tool 是单个函数；Skill 是组织起来的能力包。这种分层让 DeerFlow 既支持细粒度调用（"调一个 web_search"）也支持粗粒度任务（"做一份 slide"）。

工具体系的入口在 `packages/harness/deerflow/tools/__init__.py` 的 `get_available_tools()`，它把三个来源的工具合并：

- **Built-in tools**：`present_files`、`ask_clarification`、`view_image`，写死在 harness 里；
- **Configured tools**：从 `config.yaml` 的 `tools[]` 段读出来，通过 `resolve_variable()` 反射加载，包括 sandbox 里的 `bash`、`read_file`、`write_file`、`str_replace`、`ls`，以及社区工具（tavily、jina、firecrawl）；
- **MCP tools**：从 `extensions_config.json` 读 MCP server 配置，懒加载、按 mtime 失效缓存。

Skills 走完全不同的路径。每个 skill 是一个目录加 `SKILL.md`：

```
skills/
├── public/
│   ├── pdf-processing/SKILL.md
│   ├── frontend-design/SKILL.md
│   └── claude-to-deerflow/SKILL.md
└── custom/
    └── your-skill/SKILL.md
```

`SKILL.md` 是带 YAML frontmatter 的 Markdown：

```yaml
---
name: PDF Processing
description: Handle PDF documents efficiently
allowed-tools:
  - read_file
  - write_file
  - bash
---
# Skill Instructions
...
```

这里有个关键细节：`allowed-tools` 不是声明性文档，是**强制策略**。`packages/harness/deerflow/skills/tool_policy.py` 的 `filter_tools_by_skill_allowed_tools()` 会把启用的 skill 的 allowed-tools 做并集，agent 只能看到并集内的工具。这把"权限"从 prompt 一致性变成了代码强制——后面第 9 章会详解。

Skill 的进入方式也值得注意：`README.md:573-575` 强调 "loaded progressively — only when the task needs them, not all at once"。也就是说，skills 不是开机就塞进 system prompt，而是按需加载，避免上下文爆炸。

特别提一句**Claude Code 集成**（`README.md:596-606`）：DeerFlow 提供了一个名为 `claude-to-deerflow` 的 skill，让 Claude Code 可以反过来把 DeerFlow 当工具调。这是一个很有意思的对称设计——DeerFlow 既能作为 host 调 Claude（通过 `deerflow.models.claude_provider:ClaudeChatModel`），也能作为 service 被 Claude 调。

### 1.4.2 Sub-Agents：独立事件循环 + Backend Polling

`README.md:626-631` 描述 sub-agent："The lead agent can spawn sub-agents on the fly — each with its own scoped context, tools, and termination conditions."

实现细节藏在 `packages/harness/deerflow/subagents/executor.py`：

- 第 86 行：`_scheduler_pool = ThreadPoolExecutor(max_workers=3, thread_name_prefix="subagent-scheduler-")`
- 第 720 行：`MAX_CONCURRENT_SUBAGENTS = 3`
- 第 91 行：`_isolated_subagent_loop: asyncio.AbstractEventLoop | None = None`

核心取舍是：**sub-agent 不复用主 agent 的事件循环**。executor 维护一个长期运行的、独立的 daemon 线程跑一个专属的 asyncio loop，sub-agent 在这个 loop 里执行。原因写在第 88-90 行注释：

> Persistent event loop for isolated subagent executions triggered from an already-running parent loop. Reusing one long-lived loop avoids creating a fresh loop per execution and then closing async resources bound to it.

这是一个很硬的工程考量——如果你在已经跑着的 parent loop 里嵌套创建 sub-loop，async 资源（HTTP 连接池、锁）的生命周期会乱掉。DeerFlow 的解法是隔离一个长存的 loop 给 sub-agent 用。

调用约束在 `SubagentLimitMiddleware`（见 `_build_middlewares` 第 304 行）：模型一次最多 spawn 3 个 task tool call，多余的会被中间件截断。前端通过 SSE event（`task_started` / `task_running` / `task_completed`）观察 sub-agent 进度——这是 backend polling 的对外形态。

### 1.4.3 Sandbox 与虚拟文件系统

`README.md:634-649` 最有标志性的一句话：

> DeerFlow doesn't just *talk* about doing things. It has its own computer.

这台"自己的电脑"由 `Sandbox` 抽象 + `SandboxProvider` 抽象组成，源码在 `packages/harness/deerflow/sandbox/`。两个实现：

- `LocalSandboxProvider`（`local/`）：单例，直接在宿主机执行；
- `AioSandboxProvider`（`community/`）：Docker 容器隔离，生产推荐。

agent 看到的永远是虚拟路径：

```
/mnt/user-data/
├── uploads/      ← 用户上传
├── workspace/    ← agent 工作区
└── outputs/      ← 最终交付物
/mnt/skills/      ← skill 目录
```

物理路径映射写在 `backend/CLAUDE.md` 的 "Sandbox System" 段落：

| 虚拟路径 | 物理路径 |
|---------|---------|
| `/mnt/user-data/workspace` | `backend/.deer-flow/users/{user_id}/threads/{thread_id}/user-data/workspace` |
| `/mnt/user-data/uploads`   | `.../uploads` |
| `/mnt/user-data/outputs`   | `.../outputs` |
| `/mnt/skills`              | `deer-flow/skills/` |

注意几个细节：

1. **per-user 隔离**：路径包含 `users/{user_id}`，不是直接 `threads/{thread_id}`。这是为了多租户。`get_effective_user_id()` 在无认证模式下回退为 `"default"`。
2. **路径翻译是"基础设施级"的**：`replace_virtual_paths_in_command()` 会扫描 bash 命令把 `/mnt/...` 替换为物理路径，然后再执行。agent 完全不需要知道宿主机布局。
3. **Local sandbox 默认禁 host bash**：`README.md:639` 明确："host `bash` is disabled by default because it is not a secure isolation boundary." 安全默认值优先于功能完整性，这是后面第 13 章会反复强调的取舍。

### 1.4.4 Context Engineering：动态上下文 + Summarization + Loop Detection

随便一个长任务跑下来，messages 数组很容易爆 100k token。DeerFlow 在三个层面对抗 context 爆炸：

**动态上下文（第 5 章会展开）**：`DynamicContextMiddleware`（见 `_build_middlewares` 第 263-265 行）把当前日期、记忆等动态信息**注入到第一条 HumanMessage 的 system-reminder 里**，而不是 system prompt 里。原因写在源码注释（`agent.py:261-262`）：

> Always inject current date (and optionally memory) as `<system-reminder>` into the first HumanMessage to keep the system prompt fully static for prefix-cache reuse.

这是一个非常巧妙的工程取舍——为了 LLM 提供商的 prefix cache（如 Anthropic 的 prompt caching、OpenAI 的 cached tokens）能正确命中，system prompt 必须 byte-for-byte 一致；而当前日期/记忆是每次都不同的。把它们移到 user 消息里，就能在保留动态性的同时享受 cache 折扣。

**Summarization**：`SummarizationMiddleware`（`agent.py:53-112` 的 `_create_summarization_middleware()`）。当 token 数超过阈值时，触发独立 LLM 把旧消息压成摘要。带一个可插拔的 hook 机制——`memory_flush_hook` 会在 summarization 之前先 flush memory，避免有用的事实被压掉。

**Loop Detection**：`LoopDetectionMiddleware`（`agent.py:308-310`）。检测重复的 tool call（同 name 同 args 连续 N 次），强制结束循环。配合 `DanglingToolCallMiddleware`，处理 OpenAI 兼容模型对 `tool_call_id` 严格校验的场景——如果模型被中断，残留的 tool_call 会被 placeholder ToolMessage 补齐，避免下次调用 history 校验失败。`README.md:657` 把这个细节单独拎出来讲过。

### 1.4.5 Long-term Memory：跨会话的事实记忆

`README.md:659-665` 给出 memory 的承诺："Most agents forget everything the moment a conversation ends. DeerFlow remembers."

实现在 `packages/harness/deerflow/agents/memory/`。三个特点：

1. **per-user 隔离**：存储路径 `{base_dir}/users/{user_id}/memory.json`，与沙箱目录的隔离方式一致。
2. **debounced + async**：`MemoryMiddleware` 把对话推进队列，30s 后台批处理，不阻塞主流程。
3. **结构化事实**：不是塞一个对话历史，而是抽出 `category`（preference / knowledge / context / behavior / goal）+ `confidence` 的离散 fact，注入下次对话的 system prompt 时只取 top 15。

去重逻辑在 `agents/memory/updater.py`，commit `f76e4e35` 加的"normalized whitespace dedup"是一个典型的"工程微观取舍"——同一条事实因为前后空格差异被存两次，看起来是小问题，但跨 100 次会话之后 memory.json 会膨胀几十倍。第 11 章会专门分析这种"小但要命"的细节。

---

## 1.5 它解决了什么问题

把上面所有特性串起来，DeerFlow 解决的是同一个问题：**把 LLM agent 从 demo 变成可运维的产品**。

用四个维度对比就清楚了：

| 维度 | LangChain demo | DeerFlow harness |
|------|---------------|------------------|
| **多租户** | 全局共享 chain | per-user 目录、memory、sandbox |
| **流式** | invoke 返回 string | SSE 双路径（messages-tuple delta + values snapshot），见 `client.py` |
| **状态持久化** | 无 | LangGraph checkpointer + ThreadState |
| **可观测性** | print | LangSmith + Langfuse 双路 tracing，可同时启用 |
| **安全边界** | 直接 exec | Sandbox 抽象 + 虚拟路径 + Guardrail middleware |
| **入口** | Python REPL | Nginx + Gateway + IM Channels（Slack/Telegram/Feishu/WeCom/DingTalk/WeChat）|

最后一行尤其关键。`README.md:341-348` 列出了 6 个 IM channel，全部走 long-polling 或 WebSocket，**不需要公网 IP**。这个细节意味着 DeerFlow 真正考虑了"工程师在公司内网部署"的现实场景——而不是只考虑"我有一个公网域名"的理想化场景。

---

## 1.6 本书的读法

后面 16 章按"从内到外"的顺序展开：

```
第 2 章   系统拓扑（Nginx + Gateway + LangGraph）
─────────────────────────  外层入口
第 3-5 章   Agent 内核（三层 SDK / Middleware / ThreadState）
─────────────────────────  内核
第 6-8 章   工具与执行（Tool / Sandbox / Subagent）
─────────────────────────  执行能力
第 9 章   Skills
第 10 章  Model 层
第 11 章  Context 管理
─────────────────────────  扩展点
第 12 章  Runtime
第 13 章  安全
第 14 章  Channels & MCP
第 15 章  前端
第 16 章  工程实践（配置 / 测试 / 部署 / 可观测性）
第 17 章  设计哲学与工程取舍录
```

每章都会落到具体源码行号。如果你按顺序读，建议第 2 章读完之后**先翻第 17 章扫一遍取舍录**，再回头读细节——这样每个细节会落在一个更大的设计图里。

如果你只想解决具体问题，按上面的章节关键字索引（在 `book/SUMMARY.md` 里）跳读即可。

下一章我们进入系统拓扑：为什么 Nginx 必须存在？为什么 LangGraph 是嵌入而不是独立进程？为什么 langgraph.json 只有几行？
