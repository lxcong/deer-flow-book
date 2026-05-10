# 第 3 章　三层 SDK：DeerFlowClient / make_lead_agent / create_deerflow_agent

> **前置依赖章节**：第 1 章（harness 概念）、第 2 章（Gateway 与 LangGraph 边界）
>
> **核心源码锚点**：
> - `backend/packages/harness/deerflow/client.py`
> - `backend/packages/harness/deerflow/agents/lead_agent/agent.py`
> - `backend/packages/harness/deerflow/agents/factory.py`
> - `backend/packages/harness/deerflow/agents/features.py`
> - `backend/docs/rfc-create-deerflow-agent.md`
> - `backend/tests/test_harness_boundary.py`
> - `backend/tests/test_create_deerflow_agent.py`

写一个 LLM Agent SDK 的人，迟早会遇到一个尴尬：**你的"内部生产工厂"和"用户友好 API"是同一个函数吗？** 答案几乎永远是"不是"，但很多项目在这一步偷懒，把 internal factory 直接 export 出去，留下两类用户都不满意的烂摊子——希望"开箱即用"的人嫌你"必须配三个 YAML 文件才能跑"，希望"完全自定义"的人嫌你"模块全是文件 I/O，无法在 Jupyter 里嵌入"。

DeerFlow 的解决方式，是把"配置驱动"与"参数驱动"两种工厂物理分离，再在最外层套一个统一的 `DeerFlowClient`。本章拆解这套三层架构：它不是过度抽象，而是为不同的 caller 提供不同的 contract。

## 3.1 问题陈述：为什么需要三层 API

我们先把"只有一层 API"的三种朴素方案试一遍，看它们各自卡在哪里。

### 方案 A：直接暴露 `langchain.agents.create_agent`

LangChain 的 `create_agent(model, tools, middleware, system_prompt, state_schema, ...)` 是 LangGraph 编译图的最底层原语。它什么都不假定：你传 model、tools、middleware list 进去，它返回一个 `CompiledStateGraph`。

它的问题不在 API 本身，而在"什么都不假定"——

- DeerFlow 有 14~18 个 middleware 需要按特定顺序拼装，其中 ThreadData → Uploads → Sandbox 是硬依赖，ClarificationMiddleware 必须永远是最后一个（详见第 4 章）。让 SDK 用户自己拼这条链，等于把生产复杂度直接丢回去。
- DeerFlow 的 ThreadState 有自定义 reducer（`merge_artifacts`、`merge_viewed_images`），不是默认 `AgentState`。
- Tools 集合需要从 config-defined / MCP / built-in / subagent 四个来源合并，再按 `subagent_enabled` / 模型 vision 能力做条件注入。

让用户面对 `create_agent`，相当于让买车的人面对发动机和变速箱——能装出能跑的车，但显然不是产品形态。

### 方案 B：直接暴露 `make_lead_agent`

这是 LangGraph 在 `backend/langgraph.json` 里注册的图工厂。看起来很简单：

```python
def make_lead_agent(config: RunnableConfig):
    """LangGraph graph factory; keep the signature compatible with LangGraph Server."""
    runtime_config = _get_runtime_config(config)
    runtime_app_config = runtime_config.get("app_config")
    return _make_lead_agent(config, app_config=runtime_app_config or get_app_config())
```

源码：`backend/packages/harness/deerflow/agents/lead_agent/agent.py:343-347`。

但 RFC 的第一段就把它的代价点破了：

> 当前 harness 的唯一公开入口是 `make_lead_agent(config: RunnableConfig)`。它内部：
>
> ```
> make_lead_agent
>   ├─ get_app_config()          ← 读 config.yaml
>   ├─ _resolve_model_name()     ← 读 config.yaml
>   ├─ load_agent_config()       ← 读 agents/{name}/config.yaml
>   ├─ create_chat_model(name)   ← 读 config.yaml（反射加载 model class）
>   ├─ get_available_tools()     ← 读 config.yaml + extensions_config.json
>   ├─ apply_prompt_template()   ← 读 skills 目录 + memory.json
>   └─ _build_middlewares()      ← 读 config.yaml（summarization、model vision）
> ```
>
> **6 处隐式 I/O** — 全部依赖文件系统。如果你想把 `deerflow-harness` 当 Python 库嵌入自己的应用，你必须准备 `config.yaml` + `extensions_config.json` + skills 目录。这对 SDK 用户是不可接受的。
>
> — `backend/docs/rfc-create-deerflow-agent.md`

这段话是整个三层设计的逻辑起点。`make_lead_agent` 的签名是 `(config: RunnableConfig)`，**它甚至不接收 model、tools 这些显式参数**。它从 `RunnableConfig` 里挖出 `model_name`、`thinking_enabled`、`is_plan_mode` 这些 runtime 开关（见 `agent.py:355-365`），然后**所有其它依赖都从全局 config singleton 里取**。

为什么会这样？因为它服务于一个非常具体的 caller：LangGraph Server。LangGraph 在每次新建图实例时调用 `make_lead_agent(config)`，把请求级的 `RunnableConfig` 传进去，期待你返回一个 `CompiledStateGraph`。这个签名不是 DeerFlow 自己设计的，是 LangGraph 强制要求的。

工程上的取舍很清晰：要么修改 `make_lead_agent` 签名（与 LangGraph 接口断裂），要么承认它"配置驱动"的本性，专门设计另一层 API 服务于"参数驱动"的 SDK 用户。DeerFlow 选了后者。

### 方案 C：DeerFlowClient 包一切

`DeerFlowClient` 是面向终端用户的——它提供 `chat()`、`stream()`、加上一堆 `list_models()`、`upload_files()`、`get_memory()` 等管理 API。这层是**终态**，必须存在。问题只是它内部应该调谁。

直接在 Client 里写"配置 + 参数"的混合工厂逻辑？那 Client 自己就成了上面 A+B 两难的合体。所以 RFC 给出的对比表把三者职责切得很清：

| | `langchain.create_agent` | `make_lead_agent` | `DeerFlowClient`（增强后） |
|---|---|---|---|
| 定位 | 底层原语 | 内部工厂 | **唯一公开 API** |
| 配置来源 | 纯参数 | YAML 文件 | **参数优先，config fallback** |
| 内置能力 | 无 | Sandbox/Memory/Skills/Subagent/... | **按需组合 + 管理 API** |
| 用户接口 | `graph.invoke(state)` | 内部使用 | **`client.chat("hello")`** |
| 适合谁 | 写 LangChain 的人 | 内部使用 | **所有 DeerFlow 用户** |

— `backend/docs/rfc-create-deerflow-agent.md`

注意中间留下的"工厂层空缺"——`make_lead_agent`（YAML 驱动）和 `langchain.create_agent`（什么都不假定）之间，缺一层"DeerFlow 风格但纯参数"的工厂。这就是 `create_deerflow_agent` 的位置。

## 3.2 三层架构图与职责切分

```
    ┌──────────────────────┐
    │   DeerFlowClient     │  ← 唯一公开 API（chat/stream + 管理）
    └──────────┬───────────┘
    ┌──────────▼───────────┐
    │   make_lead_agent    │  ← 内部：配置驱动工厂
    └──────────┬───────────┘
    ┌──────────▼───────────┐
    │  create_deerflow_agent   │  ← 内部：纯参数工厂
    └──────────┬───────────┘
    ┌──────────▼───────────┐
    │ langchain.create_agent│  ← 底层原语
    └──────────────────────┘
```

— `backend/docs/rfc-create-deerflow-agent.md` §2

每一层只对它**正下方那一层**负责。这意味着：

- `DeerFlowClient` 不需要知道 LangChain 的 `create_agent` 长什么样；
- `make_lead_agent` 不需要知道 `DeerFlowClient` 的 chat/stream 接口；
- `create_deerflow_agent` 不读任何配置文件，但内部仍然知道 DeerFlow 的 middleware 编排规则。

这种"上层只调下一层"的纪律，是这套架构能继续演化的前提——RFC 第 7 节明确写了一个三阶段的迁移路径：**Phase 1 实现 `create_deerflow_agent` 但不动 client；Phase 2 把 `make_lead_agent` 改成 `create_deerflow_agent` 的薄壳；Phase 3 才稳定 SDK 文档**。如果分层没切干净，这种渐进重构就不可能成立。

## 3.3 DeerFlowClient：唯一公开 API

打开 `backend/packages/harness/deerflow/client.py:114-143`，看 `DeerFlowClient.__init__` 当前的入参：

```python
def __init__(
    self,
    config_path: str | None = None,
    checkpointer=None,
    *,
    model_name: str | None = None,
    thinking_enabled: bool = True,
    subagent_enabled: bool = False,
    plan_mode: bool = False,
    agent_name: str | None = None,
    available_skills: set[str] | None = None,
    middlewares: Sequence[AgentMiddleware] | None = None,
):
```

注意几件事：

1. **所有参数都有默认值**。你可以无参构造 `DeerFlowClient()`，等于"读 config.yaml 跑现有行为"。这是 RFC 反复强调的"向前兼容"约束——已经在生产里 `client = DeerFlowClient()` 的代码不能因为 SDK 演进而坏掉。
2. **`config_path` 不传就走默认路径解析**（`DEER_FLOW_CONFIG_PATH` → `./config.yaml` → `../config.yaml`）。
3. **`middlewares` 已经存在但是"追加"语义**——不是 RFC 中规划的 `extra_middleware` + `RuntimeFeatures` 三参数模式，而是 Phase 1 的过渡形态。

RFC 描绘的最终形态是这样：

```python
client = DeerFlowClient(
    config={...},                    # 覆盖 config.yaml 任意 key
    features=RuntimeFeatures(...),   # 替换内置 middleware 实例
    extra_middleware=[...],          # 追加用户 middleware
)
```

— `backend/docs/rfc-create-deerflow-agent.md` §3.1

但 RFC 第 7 节同样诚实地标注了 "Phase 2（#1380）"才会落地。当前 `client.py` 还是用 `middlewares` 一参支撑，等价于将来三参里的 `extra_middleware`。这种 **"先把架构骨架立起来，后逐步把 API 表面对齐 RFC"** 的节奏，才是真实工程项目里推动一项跨层改造的方式——不是一个 PR 改完所有调用点。

### sync 接口：一个被反复辩护的设计

`client.chat()` 和 `client.stream()` 都是同步方法。`stream()` 返回 `Generator[StreamEvent, None, None]`，不是 `AsyncIterator`。这与 Gateway 内部的 `run_agent`（`async def`，用 `agent.astream()`）形成强烈对比。

`client.py:521-551` 的 docstring 把这件事讲得很白：

> Why not reuse Gateway's `run_agent`?
>
> Gateway (`runtime/runs/worker.py`) has a complete streaming pipeline: `run_agent` → `StreamBridge` → `sse_consumer`. It looks like this client duplicates that work, but the two paths serve different audiences and **cannot** share execution:
>
> - `run_agent` is `async def` and uses `agent.astream()`; this method is a sync generator using `agent.stream()` so callers can write `for event in client.stream(...)` without touching asyncio.

这段文字背后的用户画像很清晰：**Jupyter Notebook 里的研究员、CLI 脚本作者、LangChain 入门用户**。这些人不写 `asyncio.run()`，他们写 `for event in client.stream("hello"):`。如果你强迫他们走 async 路径，门槛立刻高一层。Gateway 那边因为天生跑在 FastAPI 事件循环里，async 是正确选择；但 SDK 用户没有事件循环。两条路径的外形差异，本质上是用户画像不同。

第 14 章会再次回到这条分流的 RFC（《设计哲学与工程取舍录》也会引用），现在只需要记住：**API 层的同步 / 异步选择是用户画像决定的，不是工程偏好决定的**。

## 3.4 make_lead_agent：配置驱动工厂

回到 `backend/packages/harness/deerflow/agents/lead_agent/agent.py`。`_make_lead_agent` 函数（第 350 行起）是 6 处隐式 I/O 的真正发生地：

```python
def _make_lead_agent(config: RunnableConfig, *, app_config: AppConfig):
    from deerflow.tools import get_available_tools
    from deerflow.tools.builtins import setup_agent, update_agent

    cfg = _get_runtime_config(config)
    resolved_app_config = app_config

    thinking_enabled = cfg.get("thinking_enabled", True)
    reasoning_effort = cfg.get("reasoning_effort", None)
    requested_model_name: str | None = cfg.get("model_name") or cfg.get("model")
    is_plan_mode = cfg.get("is_plan_mode", False)
    subagent_enabled = cfg.get("subagent_enabled", False)
    max_concurrent_subagents = cfg.get("max_concurrent_subagents", 3)
    is_bootstrap = cfg.get("is_bootstrap", False)
    agent_name = validate_agent_name(cfg.get("agent_name"))

    agent_config = load_agent_config(agent_name) if not is_bootstrap else None
    available_skills = _available_skill_names(agent_config, is_bootstrap)
    agent_model_name = agent_config.model if agent_config and agent_config.model else None

    model_name = _resolve_model_name(requested_model_name or agent_model_name, app_config=resolved_app_config)
    model_config = resolved_app_config.get_model_config(model_name)
```

看 RuntimeConfig 解出来的开关有多少种：

| 配置 key | 来源 | 用途 |
|---------|-----|-----|
| `thinking_enabled` | request | 模型扩展思考 |
| `reasoning_effort` | request | OpenAI o-series 推理力度 |
| `model_name` / `model` | request | 选择模型（与 agent_config.model fallback） |
| `is_plan_mode` | request | 启用 TodoMiddleware |
| `subagent_enabled` | request | 启用 task 工具 |
| `max_concurrent_subagents` | request | 子 agent 并发上限 |
| `is_bootstrap` | request | bootstrap mode（绑 setup_agent） |
| `agent_name` | request | 选择自定义 agent（影响 SOUL.md / 工具组） |

这些都是**请求级**开关——同一个 LangGraph Server 进程要服务无数个请求，每次 `RunnableConfig.configurable` 不一样。`make_lead_agent` 因此不能在启动时就把 agent 编译完，必须每次请求重建（实际有缓存机制，详见第 12 章）。

这就是为什么 LangGraph factory 必须接 `RunnableConfig` 而不是 `(model, tools, middleware)`。`RunnableConfig` 是 LangGraph 的"请求上下文"载体，承载着这套 8 个开关穿过整个 graph。如果你换签名，LangGraph Server 就接不上你了。

### bootstrap 与 custom agent：把"分支"塞进同一个 factory

`agent.py:413-446` 体现了这个 factory 的另一个特性——**它要在一个签名下处理三类调用**：

1. **bootstrap mode**（`is_bootstrap=True`）：minimal prompt + 绑 `setup_agent` 工具，用于第一次创建自定义 agent；
2. **custom agent**（`agent_name` 非空）：加载该 agent 的 SOUL.md / config.yaml + 绑 `update_agent` 工具；
3. **default lead agent**（两者都不给）：标准行为。

如果你把这段逻辑搬到 SDK 用户面前，他们必须先理解 bootstrap 是干嘛的、custom agent 怎么注册、`load_agent_config` 在读哪个目录。这就是为什么 RFC 不把 `make_lead_agent` 直接 export——**它的复杂度与"自定义 agent 生命周期"耦合，但 SDK 用户根本不关心生命周期，他们就是要个能 chat 的对象**。

## 3.5 create_deerflow_agent：纯参数工厂

`backend/packages/harness/deerflow/agents/factory.py:61-147` 给出 RFC §3.2 描绘的中间层：

```python
def create_deerflow_agent(
    model: BaseChatModel,
    tools: list[BaseTool] | None = None,
    *,
    system_prompt: str | None = None,
    middleware: list[AgentMiddleware] | None = None,
    features: RuntimeFeatures | None = None,
    extra_middleware: list[AgentMiddleware] | None = None,
    plan_mode: bool = False,
    state_schema: type | None = None,
    checkpointer: BaseCheckpointSaver | None = None,
    name: str = "default",
) -> CompiledStateGraph:
    ...
```

注意三件事：

1. **签名第一个参数是 `model: BaseChatModel`，不是 `model_name: str`**。这意味着调用者已经自己 `create_chat_model()` 完毕，工厂不读 config.yaml 决定用哪个模型。
2. **`tools` 是 `list[BaseTool] | None`，不是 group 名称**。同样不读 `config.yaml` 的 `tools[]` 段。
3. **没有 `RunnableConfig` 参数**——这是与 `make_lead_agent` 最显眼的差异。所有 runtime 开关（`plan_mode`、`features.memory` 等）都变成显式 kwargs。

工厂体内的 docstring 写得直白（`factory.py:1-11`）：

> Pure-argument factory for DeerFlow agents.
>
> `create_deerflow_agent` accepts plain Python arguments — no YAML files, no global singletons. It is the SDK-level entry point sitting between the raw `langchain.agents.create_agent` primitive and the config-driven `make_lead_agent` application factory.
>
> Note: the factory assembly itself is config-free, but some injected runtime components (e.g. `task_tool` for subagent) may still read global config at invocation time. Full config-free runtime is a Phase 2 goal.

最后一句 caveat 体现工程项目的诚实：**"装配过程不读 config，但被装配的组件可能仍然在调用时读 config"**——比如 TitleMiddleware 内部还会去 `get_title_config()`，SandboxMiddleware 还要 `get_sandbox_provider()`。RFC §6 把这些 Phase 1 限制列了一张表，并明确 Phase 2 用 `TitleOptions(model=...)`、`MemoryOptions(...)` 等参数对象逐个解耦。这就是渐进重构的样子——你不可能在一个 PR 里把 14 个 middleware 全去除全局依赖。

### RuntimeFeatures：把 middleware 变成可注入开关

`features.py:14-34` 定义了 `RuntimeFeatures`，是这层 API 的关键：

```python
@dataclass
class RuntimeFeatures:
    sandbox: bool | AgentMiddleware = True
    memory: bool | AgentMiddleware = False
    summarization: Literal[False] | AgentMiddleware = False
    subagent: bool | AgentMiddleware = False
    vision: bool | AgentMiddleware = False
    auto_title: bool | AgentMiddleware = False
    guardrail: Literal[False] | AgentMiddleware = False
    loop_detection: bool | AgentMiddleware = True
```

每个字段三态：

| 取值 | 语义 |
|------|------|
| `False` | 关闭该 middleware |
| `True` | 用内置默认实现 |
| `AgentMiddleware` 实例 | 用你的实现替换 |

这种 "bool | Instance" 的 union 类型，是 RFC §2 第 3 条原则的精确翻译——"合理默认值：`sandbox=True` 等价于 `sandbox=LocalSandboxProvider()`"。它把"开关"和"注入点"在同一个字段上合并，不需要再多一层 options。

注意 `summarization` 和 `guardrail` 是 `Literal[False] | AgentMiddleware`——它们不接受 `True`。原因写在 `factory.py:222-223`：

```python
raise ValueError("summarization=True requires a custom AgentMiddleware instance (SummarizationMiddleware needs a model argument)")
```

这是 Phase 1 的实用约束：summarization middleware 需要传 model，default constructor 没法工作；guardrail 暂时还没内置 provider。类型系统直接把这些组合在编译期排除，比运行时报错友好得多。

`_assemble_from_features`（`factory.py:155-298`）负责按固定顺序拼接 chain。RFC §3.4 所谓 "不使用 priority 数字排序，按固定顺序 append"，在源码里就是从第 192 行开始的一连串 `if feat.X is not False: chain.append(...)`。这种"代码即顺序"的写法没有任何聪明之处，但**它让 middleware 的执行顺序可以被一眼读懂**——你只要 `Cmd+F "chain.append"` 就看到了所有 14 个槽位。

### 三种用法的最小工作示例

最简单：

```python
from deerflow.agents import create_deerflow_agent
from langchain_openai import ChatOpenAI

agent = create_deerflow_agent(
    model=ChatOpenAI(model="gpt-4o", api_key="sk-..."),
)
```

这一行就能跑——sandbox 默认 `True`、loop_detection 默认 `True`，所有其他 feature 默认 `False`。`tools` 不传等价于"只有 ask_clarification"。

加一些 features：

```python
from deerflow.agents.features import RuntimeFeatures

agent = create_deerflow_agent(
    model=ChatOpenAI(model="gpt-4o", api_key="sk-..."),
    tools=[my_search_tool, my_db_tool],
    features=RuntimeFeatures(
        sandbox=True,
        memory=True,
        vision=True,
        auto_title=True,
    ),
    plan_mode=True,
)
```

完全自己接管 middleware：

```python
agent = create_deerflow_agent(
    model=ChatOpenAI(model="gpt-4o", api_key="sk-..."),
    middleware=[my_audit_mw, my_filter_mw, MyClarificationMiddleware()],
)
```

注意 `middleware=[...]` 与 `features=...` 在工厂入口（`factory.py:110-113`）就互斥校验了：

```python
if middleware is not None and features is not None:
    raise ValueError("Cannot specify both 'middleware' and 'features'.  Use one or the other.")
if middleware is not None and extra_middleware:
    raise ValueError("Cannot use 'extra_middleware' with 'middleware' (full takeover).")
```

这种"显式拒绝模糊语义"是 SDK 设计里很值得抄的反模式——**当两套参数会冲突时，与其约定优先级，不如直接 raise**。`tests/test_create_deerflow_agent.py:109-115` 里有专门测这一条。

## 3.6 harness 边界合规：为什么 Client 不能复用 Gateway

读到这里你可能会问：Gateway 那边已经有完整的 streaming pipeline、checkpointer 管理、SSE 序列化，`DeerFlowClient` 为什么不直接 import 复用？

答案在 `backend/tests/test_harness_boundary.py`：

```python
HARNESS_ROOT = Path(__file__).parent.parent / "packages" / "harness" / "deerflow"

BANNED_PREFIXES = ("app.",)


def test_harness_does_not_import_app():
    violations: list[str] = []

    for py_file in sorted(HARNESS_ROOT.rglob("*.py")):
        for lineno, module in _collect_imports(py_file):
            if any(module == prefix.rstrip(".") or module.startswith(prefix) for prefix in BANNED_PREFIXES):
                rel = py_file.relative_to(HARNESS_ROOT.parent.parent.parent)
                violations.append(f"  {rel}:{lineno}  imports {module}")

    assert not violations, "Harness layer must not import from app layer:\n" + "\n".join(violations)
```

这个 41 行的测试是整个 harness 包的**单向依赖防火墙**。它在 CI 跑（`.github/workflows/backend-unit-tests.yml`），任何 `from app.*` 或 `import app.*` 出现在 `packages/harness/deerflow/` 内都会让 PR 红掉。

为什么这么严？因为 `deerflow-harness` 是个**可独立发布的 Python 包**——它的 `pyproject.toml` 单独存在（见 `backend/packages/harness/pyproject.toml`）。如果你在 harness 里 `from app.gateway.routers.uploads import ...`，那这个包根本无法独立 pip install——它会拽进 FastAPI、starlette、整套 channels 集成代码。

这条边界倒推回来，**`DeerFlowClient.stream()` 必须有自己的事件循环 / SSE 协议适配代码，哪怕和 Gateway 的 90% 重复**。这看起来违反 DRY，但严格守住了"harness 是独立框架"这个产品定位。第 17 章会专门讨论"为何不合并双流式路径"——这是一个被 RFC 明确论证过的决策，不是疏漏。

## 3.7 设计原则的一次完整应用

回到 RFC §2 总结的四条 DI 最佳实践，看它们如何分别落在三层 API 上：

| 原则 | 在哪一层体现 |
|------|-----------|
| **函数参数即注入** | `create_deerflow_agent(model=..., tools=..., features=...)` 不读全局状态 |
| **Protocol 定义契约** | `SandboxProvider` 协议（详见第 7 章）让 `RuntimeFeatures.sandbox` 可注入任意实现 |
| **合理默认值** | `RuntimeFeatures()` 即"sandbox + loop_detection 开，其余关"，一行可工作 |
| **分层 API** | DeerFlowClient (一行) ↔ create_deerflow_agent (参数化) ↔ create_agent (原语) |

这四条没有一条是新发明，但**把它们一起应用在一个 factory 上**，会得到一个有"逃生舱"的 API：

- 80% 的用户走 `DeerFlowClient()` 这条最高层路径；
- 15% 想覆盖配置走 `DeerFlowClient(config={...})` 或 `features=...`；
- 5% 完全脱离 config.yaml 用 `create_deerflow_agent(model=ChatOpenAI(...))`；
- 0.1% 连 middleware chain 都自己拼，走 `create_deerflow_agent(middleware=[...])`。

每一层都对**它正下面那一层**关闭，对**它正上面那一层**打开。这就是"分层不是过度抽象"的落地形态——只有当层与层之间真的有 caller 群体差异时，才值得多一层。

## 3.8 三层不重叠：config / features / extra_middleware

RFC §2 给出一个特别值得记住的语义切分：

> **三层不重叠** — config 传参数，features 传实例，extra_middleware 传新增

把这条规则展开：

```python
# 改 memory 的参数（默认 middleware 还是用内置的）
client = DeerFlowClient(config={"memory": {"max_facts": 50}})

# 换 memory 的实现（参数走默认）
client = DeerFlowClient(features=RuntimeFeatures(memory=MyMemoryMiddleware()))

# 加一个新 middleware（既不替换也不改参数）
client = DeerFlowClient(extra_middleware=[MyAuditMiddleware()])

# 三者组合：参数改 memory + 换 title + 加 audit
client = DeerFlowClient(
    config={"memory": {"max_facts": 50}},
    features=RuntimeFeatures(auto_title=MyTitleMiddleware()),
    extra_middleware=[MyAuditMiddleware()],
)
```

为什么不把 features 和 config 合并？因为它们的"值类型"根本不同——一个是 dict（YAML 投影），另一个是 Python 类实例（middleware 对象）。把实例塞进 YAML schema 是反模式（你怎么序列化一个 `MyMemoryMiddleware()`？），把 dict 塞进 features 又会失去类型检查。

这种"语义不重叠"的多参数 API，比"一个万能 options dict"更难一开始想清楚，但用起来错的概率小得多。`tests/test_create_deerflow_agent.py:109` 就用最少的代码强制了这条规则：传冲突参数直接 `raise ValueError`。

## 3.9 工程启示

把这一章压缩成一句话：**做 SDK 设计时，"是否能脱离文件系统调用"是一道试金石**。

如果你的工厂函数在 docstring 里有一段写着"需要先准备 config.yaml"，那它就是 internal factory，不应该 export 给 SDK 用户。SDK 用户想要的是"我手里有个 model，传你，你给我个能 `chat()` 的对象"。

DeerFlow 在这个试金石上分了三层：
- `make_lead_agent` 不及格（6 处隐式 I/O），但因为它服务 LangGraph Server 而保留；
- `create_deerflow_agent` 及格（装配自身无 I/O），但仍诚实标注 Phase 1 中"被装配组件还有 I/O"的 caveat；
- `DeerFlowClient` 完全及格——你即使无 config.yaml 也能用 `DeerFlowClient(config={...})` 跑起来。

更深一层：**渐进重构需要先有分层骨架**。`create_deerflow_agent` 在 Phase 1 被引入时，`make_lead_agent` 一行没改，`DeerFlowClient` 也一行没改。它就这么静悄悄地待在 `agents/factory.py` 里，等 Phase 2 把 `make_lead_agent` 改写成 "薄壳调用 `create_deerflow_agent`"，等 Phase 3 把 SDK 文档稳定。这种"先立架构，后挪实现"的节奏，是大型重构唯一可行的模式——任何想"一个 PR 全切完"的尝试，都会撞到 reviewers 的反对、CI 的红灯、回滚的恐惧。

最后回到读者本身：当你在自己的项目里写下一个 `create_xxx(config: SomeConfig)` 时，停一下问自己——

- 这个 `SomeConfig` 来自文件系统、环境变量还是参数？
- 我的 caller 是另一个进程（Gateway / Server）还是 SDK 用户（Jupyter / CLI）？
- 如果 caller 想脱离配置文件直接用，他能做到吗？

这三个问题答完，你就知道你的 factory 应该做几层了。
