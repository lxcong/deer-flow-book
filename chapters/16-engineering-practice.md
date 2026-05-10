# 第 16 章 配置、可观测性、测试与部署

> 一个 agent 项目能不能走出 demo 阶段，看的不是模型多聪明，是这四件事——能不能用一份 YAML 切换模型、出问题时能不能复盘、改一行代码会不会半夜被 oncall 叫起来、写文档的人和部署的人是不是同一个人。本章把 DeerFlow 在工程化上的四个支撑系统拆开看：配置体系、可观测性、测试金字塔、持久化与部署。它们不是 agent 的"功能"，但缺一项，前面 15 章讲的所有架构都会在生产里垮掉。

## 16.1 配置体系：把每个子系统都做成类型

DeerFlow 的配置不是一份 `config.yaml` + 一坨 `os.getenv()`，而是一个有结构、有版本、可演化的子系统。它的设计原则只有一句话：**配置是代码的一部分，应当被同等对待**——有类型、有 schema、有迁移、有兼容性。

### 16.1.1 一个子系统一个 config 模块

打开 `backend/packages/harness/deerflow/config/`，会看到 25 个独立的 config 文件——`acp_config.py`、`agents_api_config.py`、`checkpointer_config.py`、`database_config.py`、`guardrails_config.py`、`memory_config.py`、`model_config.py`、`sandbox_config.py`、`skills_config.py`、`subagents_config.py`、`summarization_config.py`、`title_config.py`、`token_usage_config.py`、`tool_config.py`、`tool_search_config.py`、`tracing_config.py`……几乎每个 chapter 讲过的子系统，都对应一个 config 模块。

每个文件内部都是一个 `pydantic.BaseModel`（少数早期模块用 `dataclass`），把这个子系统的所有可调参数写成带类型、带默认值、带 description 的字段。例如 `database_config.py:40-66`：

```python
class DatabaseConfig(BaseModel):
    backend: Literal["memory", "sqlite", "postgres"] = Field(default="memory", ...)
    sqlite_dir: str = Field(default=".deer-flow/data", ...)
    postgres_url: str = Field(default="", ...)
    echo_sql: bool = Field(default=False, ...)
    pool_size: int = Field(default=5, ...)
```

这种"一个子系统一个 schema"的拆分有三个好处：

第一，**改 config schema 等于改类型**。新增一个字段，pydantic 会在加载时立刻报错——不需要等到运行时某个 `dict["key"]` 抛出 KeyError。第二，**子系统之间的 config 不会互相污染**。`MemoryConfig` 改字段不会牵动 `SandboxConfig`，因为它们物理隔离。第三，**测试可以单独构造一个 config 实例**。`tests/test_loop_detection_config.py`、`tests/test_tracing_config.py`、`tests/test_model_config.py`，每个都只针对一个 config 模块，不需要 mock 整棵配置树。

这个设计的代价是：配置树的"中央目录"必须自己维护——这就是 `AppConfig` 干的事。

### 16.1.2 AppConfig：聚合器与单点入口

`backend/packages/harness/deerflow/config/app_config.py:83-109` 把所有子配置组装成一个 `AppConfig`：

```python
class AppConfig(BaseModel):
    log_level: str = Field(default="info", ...)
    token_usage: TokenUsageConfig = Field(default_factory=TokenUsageConfig, ...)
    models: list[ModelConfig] = Field(default_factory=list, ...)
    sandbox: SandboxConfig = Field(...)  # 唯一一个 required 字段
    tools: list[ToolConfig] = Field(default_factory=list, ...)
    skills: SkillsConfig = Field(default_factory=SkillsConfig, ...)
    extensions: ExtensionsConfig = Field(default_factory=ExtensionsConfig, ...)
    title: TitleConfig = ...
    summarization: SummarizationConfig = ...
    memory: MemoryConfig = ...
    subagents: SubagentsAppConfig = ...
    guardrails: GuardrailsConfig = ...
    loop_detection: LoopDetectionConfig = ...
    database: DatabaseConfig = ...
    tracing 等若干: ...
```

注意一件小事——`sandbox` 是唯一 required 的字段。其他子配置都通过 `default_factory` 提供"空配置"语义，让一个最小可运行的 `config.yaml` 只需要写 `sandbox` 和 `models` 两段就够了。

外部访问唯一入口是 `get_app_config()`（`app_config.py:358-387`）。它做了三件事：

1. **Cache singleton**：第一次调用解析 yaml + pydantic 校验，之后直接返回缓存。
2. **mtime-aware reload**：每次取的时候 stat 一下 `config.yaml`，mtime 变了就自动 reload。这意味着 Web UI 上改完 model 配置，**不需要重启 Gateway**——下一次 `get_app_config()` 就拿到新的实例。
3. **Runtime override**：通过 `push_current_app_config()` / `pop_current_app_config()` 把临时 config 压到 contextvar 里，给测试和多租户场景留口子（`app_config.py:435-455`）。

对调用方而言，整个配置树就是一个函数 `get_app_config()`。所有子系统不直接读 yaml、不直接读环境变量、不维护自己的 cache——这是 DeerFlow 在 25 个 config 模块上还能保持秩序的根本原因。

### 16.1.3 环境变量插值：`$VAR` 模式

`api_key: $OPENAI_API_KEY` 这一行写法贯穿整个 `config.example.yaml`。它的实现就一个递归函数（`app_config.py:269-291`）：

```python
@classmethod
def resolve_env_variables(cls, config: Any) -> Any:
    if isinstance(config, str):
        if config.startswith("$"):
            env_value = os.getenv(config[1:])
            if env_value is None:
                raise ValueError(f"Environment variable {config[1:]} not found ...")
            return env_value
        return config
    elif isinstance(config, dict):
        return {k: cls.resolve_env_variables(v) for k, v in config.items()}
    elif isinstance(config, list):
        return [cls.resolve_env_variables(item) for item in config]
    return config
```

整个解析在 `from_file` 里 yaml 加载后、pydantic 校验前完成（`app_config.py:160`）。这个时机选对了——pydantic 看到的就是已经替换好的纯字符串，所有子模块的 `api_key: str` 字段都不需要自己处理 `$` 前缀。

这个设计的副作用是：**`config.yaml` 可以提交到一个安全的内部仓库**——它只存"哪个字段读哪个 env var"，真正的 secret 留在 `.env`。`.gitignore` 默认忽略 `config.yaml`，但生产环境通常会在 CI 里把脱敏后的 `config.yaml` 用 secret store 注入。

### 16.1.4 config_version 与 auto-merge：让 schema 自己升级

新人最容易踩的坑是：作者在 main 分支上加了一个 config 字段，自己仓库里的 `config.yaml` 没跟上，一启动就报错——或者更糟，没报错但按 default 跑，行为悄悄不一致。DeerFlow 的处理方式是 **config_version**。

`config.example.yaml` 顶端有一个 `config_version: N` 字段。`AppConfig._check_config_version`（`app_config.py:223-266`）的逻辑是：

```python
user_version = int(config_data.get("config_version", 0))  # 缺失视为 v0
# 沿父目录向上找 5 层 config.example.yaml
example_version = int(example_data.get("config_version", 0))
if user_version < example_version:
    logger.warning(
        "Your config.yaml (version %d) is outdated — the latest version is %d. "
        "Run `make config-upgrade` to merge new fields into your config.",
        user_version, example_version,
    )
```

**只 warn 不 fail**——这个选择很关键。开发者改 schema 不应该让正在跑的系统挂掉，但应该让它叫一声让人知道。

真正的升级动作交给 `make config-upgrade`（`scripts/config-upgrade.sh`），脚本做三步：

1. 备份当前 `config.yaml` 到 `config.yaml.bak`
2. 跑版本特定的 migration（值替换、字段重命名）
3. 用 PyYAML 做递归 merge：把 example 里有但 user 没有的字段补进来，user 已有的值一律保留

这个流程的工程意义是——schema 演化不需要停机、不需要写复杂的迁移脚本，只需要 maintainer 在 `config.example.yaml` 里改字段 + bump `config_version`，所有用户的下次 `make config-upgrade` 就能拿到新字段，旧字段值原封不动。同样的思路，DeerFlow 在 `extensions_config.json` 上没有用 version 机制，因为后者本来就是运行时动态写入的——MCP 服务器的开关、skill 的 enabled 状态——通过 Gateway API 修改而非手工编辑，没有 schema drift 的风险。这就是为什么 `config.yaml` 和 `extensions_config.json` 物理上是两个文件：一个是"作者写的 schema"，一个是"运行时 mutable 的 state"，混在一起会让升级机制失败。

## 16.2 可观测性：tracing / metrics / logs 三层并存

agent 运行时长长的一根链——middleware → model → tool → subagent → middleware → ……一旦出问题，光看 stdout 是查不出来的。DeerFlow 的可观测性分三层：tracing 抓时序、metrics 抓 token、logs 抓异常。

### 16.2.1 双写 LangSmith + Langfuse

`backend/packages/harness/deerflow/tracing/factory.py:32-54` 的 `build_tracing_callbacks()` 一次性把所有 enabled 的 provider 都构造出来：

```python
def build_tracing_callbacks() -> list[Any]:
    enabled_providers = get_enabled_tracing_providers()
    callbacks: list[Any] = []
    for provider in enabled_providers:
        if provider == "langsmith":
            callbacks.append(_create_langsmith_tracer(...))
        elif provider == "langfuse":
            callbacks.append(_create_langfuse_handler(...))
    return callbacks
```

返回的 list 直接挂到 LangChain 的 `RunnableConfig.callbacks`，每一次 LLM 调用、每一次 tool 调用都会被同步推到所有 enabled 的 backend。

为什么要双写？因为客户群差异。`tracing_config.py:9-47` 把两个 provider 的开关、key、endpoint 都做成独立 schema：

| Provider | 适用场景 | 关键字段 |
|---|---|---|
| **LangSmith** | LangChain 团队自己用，trace UI 跟 LangGraph 深度集成 | `LANGSMITH_API_KEY` / `LANGSMITH_PROJECT` / `LANGSMITH_ENDPOINT` |
| **Langfuse** | 开源自部署，便于私有云客户接 Grafana | `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` / `LANGFUSE_BASE_URL` |

业务上常见一种模式：开发期挂 LangSmith（迭代快），生产期挂自部署的 Langfuse（数据不出域）。两者都有完整的 LangChain callback 支持，DeerFlow 只是把它们做成"开任一个、开两个、都不开"三态可选。

`tracing_config.py:78-96` 的 `validate_enabled` 还做了一层"显式 enable 但 key 缺失就 raise"的校验——不让用户陷入"以为开了 trace 实际啥也没跑"的陷阱。

### 16.2.2 RunJournal：角色复盘

LangSmith / Langfuse 是外部 trace。DeerFlow 自己还维护了一份内部账本——`RunJournal`（`backend/packages/harness/deerflow/runtime/journal.py`）。它是一个 `BaseCallbackHandler`，跟外部 tracer 并联挂在同一条 callback 链上，但写的目标不一样——它写的是 `RunEventStore`（一张本地表），用来在 UI 上还原"这次 run 都干了什么"。

`RunJournal` 关注的事件类型：

- `run.start` / `run.end`：整个 run 的开始结束
- `llm.request` / `llm.ai.response`：每一次 LLM 调用的 prompt 和 completion，全部按 OpenAI Chat Completions 格式标准化
- `tool.start` / `tool.end`：每一次 tool 调用
- token usage 累加：在内存里聚合，run 结束时一次性写进 `RunRow` 的 `total_input_tokens` / `total_output_tokens` / `lead_agent_tokens` / `subagent_tokens` / `middleware_tokens`（`persistence/run/model.py:35-41`）

其中最实用的是 **caller 识别 via tags**。LangChain 的 callback 机制带一个 `tags: list[str]` 字段，DeerFlow 在每个 LLM 调用入口都注入了角色标签——`lead_agent` / `subagent:{name}` / `middleware:{name}`。RunJournal 在 `on_llm_end` 里读 tag，把这次调用归到对应 bucket，就能在事后回答"这一轮 token 是 lead_agent 用掉的还是 subagent 用掉的"——没有这层，token 累计只能给一个总数，DEBUG 起来就是黑盒。

### 16.2.3 Token usage：后端权威 + 前端展示

第 12 章讲过 `TokenUsageMiddleware`。这里只补一个工程教训。

早期版本里，token usage 的累加是前端干的——每来一个 message delta，前端就累加 `usage_metadata`。听起来没问题，直到出现以下情况：

- 用户刷新页面，前端状态丢失，累计归零
- 多设备同步对话，每个设备各自累加
- summarization 把老消息删掉了，前端不知道，依然按原 message 列表累加

PR #2800（commit 41741608）修了这个：**前端不再自己累加，而是从后端拉权威值**。后端 `RunJournal` 把每次 run 的 token 写进 `RunRow`，`/api/threads/{id}/token-usage` 接口聚合返回 thread 级总数，前端 `TokenUsageIndicator`（`frontend/src/components/workspace/token-usage-indicator.tsx`）只负责展示。

这个 fix 看上去很小——header 上显示的总数从前端算改成后端算——但底层逻辑是"**累计算这种事不能放在 view 层**"。view 是无状态的、可重建的、可在多端同步的；累计是有状态的、只能算一次的、必须有单一来源。把它们混在一层，bug 就只是时间问题。

### 16.2.4 logs：分级与隔离

`AppConfig.log_level` 默认 `info`（`app_config.py:86`）。`apply_logging_level`（`app_config.py:65-80`）只对 `deerflow` 和 `app` 这两个 logger 命名空间生效——**第三方库（uvicorn、sqlalchemy、httpx）的 verbosity 不受影响**。这是个细节但很关键的边界——开发者把 log_level 调到 `debug` 是想看自己 agent 内部，不是想被 sqlalchemy 的 `BEGIN` / `COMMIT` 刷屏。

## 16.3 测试体系：四层金字塔

`backend/tests/` 下有 **161 个测试文件**。分布如下：

| 类别 | 文件数 | 代表 |
|---|---|---|
| Middleware 单元测试 | 18 | `test_summarization_middleware.py` / `test_loop_detection_middleware.py` / `test_guardrail_middleware.py` |
| Config 单元测试 | 13 | `test_model_config.py` / `test_tracing_config.py` / `test_loop_detection_config.py` |
| Sandbox 测试 | 12 | `test_aio_sandbox.py` / `test_local_sandbox_provider_mounts.py` / `test_sandbox_orphan_reconciliation_e2e.py` |
| Skills 测试 | 11 | `test_skills_loader.py` / `test_skills_parser.py` / `test_skills_validation.py` |
| Memory 测试 | 10 | `test_memory_storage.py` / `test_memory_updater.py` / `test_memory_thread_meta_isolation.py` |
| Router 测试 | 8 | `test_threads_router.py` / `test_artifacts_router.py` / `test_uploads_router.py` |
| Live / E2E | 4 | `test_client_live.py` / `test_client_e2e.py` / `test_create_deerflow_agent_live.py` / `test_sandbox_orphan_reconciliation_e2e.py` |
| 其他 | ≈85 | tools、provider、model factory、auth、channels、persistence …… |

这套测试集的密度，差不多是 1:1 的源码-测试比例——第 4-12 章讲过的每一个子系统都对应几个 test 文件。但密度不是核心价值。核心价值在于这套测试做了几件不寻常的事。

### 16.3.1 conftest.py：autouse fixture + 循环依赖处理

`backend/tests/conftest.py` 做了两件别的项目通常会忽略的事。

**第一件：autouse user_context（`conftest.py:86-112`）**。DeerFlow 的 persistence 层（memory storage、run repository、thread meta repo）都从 contextvar 读 `user_id`——线上有效，但单测里如果不显式 set，每一个 persistence 测试都会 raise。conftest 里挂了一个 `autouse=True` 的 `_auto_user_context` fixture，给每个测试自动注入一个 `test-user-autouse`。需要测"无 user 上下文"行为的，用 `@pytest.mark.no_auto_user` 显式 opt-out。

```python
@pytest.fixture(autouse=True)
def _auto_user_context(request):
    if request.node.get_closest_marker("no_auto_user"):
        yield
        return
    user = SimpleNamespace(id="test-user-autouse", email="test@local")
    token = set_current_user(user)
    try:
        yield
    finally:
        reset_current_user(token)
```

**第二件：sys.modules 预置 mock 打破循环（`conftest.py:31-38`）**。`deerflow.subagents.executor` 在启动时会触发 `lead_agent.agent` → `subagent_limit_middleware` → `subagents.executor` 的循环导入。生产代码靠 lazy import 绕过，但单测里某些路径会触发完整的 import chain。conftest 在所有测试加载前，先把一个 MagicMock 塞进 `sys.modules["deerflow.subagents.executor"]`，让 `from .executor import ...` 直接拿 mock，循环就断了。

这两件事的共同点是——它们承认"测试环境本质上和生产环境不一样"，与其想办法让测试代码长得像生产，不如在 conftest 里把环境差异显式化。

### 16.3.2 架构约束当测试写

`backend/tests/test_harness_boundary.py` 是这套测试集里最有想法的一个文件。它的内容很短——遍历 `packages/harness/deerflow/` 下所有 `.py` 文件，AST 解析所有 import 语句，检查是否存在 `from app.` 或 `import app.`：

```python
def test_harness_does_not_import_app():
    violations: list[str] = []
    for py_file in sorted(HARNESS_ROOT.rglob("*.py")):
        for lineno, module in _collect_imports(py_file):
            if any(module == prefix.rstrip(".") or module.startswith(prefix) for prefix in BANNED_PREFIXES):
                rel = py_file.relative_to(HARNESS_ROOT.parent.parent.parent)
                violations.append(f"  {rel}:{lineno}  imports {module}")
    assert not violations, "Harness layer must not import from app layer:\n" + "\n".join(violations)
```

这个 test 不测任何业务逻辑——它测的是"代码组织结构"。第 2 章讲过的 harness/app 分层（harness 是发布的 framework，app 是 FastAPI 服务），如果有人写了 `from app.gateway.routers.uploads import ...` 偷偷把 app 引进 harness，CI 立刻挂掉。

这是一种把架构文档写成可执行测试的做法。注释会过期，README 会脱节，但 import 检查在每个 PR 上都跑——它是**永远不会过时的架构 doc**。同类的还有 `test_gateway_deps_config.py`（FastAPI dependency wiring 一致性）、`test_persistence_scaffold.py`（migration 脚手架完整性），都是把"这个项目的设计意图"翻译成了"如果违反就 fail 的代码"。

### 16.3.3 mock 的边界

DeerFlow 测试里 mock 的对象比较克制。规律是：

- **外部 API（OpenAI / Tavily / Firecrawl）一律 mock**——`test_claude_provider_oauth_billing.py`、`test_serper_tools.py`、`test_firecrawl_tools.py` 都用 `respx` 或 `httpx.MockTransport` 拦请求
- **Sandbox 在单测里用 fake provider** ——大多数 middleware 测试不真正起一个 docker，只 mock `Sandbox` 接口的行为
- **LLM 模型用 fake model**——`tests/_router_auth_helpers.py` 和各 middleware 测试里频繁出现的 `FakeChatModel` / `MagicMock(invoke=...)` 模式
- **Persistence 用 SQLite + tmp dir**——SQLite 创建/销毁极便宜，没必要 mock SQLAlchemy

真正的 live 集成只放在 4 个 \*_live / \*_e2e 文件里，跑这些测试需要真实的 API key，CI 不默认跑。这是一种典型的"金字塔形"测试投资——单元测多到能在每次 commit 跑，集成测少而精确，e2e 只保护几条核心路径。

### 16.3.4 CI 流水线

`.github/workflows/` 下五个 workflow：

- `lint-check.yml`：ruff 后端 + ESLint 前端，每个 PR 必跑
- `backend-unit-tests.yml`：`make test`，包含上面所有 161 个文件
- `frontend-unit-tests.yml`：vitest 前端单测
- `e2e-tests.yml`：Playwright e2e
- `container.yaml`：构建 sandbox container 镜像并推送

CI 的"必跑门槛"控制在 lint + backend unit test，e2e 不阻塞 merge——这是为了让 PR 节奏不被外部依赖（API rate limit、Docker hub timeout）拖累。架构约束（`test_harness_boundary`）混在 backend-unit-tests 里跑，所以它是必跑的，违反一定 block merge。

## 16.4 持久化与 Migration

第 11 章讲了 memory，第 12 章讲了 token usage，第 13 章讲了 thread state。这些状态最终都要落盘。DeerFlow 的持久化层走 SQLAlchemy + Alembic 的标准路线，但有几个值得说的设计决策。

### 16.4.1 三种 backend，一份 schema

`DatabaseConfig.backend` 取值 `memory` / `sqlite` / `postgres`（`database_config.py:41-44`）。三者覆盖三个发展阶段：

| backend | 适用 | 数据持久 |
|---|---|---|
| `memory` | 开发 / 单测 | 重启即清 |
| `sqlite` | 单机部署 / 个人版 | `.deer-flow/data/deerflow.db` |
| `postgres` | 多节点生产 | 通过 `$DATABASE_URL` 注入 |

关键设计是 **checkpointer 和 app 共享同一个文件**（sqlite 模式下）。`database_config.py:6-13` 的注释解释了这个选择：

> SQLite mode: checkpointer and app share a single .db file (`{sqlite_dir}/deerflow.db`) with WAL journal mode enabled on every connection. WAL allows concurrent readers and a single writer without blocking, making a unified file safe for both workloads.

WAL 模式让 LangGraph 的 checkpointer（频繁写）和 app 的 RunRow（低频写 + 中频读）可以共存于一个文件，避免维护两套备份策略。Postgres 模式下两者也共享 URL，只是连接池独立。

### 16.4.2 五张核心表

`backend/packages/harness/deerflow/persistence/models/__init__.py` 注册了五个 ORM 模型：

| 表 | 模型 | 用途 |
|---|---|---|
| `runs` | `RunRow` | 每次 run 的元数据 + token 累计 + 卷宗指针 |
| `run_events` | `RunEventRow` | RunJournal 写的事件流（llm_request / llm_response / tool_start / ...） |
| `threads_meta` | `ThreadMetaRow` | thread 标题、owner、创建时间 |
| `feedback` | `FeedbackRow` | 用户对 run 的赞/踩 |
| `users` | `UserRow` | 用户身份 |

`RunRow` 是其中信息密度最高的一张（`persistence/run/model.py:13-49`）。它一行的字段包括：

- 标识：`run_id` / `thread_id` / `assistant_id` / `user_id`
- 状态：`status` (pending/running/success/error/timeout/interrupted)
- 元数据：`metadata_json` / `kwargs_json` / `error`
- 便利字段：`message_count` / `first_human_message` / `last_ai_message`（用于列表页直接渲染，不需要查 RunEventStore）
- token 分桶：`total_input_tokens` / `total_output_tokens` / `lead_agent_tokens` / `subagent_tokens` / `middleware_tokens`
- 关联：`follow_up_to_run_id`

这种"一行表 + 详细 events 表"的二级结构在 trace UI 里很常见——主列表查 RunRow（O(1) 拿到全部信息），点进去查 RunEventStore（O(N) 拿到事件流）。

### 16.4.3 Alembic：唯独不动 LangGraph 的表

`backend/packages/harness/deerflow/persistence/migrations/env.py:1-6` 顶上有一句关键注释：

> ONLY manages DeerFlow's tables (runs, threads_meta, cron_jobs, users).
> LangGraph's checkpointer tables are managed by LangGraph itself — they have their own schema lifecycle and must not be touched by Alembic.

DeerFlow 不接管 LangGraph 的 checkpointer schema——后者是 LangGraph 自己的版本演化领地。Alembic 只盯着 DeerFlow 自己加的表。

`env.py:46-54` 还做了一件 SQLite 友好的事：

```python
def do_run_migrations(connection):
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        render_as_batch=True,  # Required for SQLite ALTER TABLE support
    )
```

`render_as_batch=True` 让 SQLite 在执行 `ALTER TABLE` 时能用 batch 模式——SQLite 原生 ALTER 几乎不支持改字段类型 / 加约束，batch 模式让 Alembic 自动 fallback 到"建新表 + 拷数据 + drop 旧表 + rename"的策略。这是单机模式下能继续演进 schema 的前提。

`migrations/versions/` 在 main 分支当前版本里只有一个 `.gitkeep`——DeerFlow 还没有任何对外 release 的 migration。这是一个产品成熟度信号：当前所有 schema 变更都是"重建数据库"友好的，没到必须做不停机迁移的阶段。等到第一次升级需要保留生产数据时，第一个 `versions/0001_*.py` 才会出现。

## 16.5 部署：从单机到生产

DeerFlow 提供四种启动方式，对应不同阶段：

### 16.5.1 本地开发：Makefile 单点入口

根目录的 `Makefile` 定义了完整的 dev loop：

```makefile
make setup           # 交互式 wizard，新人首选
make doctor          # 体检，看缺什么
make config          # 生成 config.yaml
make config-upgrade  # 把新字段 merge 进现有 config
make check           # 检查工具链
make install         # 装前后端依赖 + pre-commit hook
make dev             # foreground 启动全部服务
make dev-daemon      # 后台启动
make stop            # 一键停
```

`make setup` 触发 `scripts/setup_wizard.py`，这是给新人准备的一键 onboarding——交互式问几个问题（要不要开 Docker sandbox、配哪个 LLM provider、API key 怎么提供），然后自动写 `config.yaml` 和 `.env`。`make doctor` 则是给已有环境的体检——检查端口占用、依赖版本、配置完整性，输出可执行的修复建议。这两个脚本的存在是工程友好度的关键——降低 onboarding 门槛、降低排错门槛。

`make dev` 背后调 `scripts/serve.sh --dev`，启动三件套：Gateway（8001）+ Frontend（3000）+ Nginx（2026）。Gateway 内嵌 LangGraph runtime，所有 agent 调用走 `/api/langgraph/*` 路径；Nginx 做反代统一入口。

### 16.5.2 Docker：开发与生产两套 compose

`docker/` 目录下有两份 compose：

- `docker-compose-dev.yaml`：开发版，挂载源码做热重载
- `docker-compose.yaml`：生产版，使用 `make up` / `make down` 启动（`scripts/deploy.sh`）

生产版的核心结构（`docker-compose.yaml`）是四个 service：

```
nginx (2026)  ──────► frontend (3000) Next.js prod build
                ├──► gateway (8001) FastAPI + LangGraph runtime
                └──► provisioner (8002, 可选) K8s sandbox 调度器
```

注意几个工程细节：

第一，**配置和 skills 通过 volume 挂载**：

```yaml
volumes:
  - ${DEER_FLOW_CONFIG_PATH}:/app/backend/config.yaml:ro
  - ${DEER_FLOW_EXTENSIONS_CONFIG_PATH}:/app/backend/extensions_config.json:ro
  - ../skills:/app/skills:ro
  - ${DEER_FLOW_HOME}:/app/backend/.deer-flow
```

`config.yaml` / `extensions_config.json` 是 read-only 挂载——容器内禁止改，所有运行时变更走 Gateway API（API 路径会写到 `extensions_config.json` 那一份，因为它定义在 `DEER_FLOW_HOME` 下而不是 `:ro` 挂载点上）。`skills/` 也是 `:ro`，保证 sandbox 进程不能反向污染宿主 skill 目录。

第二，**Docker-out-of-Docker（DooD）**：

```yaml
- ${DEER_FLOW_DOCKER_SOCKET}:/var/run/docker.sock
```

Gateway 容器需要起 sandbox 容器，但不在自己内部装 Docker，而是把宿主的 `/var/run/docker.sock` 挂进来——所有 sandbox 容器其实是宿主 daemon 上的兄弟容器。这避免了 Docker-in-Docker 的性能损耗和文件权限地狱。

第三，**provisioner 按需启动**。`scripts/docker.sh` 会根据 `config.yaml` 里 `sandbox.provisioner_url` 是否存在决定是否启动 provisioner——本地 / 普通 docker sandbox 不需要 provisioner，K8s sandbox 才需要。

### 16.5.3 Apple Container：与 Docker 的差异

`backend/docs/APPLE_CONTAINER.md` 描述了 macOS 上的特殊路径。`AioSandboxProvider` 在启动时会探测 `container --version`：

- macOS + Apple Silicon：用 Apple Container（Virtualization.framework，原生 ARM64，比 Docker Desktop 轻得多）
- 其他平台：fallback 到 Docker

两者命令行几乎一致：

```bash
# Apple Container
container run --rm -d -p 8080:8080 -v /host:/container image
# Docker
docker run --rm -d -p 8080:8080 -v /host:/container image
```

差异点在于 Apple Container 不支持 Docker 的某些 flag（如 user namespace 配置），DeerFlow 在 `aio_sandbox_provider.py` 里 `_start_container` 内做了 runtime-aware 的参数过滤。从用户角度看，没有任何配置差异——`config.yaml` 还是同一个 `sandbox.use: deerflow.community.aio_sandbox:AioSandboxProvider`，runtime 自动选择。

### 16.5.4 生产建议

把上面几节合在一起，DeerFlow 推荐的生产配置：

| 维度 | 推荐 |
|---|---|
| 反向代理 | Nginx + HTTPS（`docker/nginx/nginx.conf` 是模板） |
| 数据库 | Postgres（`database.backend: postgres`，URL 从 `$DATABASE_URL` 注入） |
| Sandbox | AioSandbox + Provisioner + K8s（多租户隔离） |
| Tracing | Langfuse 自部署（`LANGFUSE_TRACING=true`） |
| Guardrail | 至少开 AllowlistProvider，禁敏感 tool（参考第 6 章） |
| Auth | better-auth（前端） + 后端 internal token + CSRF 双层（参考第 14 章） |
| Docs | 生产关掉 Swagger UI：`GATEWAY_ENABLE_DOCS=false` |
| Worker | `GATEWAY_WORKERS=4` 起步，按 QPS 调整 |
| log level | `info`（debug 会让 trace 太大） |

这套配置不是 DeerFlow 的发明，是把 LangChain + FastAPI 工程化领域的常见实践拼起来——它的价值在于"已经验证过"，不在于"创新"。

## 16.6 工程启示：四件事的共同底层

回头看这四个支撑系统，会发现它们都在解决同一个问题——**让一个会演化的项目保持可控**。

第一，**配置即代码 + version + auto-merge**。schema 会变是必然，问题是变的成本由谁承担。DeerFlow 把这个成本压到了维护者一行（bump `config_version`）和用户一句命令（`make config-upgrade`），没有人需要写迁移脚本，也没有人需要记忆字段。这是把 config 当代码而不是当数据来管理的结果。

第二，**可观测性是必修而不是选修**。`RunJournal` + LangSmith / Langfuse 双写、token 分桶按 caller 归属、log level 只影响自己命名空间——这些不是"调试工具"，是 production agent 的基础设施。出问题时再加 trace 永远来不及，因为出问题时你需要的是历史数据。

第三，**测试架构约束 = 文档化设计意图**。`test_harness_boundary` 一行 assert 顶得上一篇 ARCHITECTURE.md。当某个设计决策的"违反成本"是 CI 红，没有人会在 PR 里偷偷违反它；反过来，所有靠 review / 文档 / 口口相传维护的约束，都迟早会被绕过。

第四，**部署就是把开发模式换个 docker-compose 文件**。`make dev` 和 `make up` 走的是同一份代码、同一份配置、同一个 nginx 路由表，区别只是镜像构建方式和 volume 挂载策略。这意味着开发者在 laptop 上 reproduce 生产 bug 的成本极低——没有"开发能跑生产不能跑"的诡异 bug。

这四件事合在一起，是一个 LLM agent 项目从 demo 到 production 唯一靠得住的路径——不是堆 feature，不是调 prompt，是把这些"工程的基本功"扎实地一项一项做出来。
