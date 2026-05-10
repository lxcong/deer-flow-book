# 第 10 章　Model Factory、反射加载与 CLI-backed Provider

> **核心源码锚点**
> - `backend/packages/harness/deerflow/models/factory.py:50`（`create_chat_model` 工厂入口）
> - `backend/packages/harness/deerflow/reflection/resolvers.py:25`（`resolve_variable` / `resolve_class`）
> - `backend/packages/harness/deerflow/config/model_config.py:4`（`ModelConfig` schema）
> - `backend/packages/harness/deerflow/models/credential_loader.py:149`（`load_claude_code_credential`）
> - `backend/packages/harness/deerflow/models/claude_provider.py:44`（`ClaudeChatModel`）
> - `backend/packages/harness/deerflow/models/openai_codex_provider.py:61`（`CodexChatModel`）

DeerFlow 标榜自己"模型无关"。这句话听起来很容易，落到代码里却是一连串看不见的取舍：用户要能用 OpenAI、Anthropic、DeepSeek、Codex CLI、Claude Code OAuth、vLLM、MindIE，还能在 OpenAI-compatible 网关上挂任意"贴牌厂商"——但 DeerFlow 自己不能因此堆出十几个 `if provider == ...:` 分支。本章讲清楚这套"开放扩展"是怎么做出来的：一个字符串反射机制 + 一个最小化的工厂 + 几个上游不修就自己修的 patched provider + 两个特殊形态的 CLI-backed provider。

---

## 10.1 多模型支持的工程目标

把"我想用一个 LangChain 兼容的厂商"翻译成产品需求，DeerFlow 维护者面对的约束清单是这样：

1. **零代码新增厂商**——只要厂商的 SDK 暴露一个 `BaseChatModel` 子类，用户不必动 deerflow 的源码就能接入。
2. **统一的 thinking / vision 开关**——不同厂商的 thinking 表现各异（Anthropic 是构造参数 `thinking={"type": "enabled"}`，OpenAI 兼容网关多半藏在 `extra_body.thinking` 里，vLLM 用 `chat_template_kwargs.enable_thinking`，OpenAI o-series 用 `reasoning_effort`），但 DeerFlow 上游只认一个布尔 flag `thinking_enabled`。
3. **不要把上游 bug 传染给业务代码**——LangChain 的 `langchain_openai`、`langchain_deepseek` 在某些厂商上有现成 bug（Gemini 的 `thought_signature` 会被丢、DeepSeek 的 `reasoning_content` 不回灌、MiniMax 的 `reasoning_split` 不识别）。业务层不应感知这些。
4. **支持"非标准 endpoint"**——Codex CLI 用的是 `chatgpt.com/backend-api/codex/responses`，Claude Code 用的是 OAuth Bearer + 强制 billing header，这些都不属于 LangChain 既有适配器能干的事。
5. **凭证策略多元化**——本地 dev、Docker、CI、macOS Keychain bridge，每种部署形态有自己的凭证来源。

这五条约束最后凝结成 `models/factory.py` 的 `create_chat_model` 这个不到 110 行的函数 + 一个独立的反射子系统。它不大，但每一行都对应着一种"如果不这样写就会出问题"的具体 bug。

---

## 10.2 配置驱动的字符串反射加载

打开 `config.example.yaml:62-72`，会看到这样的写法：

```yaml
models:
  - name: gpt-4
    use: langchain_openai:ChatOpenAI
    model: gpt-4
    api_key: $OPENAI_API_KEY
```

`use` 是一个字符串，格式是 `module.path:VariableName`。这个字符串是 DeerFlow 整个模型层的"扩展锚点"——它直接被 `import_module()` 吃掉，然后 `getattr` 拿到类。源码在 `reflection/resolvers.py:43-70`：

```python
module_path, variable_name = variable_path.rsplit(":", 1)
module = import_module(module_path)
variable = getattr(module, variable_name)
```

`resolve_class` 在此基础上做了一层类型校验（`reflection/resolvers.py:73-95`）：拿到的对象必须是 `type`，且必须是 `base_class`（在 factory 里就是 `BaseChatModel`）的子类。这两步检查不会让 deerflow 变得更"安全"——如果攻击者已经能写 `config.yaml`，他要执行任意 Python 代码有更直接的方式。它的作用是**早 fail**：把"配错了 module path"的报错时间点从"调用时崩"提前到"启动时崩"。

**为什么用反射，不用 enum？**这是一道经典的"开放-封闭"取舍题：

- enum 派：维护者列出"我们支持 OpenAI / Anthropic / DeepSeek / ..."，每加一家就 PR 改 enum。优点是类型安全、IDE 友好、provider 列表可枚举。
- 反射派：维护者只定义"`use` 是一个 module path"，新厂商完全不需要改 deerflow。优点是用户态可扩展，缺点是出错信息更模糊。

DeerFlow 选了反射派，但补上了"出错信息友好"这条短板——`resolvers.py:11-22` 的 `_build_missing_dependency_hint` 把 `ImportError` 翻译成可执行命令：

```text
Missing dependency 'langchain_google_genai'.
Install it with `uv add langchain-google-genai`
(or `pip install langchain-google-genai`), then restart DeerFlow.
```

这条 hint 把 enum 派的"启动失败 → 看不懂 stacktrace → 翻文档"三步合成一行。是反射派能用得起来的关键工程细节。

**安全层面**，这套机制确实没限制可加载的模块。这是一个有意识的决定：`config.yaml` 本来就在用户自己的可信范围里（它能写 `api_key: $X` 已经能读环境变量），加白名单只会挡住合法用例，挡不住恶意用例。这是 12-Factor App 思路的一致延伸——配置文件视为信任边界内的物体。

---

## 10.3 ModelConfig 字段语义

`ModelConfig` 在 `config/model_config.py:4-41` 用 Pydantic 描述。逐字段拆开：

| 字段 | 作用 | 落到哪 |
| --- | --- | --- |
| `name` | DeerFlow 内部唯一 ID，前端 model picker / `create_chat_model(name=...)` 都靠它 | factory 入参 |
| `display_name` | 给前端看的人话名字 | `/api/models` 响应 |
| `use` | 反射 module path | `resolve_class` 入参 |
| `model` | 透传给 provider 的 model 字段（OpenAI 会用，Anthropic 也会用） | provider 构造参数 |
| `api_key` | 通常是 `$ENV_VAR_NAME` 形式，由 config 加载层在解析时替换 | provider 构造参数 |
| `max_tokens` / `temperature` | LangChain 标准字段 | provider 构造参数 |
| `supports_thinking` | 布尔 flag，控制是否允许 frontend 切到 thinking 模式 | factory 校验 + 系统提示词 |
| `supports_reasoning_effort` | 布尔 flag，仅 OpenAI o-series / Codex 用 | factory 透传 |
| `supports_vision` | 决定是否注入 `view_image` 工具 | tools 装配阶段 |
| `when_thinking_enabled` | 字典：thinking 开启时 merge 进 provider kwargs | factory |
| `when_thinking_disabled` | 字典：thinking 关闭时同上 | factory |
| `thinking` | shortcut，等价于 `when_thinking_enabled.thinking` | factory |
| `use_responses_api` | 让 `langchain_openai:ChatOpenAI` 走 `/v1/responses` 而不是 `/v1/chat/completions` | provider 构造参数 |
| `output_version` | OpenAI Responses API 的结构化输出版本，例如 `responses/v1` | provider 构造参数 |

注意 `model_config = ConfigDict(extra="allow")`（第 15 行）——这是反射派的另一面：DeerFlow 不知道下游 provider 还会要哪些参数（`base_url`、`api_base`、`request_timeout`、`gemini_api_key`、`num_predict`、`reasoning`……），干脆全部放行，由 provider 自己在构造时报错。

`thinking` 和 `reasoning_effort` 是两个看上去像、其实完全不同的概念。`thinking` 是"是否打开思考链"——多数模型只有开/关两态。`reasoning_effort` 是 OpenAI o-series 引入的"思考努力档位"——`low/medium/high/xhigh`。`supports_thinking=true` 不一定意味着 `supports_reasoning_effort=true`。两者在 factory 里独立处理：thinking 走 `when_thinking_enabled` merge，reasoning_effort 走 `kwargs` 透传。

---

## 10.4 `create_chat_model` 工厂

入口签名（`models/factory.py:50`）：

```python
def create_chat_model(
    name: str | None = None,
    thinking_enabled: bool = False,
    *,
    app_config: AppConfig | None = None,
    **kwargs,
) -> BaseChatModel:
```

它的职责可以浓缩成五步：

1. **从 config 拿 `ModelConfig`**（`factory.py:59-64`）。`name=None` 时取列表第一个，因此 `models[0]` 在 DeerFlow 里事实上扮演"默认模型"角色。
2. **反射拿到 provider 类**（`factory.py:65`）。
3. **把 `ModelConfig` 转成构造 kwargs**（`factory.py:66-80`），用 `exclude_none=True` 删掉 None，并显式排除 deerflow 内部字段（`use` / `name` / `display_name` / `supports_*` / `when_thinking_*` / `thinking`）。
4. **根据 `thinking_enabled` 合并思考相关字段**（`factory.py:82-112`）。这里有四种"如何关闭思考"的分支，对应四个不同生态：用户自己写了 `when_thinking_disabled`（直接覆盖）、OpenAI 兼容网关（`extra_body.thinking.type=disabled` + `reasoning_effort=minimal`）、vLLM（`chat_template_kwargs.enable_thinking=False`）、原生 langchain_anthropic（`thinking={"type":"disabled"}`）。
5. **provider 特例处理 + 装配 tracing callbacks**（`factory.py:117-156`）。

第 4 步那段四分支的代码值得专门看一眼。它揭示了 thinking 在不同厂商的"位置不同"这一事实，但 DeerFlow 没把这个事实暴露给用户——用户只写 `when_thinking_enabled: { extra_body: { thinking: { type: enabled } } }` 就够了。factory 在关闭 thinking 时反向推导："你启用 thinking 用的是 `extra_body.thinking`，那我就在 `extra_body.thinking` 里写 `disabled`。"这是一种"对称性约束"——只要用户写好了启用配方，关闭配方 DeerFlow 自己能算出来。

**特例：CodexChatModel**（`factory.py:120-133`）。Codex Responses 端点不接受 `max_tokens` / `max_output_tokens`，factory 在构造前把它们 pop 掉，并把 thinking 状态翻译成 `reasoning_effort`：关闭时设为 `"none"`，启用且没指定档位时默认 `"medium"`。这是"屏蔽上游限制"的典型写法——用户在 config.yaml 里写不写 `max_tokens` 都不会让请求 400。

**特例：MindIEChatModel**（`factory.py:137-139`）。强制 `max_retries=1`，避免 MindIE 偶尔 0-token 输出引发的级联超时。

**stream_usage 自动开关**（`factory.py:34-47, 142-148`）。LangChain 的 `BaseChatOpenAI` 只有在不设 `base_url` 时才默认开 `stream_usage=True`——但 DeerFlow 大量场景跑在 OpenAI-compatible gateway 上（豆包、DeepSeek、Doubao），那些场景下 stream_usage 默认是关的，导致 `TokenUsageMiddleware` 拿到一片空数据。factory 在这里替用户做主：只要走了 base_url 且没显式配置，自动加上 `stream_usage=True`。

---

## 10.5 Patched Providers：上游不修就自己修

LangChain 的 provider 适配器质量参差。DeerFlow 自带三个 patched 版本，每个都对应一类已知 bug：

**`patched_openai.py:31` PatchedChatOpenAI**——给 Gemini 用。Gemini 在 thinking 模式下，每个 tool_call 会带一个 `thought_signature`，下一轮请求必须把它原样回灌，否则 API 返回 `400 INVALID_ARGUMENT: missing thought_signature`。LangChain 的标准序列化会丢掉这个字段。Patched 版本在 `_get_request_payload` 里从 `additional_kwargs["tool_calls"]` 把 signature 拷回 outgoing payload（`patched_openai.py:94-132`）。

**`patched_deepseek.py:17` PatchedChatDeepSeek**——给 DeepSeek-Reasoner / 火山豆包 / Kimi 用。这些 reasoning 模型要求多轮对话里每条 assistant 消息都带回 `reasoning_content`，否则报错。LangChain 的 `ChatDeepSeek` 把 `reasoning_content` 收到 `additional_kwargs` 里却不回灌，patched 版本在请求时把它放回 payload（`patched_deepseek.py:34-73`）。

**`patched_minimax.py:98` PatchedChatMiniMax**——给 MiniMax M2.5 用。MiniMax 通过 `extra_body.reasoning_split=true` 返回结构化 `reasoning_details`，LangChain 完全不识别这个字段。Patched 版本在请求时强制写入 `reasoning_split=true`，在响应时把 `reasoning_details` 映射回 `additional_kwargs.reasoning_content`，并兼容 inline `<think>...</think>` 标签的剥离。

这三个文件总共 400 多行，全是为了"用户不必感知厂商差异"——他们在 `config.yaml` 里只是把 `use:` 换成 `deerflow.models.patched_*:Patched*` 而已。这就是反射派"以 module path 为唯一锚点"的一个直接红利：换 patched 实现等于换一行字符串。

`vllm_provider.py:159` 的 `VllmChatModel` 类似，它给 vLLM 0.19.0 的 Qwen reasoning 模型保留 `reasoning` 字段（标准 ChatOpenAI 会丢），并把 DeerFlow 配置层的 `thinking` 别名映射到 vLLM 真正认识的 `enable_thinking`（`vllm_provider.py:39-62`）。`mindie_provider.py:162` 的 `MindIEChatModel` 走得更远——它直接重写 tool call 的序列化协议，因为 MindIE 用的是非 JSON 的 XML 格式 `<tool_call><function=foo><parameter=x>...</parameter></function></tool_call>`，需要在请求时把 LangChain 的 tool_calls 折叠成 XML、在响应时反向解析回 LangChain 标准结构。

---

## 10.6 CLI-backed Provider：本章重点

DeerFlow 内置两个特殊形态的 provider，它们不走"标准 API key + 标准 endpoint"路径，而是"借用"用户本地 CLI 的登录态。

### 10.6.1 ClaudeChatModel：Claude Code OAuth

`claude_provider.py:44` 的 `ClaudeChatModel` 继承 `ChatAnthropic`，但能识别两种 auth：

- 标准 API key（`x-api-key` header）——和原生 ChatAnthropic 一模一样。
- Claude Code OAuth token（`Authorization: Bearer` header）——通过 token 前缀 `sk-ant-oat` 识别（`credential_loader.py:29`）。

OAuth 模式下，`model_post_init`（`claude_provider.py:69-126`）会做四件事：

1. **凭证加载**——先看 `anthropic_api_key` 是否已经被 config 给了；没给则调 `load_claude_code_credential()`。
2. **token 类型识别**——`is_oauth_token(current_key)` 检查前缀。
3. **header 改造**——加上 `anthropic-beta: oauth-2025-04-20,claude-code-20250219,interleaved-thinking-2025-05-14`（`credential_loader.py:26`），并把 prompt caching 强制关掉（OAuth 模式下 `cache_control` 块限 4 个，干脆不开）。
4. **client 补丁**——把 anthropic SDK client 上的 `api_key` 字段清空、`auth_token` 字段填上 OAuth token。SDK 用 `auth_token` 时会自动出 Bearer header。

OAuth 模式下还有一个隐藏要求：**system prompt 必须以 billing header 开头**。`_apply_oauth_billing`（`claude_provider.py:155-190`）在每个请求 payload 里强制把一个固定的 `x-anthropic-billing-header: cc_version=...` 文本块插到 system list 第 0 位，并附带一个用机器 hostname 哈希出来的 `metadata.user_id`。这是 Anthropic 给 Claude Code 流量做计费校验用的——不写就 401。

**凭证多源加载顺序**（`credential_loader.py:149-195`）画成流程图：

```
                   load_claude_code_credential()
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │ 1. $CLAUDE_CODE_OAUTH_TOKEN             │
        │    或 $ANTHROPIC_AUTH_TOKEN             │  ──hit──> 直接拿 token，
        │    （直接环境变量）                       │           source = "claude-cli-env"
        └─────────────────────────────────────────┘
                              │ miss
                              ▼
        ┌─────────────────────────────────────────┐
        │ 2. $CLAUDE_CODE_OAUTH_TOKEN_FILE_       │
        │    DESCRIPTOR                           │  ──hit──> os.read(fd)，
        │    （进程间安全 handoff，避免落盘）       │           source = "claude-cli-fd"
        └─────────────────────────────────────────┘
                              │ miss
                              ▼
        ┌─────────────────────────────────────────┐
        │ 3. $CLAUDE_CODE_CREDENTIALS_PATH        │
        │    指定的 JSON 文件                      │  ──hit──> 解析 claudeAiOauth.accessToken，
        │                                         │           检查 expiresAt
        └─────────────────────────────────────────┘
                              │ miss
                              ▼
        ┌─────────────────────────────────────────┐
        │ 4. ~/.claude/.credentials.json          │
        │    （Claude Code CLI 在非 macOS 默认位置）│  ──hit──> 同上
        └─────────────────────────────────────────┘
                              │ miss
                              ▼
                          return None
                  （ClaudeChatModel fallback 到
                   $ANTHROPIC_API_KEY 或报错）
```

**为什么 macOS 不自动 probe Keychain？** 这是一个有意识的 UX 决策。`scripts/export_claude_code_oauth.py:1-7` 的 docstring 写得直白：

> This helper is intentionally manual. DeerFlow runtime does not probe Keychain.

如果 DeerFlow 在 macOS 启动时自动调 `security find-generic-password`，会触发系统弹窗向用户索要权限——而这个调用发生在一个长跑的 daemon（gateway）进程里，弹窗时机不可控；如果 DeerFlow 跑在 Docker / 沙盒里，Keychain 根本不可达，自动 probe 只会徒增 noise。维护者把 Keychain bridge 做成一个独立 CLI（`scripts/export_claude_code_oauth.py`），让用户自己决定什么时候导出 token、导到哪：

```bash
python scripts/export_claude_code_oauth.py --print-export
# 输出：export CLAUDE_CODE_OAUTH_TOKEN='sk-ant-oat01-...'

python scripts/export_claude_code_oauth.py \
  --write-credentials ~/.deer-flow/.claude-credentials.json
# 用 $CLAUDE_CODE_CREDENTIALS_PATH 指给 deerflow
```

这是一种"runtime 不主动碰系统敏感面，工具链给出显式 bridge"的工程哲学——和 12-Factor 的"配置走环境变量"一脉相承。

### 10.6.2 CodexChatModel：OpenAI Codex CLI

`openai_codex_provider.py:61` 的 `CodexChatModel` 不继承 `ChatOpenAI`，它直接继承 `BaseChatModel`，自己 SSE 流式调用 `https://chatgpt.com/backend-api/codex/responses`。这是 Codex CLI 内部用的 endpoint，凭证从 `~/.codex/auth.json` 加载（`credential_loader.py:198-219`）。

凭证 schema 兼容了两个版本：legacy 顶层 `{ "access_token", "account_id" }` 和当前 nested `{ "tokens": { "access_token", "account_id" } }`。这种兼容写法很常见——CLI 的版本演进会改文件结构，运行时多 fallback 一层就稳定多了。

CodexChatModel 的几个工程取舍点：

- **没暴露 `max_tokens`**。Codex Responses 端点直接拒绝这个字段。factory 在构造前 pop 掉（`factory.py:123`）。这是"屏蔽上游限制 vs 暴露给用户"的典型决策——把上游的不规范行为吞在最靠近 provider 的地方。
- **`reasoning_effort` 是必填**。`reasoning: {"effort": ..., "summary": "detailed"}` 在 payload 里永远存在（`openai_codex_provider.py:215`）。`reasoning_effort="none"` 是 Codex 自己的"不思考"档位，不是省略字段。
- **必须 `stream=True`**。Codex 端点不支持非流式，CodexChatModel 自己实现 SSE 解析（`openai_codex_provider.py:248-293`），把 streaming output 累计成完整 `response`，再走 LangChain 的 `_generate` 接口返回 `ChatResult`。
- **`store=False`**。不让 OpenAI 那边持久化对话——和 `chatgpt.com/backend-api` 这条 endpoint 的语义匹配，凭证是 ChatGPT 账号级而不是 OpenAI Platform key 级。
- **必须发 `originator: codex_cli_rs`** header（`openai_codex_provider.py:226`）。这是 Codex 端点鉴权链上的一环——少这个 header 直接 403。

CodexChatModel 自己实现 `bind_tools`（`openai_codex_provider.py:418-460`）：它把 LangChain `BaseTool` 转成 Codex Responses API 期望的 `{type: function, name, description, parameters}` 格式。注意 Codex 用的是顶层 `name` 而不是嵌套的 `function.name`，这是 Responses API 与 Chat Completions API 的协议差异。

### 10.6.3 MindIE / vLLM：自部署模型

这两个 provider 走的是"用户自己部署模型 + DeerFlow 客户端连接"的形态，凭证逻辑简单（base_url + 可选 api_key），核心问题在协议适配。已经在 §10.5 提到。值得点出：vLLM 的 thinking 配置位置经过两次演变，DeerFlow 的 `_normalize_vllm_chat_template_kwargs`（`vllm_provider.py:39-62`）做了向后兼容——用户用旧的 `thinking: true` 还是新的 `enable_thinking: true` 都能跑。

---

## 10.7 credential_loader 的工程模式

`credential_loader.py` 是一个独立模块，没有任何 LangChain 依赖。这种"凭证加载抽成纯函数模块"的做法在工程上有三个直接收益：

1. **可测**——单测里 `monkeypatch` 环境变量、`tmp_path` 给 fake credentials.json 就能覆盖所有分支，不需要 mock 整个 ChatAnthropic。
2. **可审计**——所有"读敏感信息"的入口都集中在一个文件，security review 只需看这一个文件就能列出 DeerFlow 会读哪些 env / 文件。
3. **可复用**——同一个 `load_claude_code_credential` 既给 ClaudeChatModel 用，也可以给 ACP 子代理 / 测试脚本用。

它的核心模式是"源优先级 + 回退"：每个加载函数返回 `Credential | None`，调用方按"先环境、再 fd、再文件"的固定顺序尝试。每条路径都附带 `source` 字段（`"claude-cli-env"` / `"claude-cli-fd"` / `"claude-cli-file"`），日志里能直接看到这次启动用的是哪一路凭证。

---

## 10.8 OpenAI Responses API：`use_responses_api` / `output_version`

OpenAI 在 GPT-5 这一代引入了 `/v1/responses`，它和老 `/v1/chat/completions` 不是同一个 endpoint：返回结构、tool call 协议、reasoning summary 都不一样。LangChain 的 `ChatOpenAI` 在新版里支持通过两个 flag 切到 Responses 协议：

```yaml
- name: gpt-5-responses
  use: langchain_openai:ChatOpenAI
  model: gpt-5
  api_key: $OPENAI_API_KEY
  use_responses_api: true
  output_version: responses/v1
```

DeerFlow 没自己 patch 这个能力——只是在 `ModelConfig`（`config/model_config.py:16-23`）里把这两个字段挂出来，让 factory 自然透传给 ChatOpenAI 构造函数。这是反射派的"最小干预"美学：既然 LangChain 上游能干，DeerFlow 不重复造轮子。

---

## 10.9 一段完整的 `config.yaml` models 示例

把所有形态摆在一起：

```yaml
models:
  # 标准 OpenAI（首位即默认）
  - name: gpt-4o
    display_name: GPT-4o
    use: langchain_openai:ChatOpenAI
    model: gpt-4o
    api_key: $OPENAI_API_KEY
    max_tokens: 4096
    temperature: 0.7
    supports_vision: true

  # OpenAI Responses API（GPT-5）
  - name: gpt-5-responses
    display_name: GPT-5 (Responses API)
    use: langchain_openai:ChatOpenAI
    model: gpt-5
    api_key: $OPENAI_API_KEY
    use_responses_api: true
    output_version: responses/v1
    supports_reasoning_effort: true

  # Anthropic 原生（API key 模式）
  - name: claude-3-5-sonnet
    use: langchain_anthropic:ChatAnthropic
    model: claude-3-5-sonnet-20241022
    api_key: $ANTHROPIC_API_KEY
    max_tokens: 8192
    supports_vision: true
    when_thinking_enabled:
      thinking: { type: enabled }
    when_thinking_disabled:
      thinking: { type: disabled }

  # Claude Code OAuth（CLI-backed）
  - name: claude-sonnet-4.6
    display_name: Claude Sonnet 4.6 (Claude Code OAuth)
    use: deerflow.models.claude_provider:ClaudeChatModel
    model: claude-sonnet-4-6
    max_tokens: 16384
    supports_thinking: true
    enable_prompt_caching: true   # OAuth 模式会被自动覆盖为 false

  # OpenAI Codex CLI（CLI-backed，无 max_tokens）
  - name: gpt-5.4-codex
    display_name: GPT-5.4 (Codex CLI)
    use: deerflow.models.openai_codex_provider:CodexChatModel
    model: gpt-5.4
    supports_thinking: true
    supports_reasoning_effort: true

  # Gemini via OpenAI 兼容网关 + thinking（必须用 PatchedChatOpenAI）
  - name: gemini-2.5-pro-thinking
    use: deerflow.models.patched_openai:PatchedChatOpenAI
    model: google/gemini-2.5-pro-preview
    api_key: $GEMINI_API_KEY
    base_url: https://your-gateway/v1
    max_tokens: 16384
    supports_thinking: true
    supports_vision: true
    when_thinking_enabled:
      extra_body: { thinking: { type: enabled } }

  # DeepSeek-Reasoner（必须用 PatchedChatDeepSeek）
  - name: deepseek-reasoner
    use: deerflow.models.patched_deepseek:PatchedChatDeepSeek
    model: deepseek-reasoner
    api_key: $DEEPSEEK_API_KEY
    max_tokens: 8192
    supports_thinking: true
    when_thinking_enabled:
      extra_body: { thinking: { type: enabled } }
    when_thinking_disabled:
      extra_body: { thinking: { type: disabled } }

  # 自部署 vLLM Qwen
  - name: qwen3-vllm
    use: deerflow.models.vllm_provider:VllmChatModel
    model: Qwen/Qwen3-32B
    base_url: http://vllm-server:8000/v1
    api_key: dummy
    supports_thinking: true
    when_thinking_enabled:
      extra_body:
        chat_template_kwargs: { enable_thinking: true }
    when_thinking_disabled:
      extra_body:
        chat_template_kwargs: { enable_thinking: false }
```

这一段 yaml 跨越七种 provider 形态，但 deerflow 自身没有任何"if model is x"的分支——所有差异都被 `use:` 字符串、`when_thinking_*`、和（极少数情况下）一个 patched provider 类承载。

---

## 10.10 工程启示

回头看这套模型层，它的所有设计选择都围绕一个核心认知：**模型生态的变化速度远快于业务代码的演进速度**。三个具体的工程启示：

**1. 反射加载是开放扩展的关键，前提是早 fail 并给好 hint**。如果只做反射不做 hint，用户在 `config.yaml` 里打错一个字符就会面对一坨陌生的 stacktrace。`resolvers.py:11-22` 的 `_build_missing_dependency_hint` 是反射派"敢于面对用户"的勇气来源。

**2. patched_* 是"上游不修就自己修"的现实主义**。LangChain 的 provider 适配器永远会有跟不上厂商更新的窗口期。等 PR merge 不现实，DeerFlow 的策略是 fork 到自己的命名空间下，等上游修好之后再删——`deerflow.models.patched_*` 的存在本身就是临时性的，是"现在能用"压倒"未来更优雅"的取舍。

**3. 凭证加载的多源策略对应多种部署形态**。本地 dev 喜欢 `~/.claude/.credentials.json`，Docker 喜欢环境变量，CI 喜欢文件描述符（避免 token 进 process list），macOS 个人开发者偶尔需要 Keychain bridge。`credential_loader.py` 把这五种部署形态都纳入单一函数的 fallback 链，没让任何一种成为"主路"——这是"无主语优先级"的设计美学：每条路都是平等公民。

第 11 章我们把视角从模型层移到 sandbox 层，看 DeerFlow 怎么用同一种"反射 + 抽象接口"的套路，把"agent 的电脑"做成可插拔的 provider。
