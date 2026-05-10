# 第 14 章 IM Channels、Embedded Python Client 与 MCP 集成

> 一个 agent 写完，下一步永远是"怎么让别人用上"。Web UI 是默认答案，但远不是唯一答案：产品同学想在飞书群里 @bot；测试同学想用 Python 脚本批量跑回归；外部团队想把自己家的 MCP server 接进来。这三件事看上去毫不相关，但它们要解决的是同一个问题——**agent runtime 如何向外暴露入口、又如何向外索取能力**。本章把 DeerFlow 在这两个方向上的全部胶水扒开看：IM Channels 是"用户从外面进来"，Embedded Client 是"开发者从里面进来"，MCP 是"工具/数据从外面进来"。

## 14.1 第一节：IM Channels——统一入口架构

### 14.1.1 为什么需要多入口？

如果只盯着 Web UI 看，agent runtime 的边界很容易画歪——一会儿把状态藏在 React 状态机里，一会儿把鉴权写进 cookie。一旦多了一个入口，这些 hardcode 就开始漏：IM bot 没有浏览器 session、没有 cookie，鉴权全得重做；批处理脚本根本没有 UI，需要换一种方式表达 thread / file 上下文；外部 SDK 用户更不可能照搬前端的状态管理。DeerFlow 在落地之初就确定了一个铁律：**runtime 是引擎，入口可以无限多**。具体到当前代码库，入口至少包括：

- 浏览器（Next.js 前端，走 `/api/langgraph/*`）；
- IM 平台（飞书 / Slack / Telegram / DingTalk / WeChat / WeCom / Discord）；
- API client（`langgraph-sdk` 直连）；
- Embedded（`DeerFlowClient`，进程内调用，不经过 HTTP）。

这些入口共享同一个 LangGraph 图、同一份 `config.yaml`、同一份 thread/memory/skills 数据，差别只在协议层和会话语义。把这些差别封装在 `app/channels/` 之下，就构成了"统一入口架构"。这一节先讲 IM 这一支，14.2 节讲 Embedded，14.3 节讲与之对偶的 MCP——也就是"能力从外部进来"的方向。

### 14.1.2 抽象骨架：base / manager / service / message_bus

理解 IM Channels 的最快路径是看四个文件如何分工：

- `app/channels/base.py:14`——`Channel` 抽象基类，定义 `start / stop / send / send_file / receive_file` 五个生命周期方法。
- `app/channels/message_bus.py:117`——`MessageBus`，async 内存队列加 callback 列表，把"channel ↔ dispatcher"解耦。
- `app/channels/manager.py:541`——`ChannelManager`，从 bus 消费 inbound、调用 LangGraph SDK 跑 agent、把结果发回 bus。
- `app/channels/service.py:55`——`ChannelService`，从 `config.yaml` 读取 `channels.*` 段，启动并管理一批 channel 实例。

它们之间的数据流如下：

```
   外部 IM 平台              channel impl                     bus                 manager              LangGraph                外部 IM 平台
   ┌─────────┐  WS/Webhook  ┌──────────┐  publish_inbound  ┌───────┐  get_inbound ┌────────┐  HTTP   ┌──────────┐  HTTP   ┌────────┐
   │ Feishu  │ ───────────▶ │ Feishu   │ ────────────────▶ │ queue │ ───────────▶ │ Manager│ ──────▶ │ Gateway  │ ──...─▶ │ agent  │
   │ Slack   │              │ Channel  │                   │       │              │        │         │ runtime  │         │ runs   │
   └─────────┘              └──────────┘                   └───────┘              └────────┘         └──────────┘         └────────┘
                                  ▲                              │                       │
                                  │ subscribe_outbound           │ publish_outbound      │ runs.wait/runs.stream
                                  │                              ▼                       │
                                  └────── _on_outbound ◀─── callbacks ◀──────────────────┘
                                              │
                                              ▼ send / send_file
                                          外部 IM 平台
```

`base.Channel._on_outbound` 是个共性细节（`backend/app/channels/base.py:91-112`）：当 manager 把 outbound 推到 bus 上，bus 会把同一条消息广播给所有已订阅的 callback；每个 channel 的 callback 内部先按 `msg.channel_name == self.name` 做过滤，命中再走 `send`，最后才发文件。**文本失败就跳过文件上传**——避免出现"附件先到、说明文字没到"的混乱。

`message_bus.MessageBus`（`backend/app/channels/message_bus.py:131-173`）只有两个方法：`publish_inbound` 入队，`publish_outbound` 广播。它本身没有任何业务逻辑，是真正的"哑管道"。这种刻意的简单换来的是任何 channel 都不需要知道其他 channel 存在。

`ChannelService.from_app_config`（`backend/app/channels/service.py:82-94`）从 `AppConfig.model_extra["channels"]` 里挖配置——这一段在 `AppConfig` 里以 `extra="allow"` 形式接住，正是为了让 channel 配置作为可选扩展项，不污染核心 schema。

### 14.1.3 ChannelManager：dispatcher 的工程细节

manager 是整套 IM 集成里最复杂的单文件，承担了"协议映射 + 会话恢复 + 流式调度"三件事。

**会话恢复**。每个 inbound 进来时，manager 先查 `ChannelStore`（`backend/app/channels/manager.py:750`）：

```python
thread_id = self.store.get_thread_id(msg.channel_name, msg.chat_id, topic_id=msg.topic_id)
if thread_id is None:
    thread_id = await self._create_thread(client, msg)
```

`ChannelStore` 用 `<channel>:<chat_id>[:<topic_id>]` 作主键（`backend/app/channels/store.py:74-78`）。`topic_id` 的存在是为了支持"同一个 chat 下分话题"——Slack 用 `thread_ts` 作 topic，飞书用 message 的 thread_ts，Telegram 在私聊里干脆为空。store 写入用临时文件 `replace` 做原子写（`backend/app/channels/store.py:56-70`），单文件 JSON 写盘已经够 PoC 用了，更高并发时换数据库即可。

**协议映射**。manager 用的是 `langgraph-sdk` 的 async client，跟前端走的是同一套接口（`backend/app/channels/manager.py:638-649`）。这里有个安全细节——manager 注入了内部鉴权 header 和一对配套的 CSRF cookie/header：

```python
self._client = get_client(
    url=self._langgraph_url,
    headers={
        **create_internal_auth_headers(),
        CSRF_HEADER_NAME: self._csrf_token,
        "Cookie": f"{CSRF_COOKIE_NAME}={self._csrf_token}",
    },
)
```

这是因为 IM channel worker 没有浏览器 session，但 Gateway 的 CSRF 中间件依然会校验。直接用进程级别的内部 auth，比给 channel 单独开后门更干净。

**流式调度**。`CHANNEL_CAPABILITIES`（`backend/app/channels/manager.py:40-48`）声明了哪些 channel 支持流式增量更新。飞书 / WeCom 有 `supports_streaming=True`，因为它们的 SDK 允许 patch 已发出的卡片消息；Slack / Telegram / DingTalk（默认模式）则是 `False`，因为它们没有"修改已发消息"的便捷 API，只能等 agent 跑完一次性发文本。

对应到代码：流式 channel 走 `_handle_streaming_chat`（`backend/app/channels/manager.py:829`），调用 `client.runs.stream(stream_mode=["messages-tuple", "values"])`，把累积文本节流后多次 `publish_outbound(is_final=False)`，最后 `is_final=True` 收尾；非流式 channel 走 `client.runs.wait`（`backend/app/channels/manager.py:790`）一次拿到完整结果。`STREAM_UPDATE_MIN_INTERVAL_SECONDS = 0.35`（`backend/app/channels/manager.py:37`）是防抖阈值——避免每个 token delta 都触发一次 IM API 调用，被频控直接 ban 掉。

### 14.1.4 跨渠道共性挑战

把所有 channel 实现拉在一起看，会发现它们要解决的边界问题是高度重叠的：

**鉴权差异**。飞书用 `app_id + app_secret` 走 WebSocket 长连接（`backend/app/channels/feishu.py:112-120`），Slack 是 `bot_token + app_token` 走 Socket Mode（`backend/app/channels/slack.py:67-79`）。前者由 `lark-oapi` 内部维护 token；后者完全交给 `slack-sdk`。两者共同的工程坑是：**SDK 的事件循环很可能跟主进程的 uvloop 冲突**。飞书的处理特别典型——它在独立线程里 patch 掉 SDK 的模块级 loop（`backend/app/channels/feishu.py:139-171`）：

```python
def _run_ws(self, app_id: str, app_secret: str, domain: str) -> None:
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    import lark_oapi.ws.client as _ws_client_mod
    _ws_client_mod.loop = loop  # 替换 SDK 在 import 时缓存的 loop
    ws_client = lark.ws.Client(...)
    ws_client.start()
```

如果不做这一步，`Client.start()` 内部的 `loop.run_until_complete()` 会因为主线程 uvloop 已经在跑而抛 `RuntimeError`。这种"SDK 私自缓存了一个 module-level loop"的反模式，在 Python IM SDK 里其实相当常见。

**文件附件转发**。这是 IM 集成里最容易被低估的复杂度。两条方向：

- **入站（user → agent）**：用户在 IM 里上传文件，agent 必须能在 sandbox 里读到。`Channel.receive_file`（`backend/app/channels/base.py:114-130`）是 hook 点，飞书在 `feishu.py:290-395` 实现：先调 `GetMessageResource` 拿字节流，再写入 `paths.sandbox_uploads_dir(thread_id)`，然后把 `[image]` / `[file]` 占位符替换成 `/mnt/user-data/uploads/<filename>` 虚拟路径。这一步**必须发生在 manager 把 text 拼进 prompt 之前**——`backend/app/channels/manager.py:764-770` 体现得很清楚：

  ```python
  if msg.files:
      service = get_channel_service()
      channel = service.get_channel(msg.channel_name) if service else None
      msg = await channel.receive_file(msg, thread_id) if channel else msg
  ```

  另外 `manager._ingest_inbound_files`（`backend/app/channels/manager.py:433-511`）还有一条统一通道：对没有特定 `receive_file` 实现的 channel（比如 Slack/Telegram），用 channel 注册的 `INBOUND_FILE_READERS` 下载 URL 字节，然后走通用上传管道写到 `uploads/`。

- **出站（agent → user）**：agent 用 `present_files` 工具产出附件，manager 把虚拟路径解析成宿主机文件后，按 channel 实现的 `send_file` 上传。这里的安全约束写在 `_resolve_attachments`（`backend/app/channels/manager.py:356-403`）里——**只允许 `/mnt/user-data/outputs/` 下的文件**，并且 `resolve()` 之后要 `relative_to(outputs_dir)`，防止路径穿越。这道闸门很重要：没有它的话，agent 一旦被 prompt injection 诱导调一次 `present_files("/mnt/user-data/uploads/secret.pdf")`，IM 就直接把别人上传的文件发回攻击者。

**消息长度分段**。各平台对单条消息长度上限不一致——飞书富文本可以非常长，Slack 单 block ~3000 字符，Telegram 4096 字符。当前实现的策略是：**让 LLM 自己注意长度**（system prompt 里有提示），运行时不做硬切。这是一个保留的妥协项——理由是"切了会破坏 markdown 结构"，更优雅的做法是按段落智能切，列入未来工作。

**Markdown 转换**。Slack 的富文本格式是 mrkdwn，跟标准 Markdown 在 `**bold**`、列表、链接语法上都有差异。`backend/app/channels/slack.py:9` 用了 `markdown_to_mrkdwn` 这个第三方库做单向翻译——`SlackChannel.send` 在 `chat_postMessage` 之前一律 `_slack_md_converter.convert(msg.text)`（`backend/app/channels/slack.py:104`），让 agent 始终输出标准 Markdown，channel 实现负责"方言适配"。飞书的卡片消息则走另一套——飞书有自己的 JSON schema（element + body 嵌套结构），由 `feishu.py` 内部把 Markdown 渲染成卡片元素，所以 patch 时整张卡片都是结构化对象，可以局部更新文字而不破坏元素布局。

**流式 vs 全量**。如 14.1.3 所述，差异已经被 `CHANNEL_CAPABILITIES` 收敛到 manager 层，channel 实现几乎不需要关心。但飞书的"卡片 patch"是个特例——它要求 channel 自己记住 `_running_card_ids[chat_id]`（`backend/app/channels/feishu.py:57`），后续每次更新都 `PatchMessageRequest` 同一张卡片，而不是每次都新发。

**Thread 关联**。IM 的"thread"（飞书的 message thread / Slack 的 `thread_ts` / Telegram 的 reply_to）必须同时映射到 DeerFlow 的 `thread_id`，否则用户在同一个群发两条消息，bot 会以为是两个独立会话。`InboundMessage.topic_id`（`backend/app/channels/message_bus.py:55-59`）就是这层映射的载体——Slack 用 `thread_ts` 同时作 `topic_id` 和 IM thread 锚点（`backend/app/channels/slack.py:240-257`）。

这个设计的微妙之处是：**Slack 不开 thread 时也会有 `thread_ts`**——它就是消息自己的 ts。所以 Slack 的"非线程消息"会被当成一个只有一条根消息的 topic，每发一条新消息就开一个新 thread（一次性 Q&A）。如果用户主动在某条消息上点了"回复线程"，后续回复的 `thread_ts` 都指向那条根消息，就形成了一个持久会话。这种"以 IM 平台的线程语义为准"的策略让 bot 行为契合用户预期：群里随手问一句不污染历史，开了 thread 就是"这是一段连续对话"。

**多用户与权限**。Slack 的 `allowed_users`（`backend/app/channels/slack.py:51`）是个常被忽略的字段——线上群可能几百号人，没必要让 bot 给所有人响应。`_handle_message_event`（`backend/app/channels/slack.py:230-233`）在解析时就直接过滤掉 `allowed_users` 之外的来人。这种白名单写在 `config.yaml` 里、不依赖 IM 平台 RBAC——简单粗暴但有效。Feishu 暂时没有同等机制，需要的话可以在 `_on_message` 里加一道过滤。

### 14.1.5 commands.py：渠道斜杠命令

`commands.py` 极简，只有一个常量（`backend/app/channels/commands.py:11-20`）：

```python
KNOWN_CHANNEL_COMMANDS: frozenset[str] = frozenset(
    {"/bootstrap", "/new", "/status", "/models", "/memory", "/help"}
)
```

把命令集中在一个文件里看似过度工程，实际上是为了**让 channel 解析器和 manager dispatcher 自动同步**。飞书在 `feishu.py:22-25` 里直接 `import KNOWN_CHANNEL_COMMANDS` 来判断 inbound 是 chat 还是 command；manager 在 `_handle_command`（`backend/app/channels/manager.py:937-992`）里做实际处理。新加一个 `/skills` 命令？只需要在 commands.py 加一行加 manager 加一个分支，所有 channel 自动识别。

`/bootstrap` 是其中最特别的命令（`backend/app/channels/manager.py:942-948`）——它把 inbound 包装成 chat，但额外注入 `extra_context={"is_bootstrap": True}`，让 lead agent 进入"创建新 custom agent"的引导流程。把这种"语义切换"做成命令而不是 UI 按钮，是为了让所有 channel 都能用上同一个 agent setup 流程。

### 14.1.6 channels.py 路由：运行时管理

`backend/app/gateway/routers/channels.py` 提供了两个最小 API（`channels.py:25-52`）：`GET /api/channels/` 列出所有 channel 的启停状态，`POST /api/channels/{name}/restart` 单独重启某个 channel。这套 API 的存在主要解决一个具体问题——**飞书/Slack 长连接断开后需要重连**。WebSocket 服务挂了、token 过期了、或者用户改了 `app_secret`，运维想立刻让 bot 重新上线，没有这两个 API 就只能重启整个 Gateway 进程。`ChannelService.restart_channel`（`backend/app/channels/service.py:138-152`）的实现也很直白——先 stop 旧实例、然后用最新配置重新 `_start_channel`，状态保持在 `_channels: dict[str, Channel]` 这一份内存里，不影响其他 channel。

### 14.1.7 store.py：渠道会话状态持久化

ChannelStore 的 schema 简单到只有一层（`backend/app/channels/store.py:19-29`）。两个细节值得记住：

1. **写入用线程锁 + 原子重写**（`backend/app/channels/store.py:97-107`）。多 channel 并发写入完全可能，单进程 thread lock 在 PoC 阶段够用；上量后换 SQLite 或 Redis 即可。
2. **删除支持级联**（`backend/app/channels/store.py:109-137`）。指定 `topic_id` 删单条，不指定就把同一 chat 下所有 topic 全删——对应"用户在群里跑 `/reset`"这种操作。

## 14.2 第二节：Embedded Python Client

### 14.2.1 DeerFlowClient 的定位

如果说 IM Channels 是"用户从外面进来"，那 `DeerFlowClient` 就是"开发者从里面进来"。它存在的理由很直接：**Jupyter notebook、批处理脚本、CI 集成测试，全都不希望先起一个 Gateway HTTP 服务**。起一个 HTTP 服务意味着：要管理端口冲突、要处理 lifecycle、要在测试夹具里加 fixture 启停服务、要担心服务进程残留——这些代价对一段一次性的 notebook 探索来说全是负担。

`DeerFlowClient`（`backend/packages/harness/deerflow/client.py:80`）的特点是：

- 进程内运行，不依赖 FastAPI；
- 和 Gateway 共享同一份 `config.yaml`、同一份 `extensions_config.json`、同一份 `users/{user_id}/` 数据；
- 返回值结构与 Gateway API 的 Pydantic 模型对齐，由 `tests/test_client.py::TestGatewayConformance` 保证不漂移。

这意味着开发者可以在 notebook 里写：

```python
from deerflow.client import DeerFlowClient
client = DeerFlowClient()
print(client.chat("帮我看一下这个 PDF 里的关键结论", thread_id="exp-2026-05-10"))
```

而生产环境同样的 prompt 走的是 Gateway HTTP——业务侧不感知差异。

### 14.2.2 同步 API 设计：chat() / stream()

Web 服务用 async 是政治正确，但 notebook 用户用 async 就是反人类。`DeerFlowClient.stream` 是个 **sync generator**（`backend/packages/harness/deerflow/client.py:489-495`）：

```python
def stream(self, message: str, *, thread_id: str | None = None, **kwargs) -> Generator[StreamEvent, None, None]:
```

调用方式是最朴素的 `for event in client.stream(...)`，不需要 `asyncio.run`、不需要 event loop。这背后是 LangGraph 的 `agent.stream(...)` 同步迭代器（`backend/packages/harness/deerflow/client.py:633-638`）：

```python
for item in self._agent.stream(
    state, config=config, context=context,
    stream_mode=["values", "messages", "custom"],
):
    ...
```

每个 `item` 都是 `(mode, chunk)` 元组。三种 mode 对应三类事件：

- `messages`——token 级 delta，AI 文本在这里以增量形式到达，每个 chunk 带 `id`，consumer 自己按 id 累积。
- `values`——节点完成时的全状态快照，包含 `title / messages / artifacts`。
- `custom`——业务侧通过 `StreamWriter` 推送的事件，原样转发。

LangGraph SDK 在 HTTP 层把 `messages` 改名叫 `messages-tuple`，`DeerFlowClient.stream` 把这一层差异拍平：对外只暴露 `messages-tuple`，让 embedded consumer 和 SSE consumer 写一样的 switch。这种刻意保持的命名一致性，让从 embedded 切到 HTTP 的迁移成本接近零。

`chat()` 是 `stream()` 的便利封装（`backend/packages/harness/deerflow/client.py:762-792`），按 id 累积 delta、返回最后一条 AI 消息的全文。**为什么按 id 累积而不是直接 `result += delta`**？因为 agent 跑一轮可能产出多条 AI message——比如 planner draft + 最终回答——简单累加会把 draft 和最终答案拼成一段乱码。按 id 分桶之后取最后那个 id 的全文，就只剩最终答案。

### 14.2.3 管理 API：跟 Gateway 共享同一份模块

DeerFlowClient 还实现了一整套 Gateway 等价方法（`backend/packages/harness/deerflow/client.py:798-1278`）：

| 类别 | 方法 |
|---|---|
| Models | `list_models`、`get_model` |
| MCP | `get_mcp_config`、`update_mcp_config` |
| Skills | `list_skills`、`get_skill`、`update_skill`、`install_skill` |
| Memory | `get_memory`、`reload_memory`、`get_memory_config`、`get_memory_status`、`create/update/delete_memory_fact` |
| Uploads | `upload_files`、`list_uploads`、`delete_upload` |
| Artifacts | `get_artifact` |
| Threads | `list_threads`、`get_thread` |

关键工程原则是：**这些方法全部从 `deerflow.uploads.manager`、`deerflow.skills.storage`、`deerflow.agents.memory.updater` 这些 harness 内的共享模块导入**。Gateway 的 router 也用同一批模块。结果就是"同一份业务逻辑、两个传输层（HTTP / 进程内）"——Gateway 修了一个 bug，Client 自动修复，反之亦然。

例如 `upload_files`（`backend/packages/harness/deerflow/client.py:1113-1210`）：和 Gateway router 的差别只有"接收 `Path` 对象而非 `UploadFile` 对象"和"在 event loop 里复用一个转换 worker 避免 ThreadPoolExecutor 泛滥"两点；核心的 `claim_unique_filename / convert_file_to_markdown / ensure_uploads_dir` 都是 harness 共享。

### 14.2.4 三个 set 复盘：seen_ids / streamed_ids / counted_usage_ids

`stream()` 内部维护着三个 `set[str]`（`backend/packages/harness/deerflow/client.py:581-589`），这是整个 client 中工程性最强的部分：

```python
seen_ids: set[str] = set()
streamed_ids: set[str] = set()
counted_usage_ids: set[str] = set()
```

它们各自治一种"重复"问题：

- **`seen_ids`** 处理"同一条 message 在多个 values 快照里反复出现"。LangGraph 每个 node 完成都会推一次 `values` 事件，事件里的 `messages` 列表会包含历史上所有 message。如果不去重，consumer 会看到同一条 AI 文本被重复 emit 几十次。代码在 `backend/packages/harness/deerflow/client.py:697-700`：
  ```python
  if msg_id and msg_id in seen_ids: continue
  if msg_id: seen_ids.add(msg_id)
  ```
- **`streamed_ids`** 处理"同一条 AI 文本既被 messages mode 推了 delta、又出现在 values 快照里"的双发问题。`messages` mode 已经把 token 级 delta 推过一遍，`values` 模式如果再把同一条 message 的全文 emit 一次，前端会看到一段文字突然在最后被替换成完全相同的内容（视觉上是"闪一下"）——也可能导致 markdown 渲染器把同一段 reasoning 渲染两遍。代码在 `client.py:704-715`：消息已经在 `streamed_ids` 里，就只补 `additional_kwargs` 的元数据 delta，不重复发文本。
- **`counted_usage_ids`** 处理 token 计费的重复。LangGraph 在 messages mode 的最后一个 chunk 和 values 快照里都会带同一条 message 的 `usage_metadata`——而 `usage_metadata` 是 cumulative 的，不去重直接累加会让 token 数翻倍。`_account_usage`（`client.py:592-617`）先查 `counted_usage_ids`，命中就直接 return None，确保每个 message id 的 usage 只被计入一次。

这三个 set 看起来朴素，但它们对应着"LangGraph 的 stream_mode 在不同抽象层有不同语义"这个深层事实——`messages` 是 token-level、`values` 是 graph-state-level、`usage` 是 cumulative。砸进去几百行 streaming 测试（`tests/test_client.py`）才把不变量钉死，没有捷径可走。

更深一层的工程教训是：**双发问题不是一个 bug，而是 LangGraph 的"stream_mode 之间没有 mutual exclusion"这个设计抉择带来的必然后果**。LangGraph 选择让每种 stream_mode 独立完整——subscribe `values` 就拿到全部状态快照，subscribe `messages` 就拿到全部 message 增量。如果两个都 subscribe，开发者要自己处理交集去重。`DeerFlowClient.stream` 同时 subscribe `["values", "messages", "custom"]` 是因为前端需要这三种事件分别驱动不同 UI 区域（消息流、artifact 列表、自定义状态条），缺一不可。三个 set 是为了拿到这三种数据但不让它们彼此污染——这套思路在 Gateway 的 `StreamBridge` 里以另一份代码独立实现了一次（`backend/docs/STREAMING.md` 详细记录了两条路径如何保持语义一致）。

### 14.2.5 使用案例

**Jupyter 探索**：

```python
client = DeerFlowClient()
client.upload_files("notebook-thread", ["/path/to/data.xlsx"])
for ev in client.stream("分析这份销售数据，找出 Q1 增长最快的三个区域", thread_id="notebook-thread"):
    if ev.type == "messages-tuple" and ev.data.get("type") == "ai":
        print(ev.data.get("content", ""), end="", flush=True)
```

**集成测试**：

```python
def test_skill_installation_loop():
    client = DeerFlowClient()
    client.install_skill("./fixtures/test.skill")
    client.update_skill("test", enabled=True)
    response = client.chat("用 test skill 处理这段输入：xxx")
    assert "expected output" in response
```

**CI 脚本（回归用例对拍）**：批量跑历史 prompt、对比输出 diff，全程不依赖 HTTP 服务。

## 14.3 第三节：MCP 集成

### 14.3.1 MCP 是什么

MCP（Model Context Protocol）是 Anthropic 主导推出的"agent 与外部能力之间的标准协议"。它的定位类似 LSP 之于 IDE：**让任何 agent 平台和任何 tool/resource provider 之间不再需要 N×M 个 adapter，只要双方都说 MCP 就能联通**。

DeerFlow 接入 MCP 走 `langchain-mcp-adapters` 库——`MultiServerMCPClient` 帮我们把 MCP server 的 tool/resource 协议翻译成 LangChain 的 `BaseTool`，agent 拿到 tool 后跟普通工具没差。

### 14.3.2 三种传输

`deerflow.mcp.client.build_server_params`（`backend/packages/harness/deerflow/mcp/client.py:11-42`）支持三种传输：

```python
transport_type = config.type or "stdio"
if transport_type == "stdio":
    params["command"] = config.command
    params["args"] = config.args
    if config.env: params["env"] = config.env
elif transport_type in ("sse", "http"):
    params["url"] = config.url
    if config.headers: params["headers"] = config.headers
```

三者适用场景不同：

- **stdio**：MCP server 是本地进程，DeerFlow 用 `command + args` 启动它，通过 stdin/stdout JSON-RPC 通信。最适合 `npx @modelcontextprotocol/server-filesystem` 这种零部署本地工具。无网络开销，进程随 agent 起停。代价是必须用 `npx` / Python / 二进制等运行时——server 安装到哪、版本如何统一、credentials 通过 `env` 注入是否安全，都是 stdio 模式特有的运维问题。
- **sse**：远程 server 通过 Server-Sent Events 维持长连接。适合需要持续推事件的场景，比如订阅 GitHub webhook 流、订阅数据库 CDC 变更。SSE 还有一个隐含好处——它是单向的（server → client），用普通 HTTPS 端口就能穿透绝大多数企业防火墙。
- **http**：标准 RESTful，每次调用一次请求。适合多租户 SaaS 形态——一个 server 处理大量 agent 实例，跨网络部署灵活。配合 OAuth 之后，可以做"按用户 token 走不同租户上下文"——MCP server 本身无状态，权限完全由 token 决定。

### 14.3.3 OAuth 支持

HTTP/SSE MCP server 经常要鉴权。`deerflow.mcp.oauth`（`backend/packages/harness/deerflow/mcp/oauth.py`）实现了 token 自动获取/缓存/刷新：

- 支持的 grant：`client_credentials`、`refresh_token`（`oauth.py:85-99`）。
- 每个 server 一把锁（`oauth.py:31`），避免并发 refresh 把 server 打挂。
- **`refresh_skew_seconds`**（`oauth.py:67-70`）——token 还没真的过期、距离过期还有 60 秒时就主动刷新。这个 skew 解决的是分布式时钟漂移：如果 client 和 auth server 的时钟差 30 秒，临到过期才刷有可能拿到一个 server 觉得"刚好过期"的 token。
- `extensions_config.json` 里 `client_id` / `client_secret` 推荐用 `$MCP_OAUTH_CLIENT_SECRET` 这种形式（`backend/docs/MCP_SERVER.md:23`）——`ExtensionsConfig.resolve_env_variables`（`backend/packages/harness/deerflow/config/extensions_config.py:152-180`）会在加载时把 `$VAR` 替换成实际环境变量值；未解析的 placeholder 会被替换成空串而不是字面量 `$VAR`，避免下游 server 收到无意义 token。

OAuth 的注入分两阶段（`backend/packages/harness/deerflow/mcp/tools.py:84-93` 和 `oauth.py:122-137`）：

1. **初始连接**：`get_initial_oauth_headers` 把 Authorization header 塞进 server 配置，用于 tool discovery / session init 阶段。
2. **每次工具调用**：`build_oauth_tool_interceptor` 注册一个 `tool_interceptor`，在每次 tool call 前拿最新 token 注入 header。这样即使 token 在 session 中途过期，下次调用时会自动 refresh，不需要重启 client。

### 14.3.4 mcpInterceptors 自定义拦截器

OAuth 是 DeerFlow 内置的拦截器；用户可以自己注册更多。`extensions_config.json` 顶层支持 `mcpInterceptors` 字段（`extensions_config.example.json:2-4`）：

```json
{
  "mcpInterceptors": ["my_package.mcp.auth:build_auth_interceptor"]
}
```

每个 entry 是 `module:variable` 格式的导入路径，被 `resolve_variable` 解析成一个无参 builder（`backend/packages/harness/deerflow/mcp/tools.py:101-118`）：

```python
for interceptor_path in raw_interceptor_paths:
    builder = resolve_variable(interceptor_path)
    interceptor = builder()
    if callable(interceptor):
        tool_interceptors.append(interceptor)
```

builder 必须返回一个 async interceptor，签名兼容 `MultiServerMCPClient` 的 `tool_interceptors`。一个典型用例是把 LangGraph 运行时的 `auth_token` 注入到每次 MCP 调用：

```python
def build_auth_interceptor():
    async def interceptor(request, handler):
        from langgraph.config import get_config
        metadata = get_config().get("metadata", {})
        headers = dict(request.headers or {})
        if token := metadata.get("auth_token"):
            headers["X-Auth-Token"] = token
        return await handler(request.override(headers=headers))
    return interceptor
```

工程上注意：拦截器异常**不会阻塞其他拦截器**——`tools.py:117-118` 把 builder 异常吞成 warning，单个坏 interceptor 不会导致整个 MCP 系统瘫痪。这种"宁可少 inject 一些 header 也不要让 agent 跑不起来"的容错策略，对生产环境来说至关重要。

### 14.3.5 缓存机制

MCP tool list 在每次启动 agent 时拉取代价不低——server 可能远程、可能 token 还要先 refresh。`deerflow.mcp.cache`（`backend/packages/harness/deerflow/mcp/cache.py`）做了三件事：

1. **进程级单例缓存**：`_mcp_tools_cache` 全局变量保存第一次 `get_mcp_tools()` 的结果（`cache.py:11`）。
2. **mtime 失效**：`_is_cache_stale`（`cache.py:31-53`）对比 `extensions_config.json` 的 mtime，文件被改动就把缓存清掉。这是为了让 Gateway router `PUT /api/mcp/config`（运行在另一个进程或同进程都行）保存新配置后，LangGraph 进程自动感知到。
3. **lazy 初始化兼容多 event loop**：`get_cached_mcp_tools`（`cache.py:82-130`）会判断是否在 LangGraph Studio 那种"loop 已经在跑"的环境里——如果是，启 ThreadPoolExecutor 在新线程里 `asyncio.run`；否则在当前 loop 跑 `run_until_complete`。

这套缓存让"开发时改 `extensions_config.json` 不需要重启服务"成为可能，是 hot-reload 体验的支柱。

需要警惕的是 mtime 失效**只往一个方向看**——文件被外部进程改动时 LangGraph 会感知到，但 LangGraph 进程内部修改就只能靠主动调 `reset_mcp_tools_cache()`。Gateway 的 `update_mcp_config` router（`backend/app/gateway/routers/mcp.py`）和 `DeerFlowClient.update_mcp_config`（`backend/packages/harness/deerflow/client.py:905-937`）都会主动 `reload_extensions_config()` 并清空 agent 缓存，这是为了同进程的修改能立刻反映到下一次 `chat()` 上——单靠 mtime 失效会因为同一时间点的修改和读取竞态而漏掉刚写下的变更。

### 14.3.6 完整配置示例

把上面所有要素拼成一份能跑的 `extensions_config.json`：

```json
{
  "mcpInterceptors": [
    "my_corp.mcp.audit:build_audit_interceptor"
  ],
  "mcpServers": {
    "filesystem": {
      "enabled": true,
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data/shared"],
      "env": {},
      "description": "本地文件系统访问"
    },
    "github": {
      "enabled": true,
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "$GITHUB_TOKEN" },
      "description": "GitHub 仓库操作"
    },
    "internal-api": {
      "enabled": true,
      "type": "http",
      "url": "https://api.internal.example.com/mcp",
      "oauth": {
        "enabled": true,
        "token_url": "https://auth.internal.example.com/oauth/token",
        "grant_type": "client_credentials",
        "client_id": "$INTERNAL_MCP_CLIENT_ID",
        "client_secret": "$INTERNAL_MCP_CLIENT_SECRET",
        "scope": "mcp.read mcp.write",
        "refresh_skew_seconds": 60
      }
    }
  },
  "skills": {
    "code-review": { "enabled": true }
  }
}
```

这一份配置同时覆盖了 stdio + 环境变量、stdio + GitHub token、HTTP + OAuth、自定义拦截器、skill 启用——是绝大多数生产部署的最小 superset。

## 14.4 综合：三种集成形态对比

回到本章开头的角度，`IM Channels`、`Embedded Client`、`MCP` 解决的是**完全不同方向**的问题：

```
                      ┌─────────────────────┐
                      │  Agent Runtime      │
                      │ (lead_agent + tools │
                      │  + sandbox + state) │
                      └─────────┬───────────┘
                                │
       ┌────────────────────────┼────────────────────────┐
       │                        │                        │
       ▼                        ▼                        ▼
  ┌─────────┐            ┌──────────────┐         ┌───────────┐
  │   IM    │            │   Embedded   │         │    MCP    │
  │ Channels│            │    Client    │         │  Servers  │
  └────┬────┘            └──────┬───────┘         └─────┬─────┘
       │                        │                        │
   外部用户                  内部开发者              外部能力
   "进来"                    "进来"                  "进来"
   (request 方向)            (request 方向)          (response 方向)
```

三者分别答了三个问题：

- **IM Channels**：用户从外部协议（飞书/Slack/...）发起请求，agent runtime 如何暴露入口？答：用 channel impl 把协议消息翻译成 `InboundMessage`，用 manager 把 agent 输出翻译成 `OutboundMessage`，用 message_bus 解耦两端。
- **Embedded Client**：开发者在自己的 Python 进程里跑 agent，runtime 如何暴露 in-process API？答：用 `DeerFlowClient` 共享 harness 模块，复用 Gateway 同一份业务逻辑，sync generator 兼容 notebook。
- **MCP**：agent 需要用外部团队提供的工具/数据，runtime 如何索取能力？答：用 stdio/sse/http 三种传输 + OAuth + 拦截器，把跨进程能力拍平成本地 tool。

## 14.5 工程启示

**第一，agent 是引擎，入口千变万化**。把 runtime（lead_agent + middleware + sandbox + thread_state）和入口（HTTP / IM / embedded）严格分开，是 DeerFlow 能在十几种渠道之间共享同一份 agent 逻辑的根本原因。任何在入口层 hardcode "Web UI 假设"的代码——比如把鉴权写死成 cookie、把会话 ID 写死成 query param——都会立刻反噬到 IM 集成和 embedded client 上。

**第二，共享 manager 避免实现漂移**。`uploads/manager`、`skills/storage`、`agents/memory/updater`——这些 harness 内的共享模块同时被 Gateway router、IM channel manager、DeerFlowClient 三方调用。任何一方修了一个 bug，其他两方自动受益。这就是为什么 `tests/test_client.py::TestGatewayConformance` 用 Pydantic schema 校验的工程价值——它把"Gateway 加了一个必填字段、Client 没跟上"这种漂移钉死在 CI。

**第三，对外接口越简单越好**。`MessageBus` 只有 `publish_inbound` / `publish_outbound`；`Channel` 只有 5 个抽象方法；`DeerFlowClient.stream` 只产出三种 event type。每多一层抽象都是潜在的不一致来源。当你新增一个 channel（比如 Discord），看一眼 `feishu.py` 和 `slack.py`，照着 `Channel` 抽象填空就行——这种"复制粘贴改改就能上线"的工程体验，是真正的可扩展性。

**第四，让"跨进程"对 agent 透明**。MCP 的所有努力——三种传输、OAuth、拦截器、缓存——都是为了让 agent 看到的工具不分本地远程。一旦 agent 只面对 `BaseTool`，`get_available_tools()` 返回什么它就用什么，跨进程能力的接入成本就降到了零。

**第五，把易变性挡在 channel/server 之内，而不是让它流到 manager 或 agent 上**。飞书 SDK 的 loop hack 关在 `feishu.py` 内、Slack 的 mrkdwn 转换关在 `slack.py` 内、MCP 的 OAuth refresh 关在 `oauth.py` 内——这些都是平台/协议特有的脏活，没有任何一行代码污染到 `manager.py` 或 lead agent。manager 看到的永远是 `InboundMessage / OutboundMessage` 这层抽象，agent 看到的永远是 `BaseTool` 这层抽象。这种"在边界上吸收复杂度"的纪律，是评估一个集成层质量的最朴素标准——任何一处违反都会反噬到核心 runtime。

回望 DeerFlow 的整个集成层，可以总结成一句话——**入口和出口都讲一套话**：入口讲 LangGraph SDK 的 SSE 协议（IM channels 通过它跟 Gateway 对话），出口讲 LangChain 的 BaseTool 协议（MCP 通过它跟 agent 对话）。这两条标准之间夹着的就是 DeerFlow 自己的核心 runtime——剩下的都是胶水。
