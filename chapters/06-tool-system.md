# 第 6 章 工具体系：Built-in / Configured / MCP 三轨整合与 Tool Search

> **前置依赖章节**：第 4 章（Middleware 编排）、第 5 章（System Prompt 与 Skill 注入）
> **核心源码锚点**：`backend/packages/harness/deerflow/tools/__init__.py`、`tools/tools.py`、`tools/builtins/`、`tools/builtins/tool_search.py`、`agents/middlewares/deferred_tool_filter_middleware.py`、`config/tool_search_config.py`

如果一个 agent 系统的每条消息都要把所有工具的 JSON Schema 装进 system prompt，那这个系统在工具数量到 50+ 时就会崩溃——不是逻辑崩溃，而是 token 经济崩溃。一次 GPT-4o 调用、附带 80 个 MCP 工具的完整 schema，光是 tools 字段就能吃掉 8000～15000 token。这相当于每一轮对话都先付一笔"工具描述税"，且这笔税与对话内容毫无关系。

DeerFlow 的工具体系正是为了解决这个问题而被刻意"分层"。它把工具分成三个互不混淆的来源（内置 / 配置 / MCP），用一个统一的调度函数 `get_available_tools()` 把它们组装成一份扁平的 `BaseTool` 列表，再通过 Tool Search + Deferred Tool 机制把"声明"和"加载"解耦——agent 在 system prompt 里只看到工具的名字，真正用的时候再按需拉取 schema。

本章拆解这三件事。

## 6.1 三类工具来源：泾渭分明

DeerFlow 的所有工具按"来源"分成三类，每一类对应一种配置文件，写入和热更新的语义完全不同：

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Tool Sources（三轨）                          │
├──────────────────────────┬─────────────────────┬─────────────────────┤
│   Built-in（不可替换）    │   Configured        │      MCP            │
│   tools/builtins/        │   config.yaml       │  extensions_config  │
│   .json                  │                     │                     │
├──────────────────────────┼─────────────────────┼─────────────────────┤
│ present_files            │ bash                │ github              │
│ ask_clarification        │ read_file           │ filesystem          │
│ view_image (vision only) │ write_file          │ postgres            │
│ task (subagent)          │ str_replace         │ playwright          │
│ setup_agent / update_agent│ ls                 │ context7            │
│ skill_manage             │ web_search          │ ...                 │
│ tool_search              │ web_fetch           │                     │
│ invoke_acp_agent         │ image_search        │                     │
└──────────────────────────┴─────────────────────┴─────────────────────┘
                │                  │                       │
                └──────────────────┴───────────────────────┘
                                   ▼
                  ┌──────────────────────────────────┐
                  │       get_available_tools()       │
                  │   tools/tools.py:36              │
                  │  按 model / groups / subagent 调度 │
                  └──────────────────────────────────┘
```

**为什么必须分层？** 因为这三类工具的"生命周期"和"信任边界"完全不同：

- **Built-in 工具**直接以 Python 对象的形式从 `deerflow.tools.builtins` 引入（见 `tools/builtins/__init__.py:1-15`），任何配置都不能"关掉"它们之中最核心的几个（如 `present_files`、`ask_clarification`），因为 lead-agent 的中间件层依赖它们的存在——比如 `ClarificationMiddleware` 必须能拦截 `ask_clarification` 才能完成 interrupt。
- **Configured 工具**通过 `config.yaml` 的 `tools:` 段声明，每条 `ToolConfig` 给一个 `name`、一个 `group`、一个 `use`（指向 Python 变量路径，如 `deerflow.sandbox.tools:bash_tool`），由 `resolve_variable()` 反射加载（见 `tools/tools.py:65`）。这一类工具**可以热更新但需要重启 agent**，因为它们绑定在 sandbox / community 等内部模块里。
- **MCP 工具**从 `extensions_config.json` 读取，由 `langchain-mcp-adapters` 自动转 LangChain `BaseTool`，并用一个带 mtime 失效的全局缓存承载（见 `mcp/cache.py:31-53`）。这一类工具**真正支持运行时增删**——Gateway API 改 `extensions_config.json` 后，下一轮 `get_cached_mcp_tools()` 就检测到 mtime 变化并重建缓存。

把这三类混到同一个配置文件里看似简单，但会立刻丧失"内置不可替换"和"MCP 热更新"两个语义。DeerFlow 选择了一种更克制的拓扑：三个来源、一个调度函数、一个去重出口。

## 6.2 `get_available_tools` 调度逻辑

整个工具体系的入口是 `tools/tools.py:36` 的 `get_available_tools()`。它接受四个参数，按顺序回答四个问题：

```python
def get_available_tools(
    groups: list[str] | None = None,
    include_mcp: bool = True,
    model_name: str | None = None,
    subagent_enabled: bool = False,
    *,
    app_config: AppConfig | None = None,
) -> list[BaseTool]:
```

1. **`groups`**：当前 agent（默认 lead 或 custom agent）允许使用哪些 tool group？custom agent 的 `config.yaml` 可以写 `tool_groups: [bash, web]` 限制子集，参数沿着 `agents/lead_agent/agent.py:433` 一路传过来。
2. **`include_mcp`**：是否拉 MCP 工具。subagent 在 `task_tool.py:154-158` 调度时也会传这个参数，确保子代理也能看到 MCP 工具。
3. **`model_name`**：用来判断"该不该绑 `view_image` 工具"——只有 `supports_vision=True` 的模型才会拿到这个工具（`tools.py:101-103`）。
4. **`subagent_enabled`**：是否启用 `task` 工具，让当前 agent 能派遣子代理。subagent 自己被禁止再嵌套 subagent，所以 `task_tool.py:158` 强制把这个值设成 `False`。

调度函数的执行流程一共做了七件事，按代码顺序：

1. 从 `app_config.tools` 拿到全部 `ToolConfig`，按 `groups` 过滤（`tools.py:59`）。
2. 如果当前是 `LocalSandboxProvider` 且 host bash 未显式开启，剔除所有 host bash 类型的工具（`tools.py:62-63`、配合 `sandbox/security.py`）。
3. 反射加载剩余工具，并对"配置 name 与对象 .name 不一致"发出 warning（`tools.py:65-78`）——这是 issue #1803 的根因防御代码，避免 LLM 看到的名字和路由的名字漂移。
4. 拷贝 `BUILTIN_TOOLS`（即 `present_files` + `ask_clarification`），按需追加 `skill_manage_tool`（如果 `skill_evolution.enabled`）、subagent 的 `task` 工具、视觉模型的 `view_image_tool`。
5. 按 `extensions_config.json` 拉 MCP 工具的缓存。
6. 如果 `tool_search.enabled = True`，把 MCP 工具注册到 `DeferredToolRegistry`，并把 `tool_search` 这个 meta tool 加到内置工具列表（`tools.py:126-135`）——这是 6.4 节的重点。
7. 按 ACP 配置追加 `invoke_acp_agent` 工具（`tools.py:142-156`）。

最后 `tools.py:163-174` 做一遍按 `name` 去重的合并：**配置工具优先级最高，然后是内置，再是 MCP，再是 ACP**。重名时后来的会被丢弃并打 warning。这个优先级顺序相当于宣布："如果你在 `config.yaml` 里定义了一个名为 `web_search` 的工具，它就压过任何 MCP 服务器提供的同名工具"——一种以本地配置为权威源的设计选择。

## 6.3 内置工具一览

内置工具不只是"工具"，它们承担着 agent 协议的关键钩子。每一个的存在都对应着一段中间件逻辑或一个产品语义。

**`present_file_tool`**（`tools/builtins/present_file_tool.py`）——把 `/mnt/user-data/outputs` 下的文件公开给前端渲染。它返回一个 LangGraph `Command`，用 `merge_artifacts` reducer 把路径合并到 `state.artifacts`（见第 4 章 ThreadState 一节）。值得注意的是它**强制限制路径必须落在 outputs 目录下**（`present_file_tool.py:75-78`），既阻止把 workspace 里的中间文件意外暴露给用户，也阻止越权访问其他线程的物理路径。

**`view_image_tool`**（`tools/builtins/view_image_tool.py`）——把 `/mnt/user-data/{workspace,uploads,outputs}` 下的图片读成 base64 后写入 `state.viewed_images`。它本身不直接把 base64 塞进 LLM 上下文——那是 `ViewImageMiddleware` 在下一次 LLM 调用前注入的（middleware 顺序见第 4 章）。这条工具与中间件的"两段式"协作避免了在 ToolMessage 里塞超大 base64 字段污染 checkpoint。

**`ask_clarification_tool`**（`tools/builtins/clarification_tool.py`）——一个**几乎没有实现**的工具：它的函数体只有一行 `return "Clarification request processed by middleware"`（`clarification_tool.py:55`）。真正的逻辑在 `ClarificationMiddleware`，它会拦截这个工具调用并通过 `Command(goto=END)` 中断图执行，把问题抛给前端。这是 DeerFlow 用工具机制承载"用户交互"的典型样例：工具的本职是声明 schema，让 LLM 学会调用；行为则归并到中间件。

**`task_tool`**（`tools/builtins/task_tool.py`）——subagent 入口，本章只点到为止：它在被调用时会构造一个 `SubagentExecutor` 异步跑子代理，自己用 5 秒间隔轮询直到完成（`task_tool.py:194-264`），并通过 `get_stream_writer()` 把 `task_started` / `task_running` / `task_completed` 等事件 push 到 SSE 流。第 8 章会详细拆这条链路。

**`setup_agent`**（`tools/builtins/setup_agent_tool.py`）——只在 bootstrap 流程绑定。当用户第一次创建一个 custom agent 时，agent 通过这个工具把 `SOUL.md` 和 `config.yaml` 写到 `users/{user_id}/agents/{agent_name}/` 目录下（见 `setup_agent_tool.py:42-69`）。注意它的 user_id 来源——`runtime.context["user_id"]` 优先，否则回退到 `get_effective_user_id()`——这是为了在多租户隔离下保证一个用户创建的 agent 不会污染另一个用户的目录。

**`update_agent`**（`tools/builtins/update_agent_tool.py`）——只在已存在的 custom agent 聊天里绑定（`runtime.context["agent_name"]` 不为空且 `is_bootstrap=False`）。它支持部分字段更新（`soul/description/skills/tool_groups/model`），并且**写入是两阶段的**：先把所有要写的内容暂存到同目录的 `.tmp` 文件，全部成功后才用 `Path.replace` 原子地切换（`update_agent_tool.py:179-221`）。这种 staged 写入避免了 SOUL.md 写一半失败导致 config.yaml 已经被改的不一致状态——典型的"agent 自我修改"场景下的事务保护。

**`tool_search`**（`tools/builtins/tool_search.py`）——meta tool，专门用来从 deferred 注册表里按需拉取工具 schema，下一节详细讲。

**`skill_manage_tool`**（`tools/skill_manage_tool.py`）——让 agent 自己在 `skills/custom/` 目录里创建、修改、删除 skill 文件。它有一个安全扫描器钩子 `scan_skill_content`（`skill_manage_tool.py:53-59`），对 `block` 决策抛错；对 `scripts/` 路径下的内容更严格——只有扫描器返回 `allow` 才允许写。它还会在每次写入后调用 `refresh_skills_system_prompt_cache_async()` 刷新 system prompt 缓存，让新写的 skill 在下一轮对话立即可用。

**`invoke_acp_agent_tool`**（`tools/builtins/invoke_acp_agent_tool.py`）——通过 [Agent Client Protocol](https://github.com/zed-industries/agent-client-protocol) 调用外部 agent。它会按 `acp_agents` 配置 spawn 一个子进程（如 codex-acp），把当前线程的 MCP 服务器配置以 ACP 协议格式重新组装后传给子进程，并把子进程返回的 text block 累积成最终结果。每个 ACP 调用使用线程隔离的 `acp-workspace/` 目录（`invoke_acp_agent_tool.py:39-50`）——和 sandbox 一样按线程隔离。

## 6.4 Tool Search 与 Deferred Tool：本章工程亮点

### 问题

回到本章开头那一笔"工具描述税"。当 `extensions_config.json` 里启用了 8 个 MCP 服务器、累计暴露 80 个工具时，每一次 LLM 调用的 prompt 都要带这 80 个工具的完整 schema。即使 LLM 只用其中 1 个，也得付全额。更糟的是，工具列表越长，模型选错工具的概率越高——这是已被多次复现的"工具空间膨胀降智"现象。

### 解法：把"声明"与"加载"解耦

DeerFlow 的解法非常工程化：

1. **声明阶段**：所有 deferred 工具的"名字 + 一句话描述"出现在 system prompt 里（一段 `<available-deferred-tools>` 区块），LLM 知道这些工具存在。
2. **按需获取阶段**：LLM 通过调用 `tool_search(query="...")` 这个 meta tool，传入关键词或 `select:tool1,tool2` 形式，拿回最多 5 个匹配工具的完整 OpenAI function schema。
3. **调用阶段**：被 search 命中的工具被"提升"（promote），从 deferred 注册表里移除，下一轮 LLM 调用时它们的 schema 才会真正出现在 `bind_tools()` 里，模型才能调用它们。

整个流程被三个组件协同实现：

```
                    ┌─────────────────────┐
                    │  System Prompt      │
                    │  <available-        │
                    │   deferred-tools>   │
                    │   - github_search   │
                    │   - filesystem_read │
                    │   - postgres_query  │
                    │   - ...             │
                    └─────────────────────┘
   ① 声明                       │
                                ▼
                    ┌─────────────────────┐
                    │  LLM call            │
                    │  bind_tools 中只有：  │
                    │  - present_files    │
                    │  - tool_search      │  ← 这是 meta tool
                    │  - ...              │
                    │  （deferred 全被过滤）│
                    └─────────────────────┘
                                │
   ② 按需获取                    ▼ tool_search("github commits")
                    ┌─────────────────────┐
                    │ DeferredToolRegistry│
                    │  .search()          │
                    │  → 命中 5 条        │
                    │  → 返回完整 schema   │
                    │  → promote 这 5 条  │
                    └─────────────────────┘
                                │
   ③ 调用                       ▼ 下一轮 LLM call
                    ┌─────────────────────┐
                    │  bind_tools 现在含： │
                    │  - present_files    │
                    │  - tool_search      │
                    │  - github_search ✓  │  ← 已 promote
                    │  - github_commits ✓ │
                    │  - ...              │
                    └─────────────────────┘
```

### 实现：DeferredToolRegistry + Filter Middleware

`DeferredToolRegistry`（`tools/builtins/tool_search.py:39-125`）是一个非常薄的容器。它存 `DeferredToolEntry(name, description, tool)`，提供三种查询语法（与 Claude Code 对齐）：

```python
# 1) 精确选择（最常用）
registry.search("select:Read,Edit,Grep")
# 2) 关键词必须出现在 name 中，剩余词排序
registry.search("+slack send_message")
# 3) 一般正则匹配 name + description
registry.search("notebook jupyter")
```

注册表用 `contextvars.ContextVar` 持有，**而不是模块级全局**（`tool_search.py:145`）——这是为了让 asyncio 并发的多个请求各自持有独立注册表。如果用全局变量，一个请求 promote 了 GitHub 工具会立刻影响另一个请求，污染对方的 LLM 上下文。

`tool_search` 工具本身就两段（`tool_search.py:164-202`）：

```python
matched_tools = registry.search(query)
tool_defs = [convert_to_openai_function(t) for t in matched_tools[:MAX_RESULTS]]
registry.promote({t.name for t in matched_tools[:MAX_RESULTS]})
return json.dumps(tool_defs, indent=2, ensure_ascii=False)
```

返回的 JSON 直接是 OpenAI function calling 标准 schema——模型协议无关，所有支持 function calling 的 LLM 都能解析。

真正"把 schema 从 LLM 视野里挡掉"的是 `DeferredToolFilterMiddleware`（`agents/middlewares/deferred_tool_filter_middleware.py`）。它实现了两个钩子：

- **`wrap_model_call`**：在 LLM 调用前，从 `request.tools` 里剔除所有还在 deferred 注册表里的工具（`deferred_tool_filter_middleware.py:34-47`）。`ToolNode` 仍然持有这些工具用来路由，但 LLM 看不到它们的 schema。
- **`wrap_tool_call`**：作为防御性兜底——如果 LLM 通过某种方式（缓存、幻觉）调用了一个还没 promote 的 deferred 工具，中间件会返回一条 `ToolMessage(status="error")`，提示模型"先调 tool_search 再 retry"（`deferred_tool_filter_middleware.py:49-69`）。

这种"显示视图 = 实际工具集 - deferred"的差分，恰好把 deferred 注册表的状态变成了一个"逐步揭示"的过程——agent 在对话中逐步认识自己有哪些工具，每次只暴露真正用到的那一小部分。

### 一段实际样例

启用配置：

```yaml
# config.yaml
tool_search:
  enabled: true
```

`extensions_config.json` 里启用 PostHog（90+ 工具）、Linear（40+ 工具）、GitHub MCP。`get_available_tools()` 跑完后，`bind_tools` 实际收到的工具只有：

```
present_files, ask_clarification, view_image, tool_search
（4 个内置 + 配置工具，MCP 全部 deferred）
```

system prompt 多出一段：

```
<available-deferred-tools>
- mcp__posthog__insight-create: Create an insight in PostHog
- mcp__posthog__query-run: Run an arbitrary HogQL query
- mcp__linear__get_issue: Get a Linear issue by id
- mcp__github__create_pr: Create a pull request on GitHub
- ... (130+ 行)
</available-deferred-tools>
```

LLM 想查 PostHog 趋势，会先调用：

```json
{"name": "tool_search", "arguments": {"query": "+posthog insight trend"}}
```

返回 5 个最匹配的工具的完整 schema（含 `parameters.properties` 详细字段说明），下一轮 LLM 才会发出 `mcp__posthog__insight-create` 调用。

**换算一下成本**：130+ 工具的 schema 大约 18000 token；`tool_search` 描述本身约 220 token；deferred 名字 + 一句话描述合计约 3500 token。对于 95% 不需要碰这些工具的对话，prompt 立省约 14000 token——按 GPT-4o input \$5/M 算，每 1000 轮对话能省下 \$70。这种节省在多租户、长会话场景下会指数放大。

## 6.5 MCP 工具集成（细节留给下一章）

MCP 工具进入 DeerFlow 的路径是：`extensions_config.json` → `MultiServerMCPClient` → `langchain-mcp-adapters` 转换 → 缓存为 `BaseTool` 列表。

整个 MCP 子系统的设计要点（详见第 11 章）：

- **缓存**（`mcp/cache.py`）：`_mcp_tools_cache` 模块级全局 + `_cache_initialized` 标志 + `_config_mtime` 文件 mtime 跟踪。`_is_cache_stale()` 在每次 `get_cached_mcp_tools()` 时检查 mtime——Gateway API 改完 `extensions_config.json` 后，下一次拉取工具时缓存自动失效重建（`mcp/cache.py:31-53`）。
- **懒加载**：第一次调用 `get_cached_mcp_tools()` 才真正连 MCP server。在 LangGraph Studio（已经有 running event loop）或同步上下文里，缓存层会把异步初始化派到独立线程跑（`mcp/cache.py:104-128`）。
- **触发时机**：MCP 工具列表只在 agent build 时拉取一次。同一个 agent 实例的整个会话期间不会重新拉，除非 mtime 变了或显式 `reset_agent()`。

第 11 章会详细拆 OAuth token endpoint 流、stdio/sse/http 三种 transport、以及 Gateway API 改 MCP 配置如何通过文件 mtime 跨进程传播。

## 6.6 Sandbox 工具：配置驱动的内置工具

`bash`、`read_file`、`write_file`、`str_replace`、`ls` 这五个工具来自 `sandbox/tools.py`，它们看起来像"内置"，但实际上是**配置工具**——在 `config.yaml` 的 `tools:` 段里通过 `use: deerflow.sandbox.tools:bash_tool` 这样的引用绑定。这个细节有两层意义：

1. **可禁用**：删掉 `config.yaml` 里的 `bash` 条目，agent 就拿不到 bash 工具。这对"只读 agent"或"web 限定 agent"很重要。
2. **可分组**：通过 `group: bash` 让 custom agent 用 `tool_groups: [bash]` 一键打开整组工具。

这套机制配合 `LocalSandboxProvider` 的 host bash 安全检查（`tools.py:62-63` 调用 `is_host_bash_allowed()`）——本地沙箱默认禁用 host bash 工具，除非用户在配置里显式 opt-in。**这是一种"语义 in 配置、安全 in 代码"的双重门**：配置层声明意图，代码层强制规则。详细机制留给第 7 章 Sandbox 章节展开。

## 6.7 工具与 Skill / Agent 的三角关系

工具不是独立存在的。它会被两层正交的过滤器进一步收紧：

```
get_available_tools()
        │
        │ groups=agent_config.tool_groups   ← 第一层：custom agent 的 tool_groups
        ▼
    [候选工具集]
        │
        │ filter_tools_by_skill_allowed_tools()
        │   ↑
        │   skills 的 allowed-tools 字段     ← 第二层：skill 的 allowed-tools
        ▼
    [LLM 实际看到的工具集]
```

**第一层（tool_groups）** 在 `agents/lead_agent/agent.py:433` 调度，由 custom agent 的 `config.yaml` 决定。比如一个 "writing-only" agent 可以声明 `tool_groups: [filesystem, present]`，把 bash 整组屏蔽。subagent 在 `task_tool.py:147` 通过 metadata 继承父 agent 的 tool_groups 设置——这是为了让 "general-purpose" subagent 不会因为换上下文就突然能用 host bash。

**第二层（skill 的 allowed-tools）** 在 `agents/lead_agent/agent.py:418` 与 `subagents/executor.py:323` 调度，由 `filter_tools_by_skill_allowed_tools()`（`skills/tool_policy.py:39-44`）执行。这一层逻辑很微妙：

- 如果**没有任何 skill** 声明 `allowed-tools` 字段，返回完整列表（legacy allow-all）。
- **只要有一个 skill** 声明了 `allowed-tools`，结果就变成所有声明字段的并集——**没有声明这个字段的 legacy skill 不再贡献工具**（`tool_policy.py:29-36`）。

这个语义初看反直觉，但正是它让"显式声明优先"这条原则成立：一旦有 skill 站出来明确说"我只用这 5 个工具"，整个工具集就跟着收紧到声明的范围。否则，写好的 skill 安全策略会被一个没声明字段的旧 skill 整体短路。

## 6.8 工程启示

走到这里，三轨整合 + Tool Search 这条主线背后的设计哲学已经很清楚：

1. **工具是 prompt cost 的核心成本，必须有按需机制**。Tool Search 的本质不是"让 LLM 检索工具"，而是"把工具描述从一次性加载变成多次小批量加载"——相当于给 prompt 加了一层 lazy import。这个机制可以泛化到任何"声明数量 >> 使用数量"的场景：长 list 的 enum、众多的 sub-skill、海量的文档片段。
2. **三类来源不能混为一体，否则配置语义崩塌**。如果 MCP 工具直接写到 `config.yaml`，就丢失了运行时增删能力；如果 sandbox 工具变成内置硬编码，就丢失了 tool_groups 的可选性；如果内置工具被允许从配置移除，中间件就会随时崩盘。DeerFlow 用三个文件、一个调度函数、严格的优先级，把这三种语义清晰地分开。
3. **工具定义是 schema，工具行为可以归到中间件**。`ask_clarification` 是最极端的样例——它的"实现"只有一行 placeholder，真正的拦截逻辑在 middleware。这个模式让"中断 / 异步 / 状态写回"等无法用纯函数表达的能力，能干净地以 tool 的形式呈现给 LLM。
4. **去重要明确优先级**。`tools.py:163-174` 的去重顺序——Configured > Built-in > MCP > ACP——是一个被显式写下的合同。任何想覆盖默认行为的人都知道改哪一层。重名工具会打 warning，让漂移立即可见。
5. **隔离是上下文变量而不是全局**。Deferred 注册表用 `ContextVar` 而不是模块级 dict，这一行代码差异在并发场景下意味着"会污染" vs "不会污染"。所有"当前请求专属状态"都应该考虑 `ContextVar`，特别是在 LangGraph 这种本身就跑在 asyncio 之上的运行时里。

这一章只是工具体系的"组装层"。下一章（第 7 章）会深入到工具最重的一类——sandbox 工具——看 `bash`、`read_file` 这些日常工具是如何在虚拟路径、进程隔离、并发锁、跨用户隔离之间保持一致性的。
