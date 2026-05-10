# 第 17 章 设计哲学与工程取舍录

> 写一个能跑的 agent demo 一周就够。让它在生产环境抗住一年的多租户压力、模型切换、协议演进、未知 tool 注入和 LLM 自身的失败模式，需要的就不是新功能，而是一套自洽的工程纪律。本章不再讲 DeerFlow 怎么做，而是回头看它**为什么这么做**——把前 16 章观察到的取舍提炼成八条可以带走的工程原则。读完这章你应该能回答一个问题：当你下一次写自己的 agent 系统时，哪些坑是 DeerFlow 已经替你踩过的。

## 17.1 第一节：DRY 不是教条

工程师的第一直觉是"看到重复就抽象"。这个直觉在 DeerFlow 的代码库里被反复挑战，最后留下了三个反 DRY 的经典案例。它们的共同点是：**消除重复会引入更大的复杂度**——而代码行数从来不是工程债的主要尺度。

第一个案例是流式输出的双路径设计（详见第 2 章和第 13 章）。`STREAMING.md` 这份 RFC 直白地把它写在 TL;DR 里：DeerFlow 有两条**并行的、不能合并的**流式路径——Gateway 路径走 async + HTTP SSE + JSON 序列化，服务浏览器和 IM 渠道；DeerFlowClient 路径走 sync + in-process + 原生 LangChain 对象，服务 Jupyter、脚本和测试。曾经被认真考虑过三种合并方案，全部被否决：让 client 变 async 是 breaking change；让 sync 路径内嵌一个事件循环线程加 StreamBridge 桥接是"用复杂度换代码行数"；让 worker 兼容 sync mode 会污染 worker 的关注点。最后留下的设计是两条路径**事件处理逻辑相似但不共享**——这是刻意的妥协，不是疏忽。这里的教训是：**当两段相似代码服务的是不同的消费者模型时，强行合并就是 wrong abstraction**。

第二个案例藏在 `DeerFlowClient.stream()` 的内部状态里——同一次调用维护三个 `set[str]`：`seen_ids`、`streamed_ids`、`counted_usage_ids`。乍一看像是三份几乎一样的去重表，初次见到的人都会想"为什么不合并成一个 dict-of-flags"。STREAMING.md 给出的反驳是：**同一个 message id 在三个 set 里的加入时机不同**——`seen_ids` 在 values 快照到达时加入，`streamed_ids` 在 messages 流的第一个有效事件时加入，`counted_usage_ids` 只在看到非空 usage_metadata 时加入。它们维护的是**三个独立的时序不变式**，而不是同一个集合的三种视角。把它们合并就是把这个微妙的时序依赖从类型系统里抹除，变成注释里的一句口头解释。

第三个案例是命名层翻译——同一个概念在 LangGraph 直接 API 里叫 `messages`，在 LangGraph Platform HTTP SDK 里叫 `messages-tuple`，在前端 SSE wire 里又是另一套字符串。Gateway worker 的 117-121 行老老实实写了个 if 分支做翻译。这看上去也是"应该抽一个共享常量"，但 STREAMING.md 的判断是：这两个字符串**不能互相替代**——它们是不同协议层的 type alias，共享只会让某一层说不是它母语的话。

这三个例子放在一起得出的结论是：**抽象前要先问，重复的是 5 行还是 500 行；服务的是同一个消费者还是两个**。DRY 的真正意义是消除"同一个决策"的重复表达，而不是消除"看上去相似"的代码块。一个工程师上手就给三个 set 改成一个 dict，往往三个月后会被另一个工程师在一个隐蔽的 race condition 里再拆回来——只不过那时候已经不知道当初为什么要拆。

## 17.2 第二节：分层 API 是为不同 caller 服务

DeerFlow 的对外 API 不是一层，是四层——这是另一个被反复打磨的取舍。`rfc-create-deerflow-agent.md` 把它画成了一个清晰的金字塔：

```
DeerFlowClient（唯一公开 API）
   │
   ▼
make_lead_agent（内部：配置驱动工厂）
   │
   ▼
create_deerflow_agent（内部：纯参数工厂）
   │
   ▼
langchain.create_agent（底层原语）
```

每一层服务一个不同的 caller。最上层 `DeerFlowClient` 是给"想把 agent 当函数调用"的 SDK 用户用的——`client.chat("hello")` 一行就有结果，背后所有 config、middleware、sandbox 都是默认值。中间层 `make_lead_agent` 是给运行在 Gateway 里、依赖 config.yaml 的真实部署用的——它做 6 处隐式 I/O，全部依赖文件系统。再下一层 `create_deerflow_agent` 是给嵌入式用户用的纯参数工厂——你传什么进来它就用什么，不读全局状态。最底层 `langchain.create_agent` 是 LangChain 自己的原语，负责把 model + tools + middleware 真的编译成 graph。

这个分层最关键的设计决策是：**配置覆盖优先级是 code > config.yaml > 默认值**。RFC 第 3.1 节的 deep_merge 实现保证了三种典型用法可以共存——传空构造读 yaml；传 `config={"memory": {"max_facts": 50}}` 只覆盖一个字段；传完整 `config={...}` 完全脱离 yaml 当纯 SDK 用。这不是"多写了几个参数"，这是 SDK 用户和 Gateway 用户终于不需要妥协。

同样的分层逻辑出现在 Provider 抽象里（详见第 7、10、12 章）。DeerFlow 把每个外部资源都做成"抽象基类 + 内置实现 + 用户可注入"的三段结构：`SandboxProvider` 内置 `LocalSandboxProvider` 和 `AioSandboxProvider`，但用户可以注入自己的；`GuardrailProvider` 内置 `AllowlistProvider` 零依赖兜底，但 OAP policy 或自研评估器都能插进来；`CheckpointerProvider` 默认 in-memory，但 PostgreSQL/SQLite 实现照样能换。教训是：**抽象的目的不是"减少代码"，是"让 caller 决定什么时候用默认、什么时候自己来"**。当你给某个能力套上 Protocol 接口时，问的不是"这有几种实现"，而是"用户会不会想替换它"。

## 17.3 第三节：顺序即契约

第 4 章拆过一个细节：lead agent 的 middleware 链是按**严格固定顺序** append 的，不是按 priority 数字排序的。这个决定在 `rfc-create-deerflow-agent.md` 第 3.6 节被显式地写下来：**这不是全排序，是两阶段排序——内置链固定、外置插入**。

为什么？因为整条 middleware 链里只有两条**硬依赖**：

1. `ThreadDataMiddleware` 必须在 `SandboxMiddleware` 之前——sandbox 需要线程目录已经存在；
2. `ClarificationMiddleware` 必须在列表最后——after_model 反序时它最先执行，第一个拦截 `ask_clarification`。

剩下的 11 个 middleware 之间没有强制顺序，但它们对**自己的相邻关系有隐式假设**——比如 SummarizationMiddleware 默认假设它压缩消息时不会被后续 middleware 再添新消息。一旦你把"顺序"开放给所有 middleware 自由声明优先级，这些隐式假设全部要被显式化，否则就是定时炸弹。所以 DeerFlow 选了**保守方案**：内置链在代码里固定 append，外置 middleware 通过 `@Next(SandboxMiddleware)` / `@Prev(ClarificationMiddleware)` 装饰器声明锚点，插入到固定链的指定位置。两个外置 middleware 锚点冲突直接 ValueError 拒绝启动。

这个设计的真正价值不是简洁，是**契约可读**。一个新人打开 `_build_middlewares` 方法，从上到下读 18 行 append，立刻就知道运行时的执行顺序——不需要去翻 17 个不同文件里的 priority 数字再排序。

类似的"顺序即契约"出现在数据生命周期切分上。Thread 删除走两个 endpoint——LangGraph 先删 thread 状态，Gateway 再清理本地目录；Upload 走 Gateway 而不是 LangGraph，因为 LangGraph 不应该处理 multipart/form-data。这些不是"省事"，是把**谁在什么时间负责什么**做成可以口头回答的问题。一个能口头回答的契约比一份写在 wiki 里没人读的契约可靠一万倍。

## 17.4 第四节：MVP 与路线图分离

第三个值得提炼的工程纪律是 DeerFlow 对"未实现"的态度——它**写文档比塞复杂实现进代码更勤快**。

`MEMORY_IMPROVEMENTS.md` 是最直白的例子。它在文档第二段就明确划分了 implemented 和 planned 两段：

- **当前实现**：tiktoken 准确计算 token；facts 按 confidence 降序排序；按 token budget 注入。
- **未实现但已设计**：TF-IDF 相似度检索；context-aware scoring；可配置的相似度/置信度权重。

更值得注意的是这一段："Previous versions of this document described TF-IDF/context-aware retrieval as if it were already shipped. That was not accurate for `main` and caused confusion." 文档作者在自己抓自己——以前的版本写得"好像已经做了"，造成了误导。这种自我修正是健康代码库的重要信号：当一份设计文档敢承认"我们说过但没做到"时，下一个文档才会被认真对待。

`rfc-grep-glob-tools.md` 是另一个经典样本。第一节就是 Goals 和 Non-Goals 严格分离——目标里写"为 agent 提供稳定的路径搜索和内容搜索"，非目标里直接列出"不做通用 shell 兼容层、不暴露完整 grep/find/rg CLI 语法、不在第一版支持二进制检索/复杂 PCRE 特性/上下文窗口高亮渲染"。第一版就是文本输出而不是 JSON，就是 Python 标准库实现而不是 `rg` 子进程包装。RFC 的 Implementation Approach 节甚至列出了 Option A 和 Option B 两条路——"先在 sandbox/tools.py 验证价值，等工具被证明有用后再下沉到 Sandbox 抽象层"。

教训是：**MVP 的边界不是写在 issue 里的口头约定，是写在 RFC 里的 Non-Goals**。一个工程师如果把所有"觉得有用"的功能都塞进第一版，PR 会变成 3000 行无法审查的怪物；下一个工程师维护时不知道哪些是核心、哪些是 nice-to-have，最后只能整段保留。明确的 Non-Goals 清单是给后人最大的礼物——它告诉接手人"这些事我们故意没做，你可以放心删除相关讨论"。

## 17.5 第五节：LLM-friendly 工程

DeerFlow 整套设计里最反直觉的一条原则是：**有些优化不是为了让代码跑得更快，而是为了让模型用得更好**。这是传统系统工程师容易忽略的——LLM 不是普通的调用者，它有 context window 上限、prompt cache 友好性、token 计费、轮询失败模式等一系列"硬件级"约束。

第一个例子是 prompt 的静态/动态分离（详见第 5 章）。System prompt 被切成两块——稳定的核心规则放在前面让 prompt cache 命中；动态的 system-reminder（todos、新上传文件、deferred tools 提示）放在末尾随每轮变化。这样 30 轮对话里前半段 prompt 在 Anthropic 端被缓存，命中率经常能到 90% 以上，单次请求成本能砍到 1/10。**这不是"代码优化"，是给模型用的 cache layout**。

第二个例子是 task tool 的后端轮询（详见第 8 章）。`task_tool_improvements.md` 把这件事的动机写得很白：以前 `run_in_background=True` 的设计要求 LLM 自己反复调 `task_status` 来 poll 完成状态，结果就是 LLM 调用十几次模型、烧掉一堆 token、还经常错过完成时机。改造后 `task` tool **在后端阻塞轮询**——LLM 调一次就拿到结果，后端每 2 秒 poll 一次直到 5 分钟超时。这是把"应该由 backend 做的事"还给 backend，不让 LLM 当数据库轮询器。**LLM 是世界上最贵的 polling 客户端**，把任何能让它做轮询的设计扔掉。

第三个例子是按需加载工具（详见第 6 章）。当一个 agent 装了 50 个工具时，全部 schema 塞进 system prompt 占用上万 token——大部分工具 90% 的对话里根本用不上。Tool Search + deferred tool 的设计是把工具分成"主菜单"和"按需加载"两层——主菜单只列必备工具的名字，需要时通过 `ToolSearch(query=...)` 拉取具体 schema。这是 prompt 工程里的 lazy loading。

第四个例子是 LoopDetectionMiddleware（详见第 11 章）。LLM 在不确定的时候最容易做的事就是再调一次刚刚那个 tool——不是 bug，是 next-token prediction 的默认失败模式：在不确定的情况下，重复"看上去合理"的动作比承认"我搞不定"概率要高。LoopDetectionMiddleware 在第 N 次重复时直接 hard-stop 并清空 tool_calls 强制模型给出文本答案。**默认失败模式是要架专门防线的**，不是靠 prompt 里写一句"不要重复"就能修。

第五个例子是 summarization 的 skill rescue（详见第 11 章）。如果 summarization 真的就是"把老消息压成一句话"，DeerFlow 的 skill 系统会立刻被打废——skill 内容是通过 `read_file` 加载到 ToolMessage 里的几千 token markdown，被压缩后模型只知道"我读过 skill"但不知道里面写了什么。`DeerFlowSummarizationMiddleware` 的解法是在压缩前把 `/mnt/skills` 路径的 ToolMessage 单独拎出来重新 attach。这是把"信息载荷"从压缩器里救出来——不是所有历史消息都是同等可压缩的。

这五个例子合起来是一条原则：**写 agent 框架时要把 LLM 当成有特定脾气的 caller 来对待**——它的轮询能力差、context 有上限、cache 命中率敏感、有失败模式需要外部防线。能把这五点都设计进框架的 agent harness，跑起来的 cost 和稳定性就和不考虑这些的 demo 不在一个量级。

## 17.6 第六节：安全是 defense-in-depth

DeerFlow 的安全模型不依赖任何单一防线（详见第 7 章和第 12 章）。`GUARDRAILS.md` 第二节直接画图说明三层防御的接力关系：

- **Sandbox** 提供进程级隔离——但一个 sandboxed 的 bash 仍然可以 curl 把数据 exfiltrate 出去；
- **Human approval**（`ask_clarification`）需要人在循环里——但自主多步任务里没法每步都问；
- **Guardrails** 提供策略驱动的 deterministic 授权层——pre-tool-call 评估每次 tool call。

三层之间不是替代关系，是层叠关系。Sandbox 拦不住语义攻击，guardrails 拦不住进程级越权，human approval 拦不住自主任务。**只有当三层都启用时，一次失败的 attack 才需要同时绕过沙箱、绕过 guardrail policy、骗过用户审查**。这就是 defense-in-depth 的标准定义——**任何一层失守都不应该导致系统失守**。

更实用的提炼是 DeerFlow 维护的"untrusted 输入"清单：

1. **用户 prompt**——可能含 prompt injection
2. **tool call 参数**——模型生成的，不可信任
3. **skill zip 包**——`rfc-extract-shared-modules.md` 第 5 节列了完整的清单：unsafe zip member（绝对路径、`..`）、symlink、zip bomb（声明大小 vs 实际写入大小不一致）、macOS metadata
4. **MCP 响应**——外部 server 可能注入恶意 markdown
5. **模型输出**——artifact 里如果有 `<script>` 是 XSS 来源

每一类输入都对应一个 sanitize 入口：filename normalize 拒绝 `..` / 反斜杠 / 超长字符；zip 解压用 streaming write 累积真实字节而不是 trust 声明值；artifact serve 强制 HTML/SVG 走 attachment download；MCP 响应不被直接渲染。

教训是：**安全清单不是"我们怕什么"，是"输入从哪里来、谁可以伪造它"**。每加一个 untrusted 输入源（比如新增一个 channel、新增一个 tool 类型），就要补一条 sanitize。这件事必须靠 checklist 而不是直觉——直觉一定会漏。

## 17.7 第七节：架构约束的自动化

工程纪律的最大敌人是腐烂——一份写在 confluence 上的"约定"，三个月后没人看，半年后没人遵守。DeerFlow 在这件事上的态度是：**能写成测试就别写文档**。

最有名的例子是 `tests/test_harness_boundary.py`（详见第 1 章）。它做的事很简单——扫描 `packages/harness/deerflow/` 下所有 Python 文件，检查有没有 `from app.*` 或 `import app.*`，有就 fail。这就把"harness 不能依赖 app"这条架构约束**焊死在 CI 里**。任何一次试图引入 app 依赖的 PR 立刻被打回。这种 test 在 JVM 圈叫 ArchUnit，在 Node 圈叫 dependency-cruiser——本质都是把 import graph 当成可检查的图结构。

另一个例子是 config_version 机制（详见第 1 章和第 5 章）。`config.example.yaml` 顶部有一个 `config_version` 字段。每次 schema 变更都 bump 一次，启动时 `AppConfig.from_file()` 比较用户版本和 example 版本，落后就发警告。这把"用户的配置已经过期"从一个无法察觉的问题变成了一条 startup log。`make config-upgrade` 进一步提供自动 merge 缺失字段的能力。这是把**配置 schema 演进**从社区习惯升格为工程接口。

类似的例子还有 STREAMING.md 第 6 节描述的回归测试策略——以前 `agent.stream.return_value = iter([dict_chunk, ...])` 这种 mock 永远不会进入 `messages` mode 分支，所以即使 `stream_mode` 里少一个元素 CI 依然全绿。修复 #1969 时引入的 `test_messages_mode_emits_token_deltas` 用真实 `AIMessageChunk` 形状 mock，断言 `assert "messages" in agent.stream.call_args.kwargs["stream_mode"]`。**行为断言比共享常量更有效**——共享常量只能保证用它的人写对字符串，新增消费者的人可能根本不知道常量在哪；行为断言强制任何改动都要穿过实际执行路径。

教训是：**任何一条工程约束，都要问"它能不能写成自动化检查"**——能就一定写，不能就尽量逼近。一份测试的价值不在于它捕获了多少 bug，而在于它**永远不腐烂**：只要它还在运行，写它的人留下的工程意图就还在生效。一份文档腐烂只需要一个新人不读它，一份测试腐烂需要有人主动删除它——后者的社会成本高得多。

## 17.8 第八节：给读者的 takeaways

把前七节的取舍提炼成可以贴在你工位的 checklist：

1. **抽象前问，重复的是 5 行还是 500 行**——5 行的重复读起来更清晰，500 行的重复才值得抽象。
2. **写 SDK 时问，用户能不能脱离配置文件**——`DeerFlowClient(config={...})` 比 `DeerFlowClient()` 必须读 yaml 健康得多。
3. **state 字段加之前问，需要 checkpoint 吗**——能 checkpoint 的字段写到 state 里，临时缓存写到 middleware 实例里。
4. **tool call 设计时问，LLM 会不会被迫轮询**——能在 backend 完成的同步等待，永远不要让 LLM 自己 poll。
5. **看到顺序敏感的数据流时，把顺序写成代码而不是约定**——middleware append 顺序、删除 endpoint 调用顺序、stream mode 列表都属于这一类。
6. **写一个新功能前，先在 RFC 里列 Non-Goals**——明确的 Non-Goals 比明确的 Goals 更能保护未来的自己。
7. **每加一个 untrusted 输入源就补一条 sanitize**——不要相信直觉能在 review 时抓到所有路径，靠 checklist。
8. **架构约束能写成测试就不要写文档**——`test_harness_boundary` 模式是"不腐烂的工程纪律"的代名词。
9. **prompt 切静态/动态两段**——静态部分进 cache，动态部分追加在末尾。
10. **永远架一道 LoopDetection 防线**——LLM 的默认失败模式是重复"看上去合理"的动作，不是承认无法完成。

把这十条回看，会发现一个共同模式：**它们都在把"程序员的口头约定"翻译成"代码层面可以验证的事实"**——deep_merge 取代了"配置优先级谁记得住"；middleware append 顺序取代了"priority 数字怎么协调"；test_harness_boundary 取代了"不要 import app 这条规则";行为断言取代了"共享常量"。这是 DeerFlow 作为一个 super agent harness 给开源社区的真正贡献——它不仅是一个能跑起来的 agent 系统，更是一份示范：**把 agent 系统的工程纪律一条一条变成代码**。

这个范式有个名字。前言里 README 第 12 行写的"super agent harness"——它不是一个新的工作流编排器，也不是又一个 LangChain 封装。它是一种把 sandbox / memory / skill / subagent / channel / guardrail 全部装配成"可工作"形态的运行时模式：每一层对外有协议、对内有不变式、对未来有 RFC、对历史有测试。DeerFlow 2.0 的整次重写没有引入更花哨的功能，它做的事是**把这些工程纪律写得足够规范，让别人可以照着抄**。

最后一句留给打开这本书的工程师：开源代码是工程师最好的老师，但不是因为它告诉你**怎么写**，而是因为它一行一行展示了**为什么这么写**。一份没有取舍的代码是一份没有立场的代码，一份没有立场的代码教不出工程师。DeerFlow 的每一个 RFC、每一个 middleware 排序、每一个 set 命名、每一个 Non-Goals 都是一次取舍——读它的过程，就是把别人头脑里的工程判断装进自己头脑的过程。

把这本书合上后，希望你再写自己的 agent 系统时，会先打开一份空白的 RFC.md——而不是一个空白的 main.py。
