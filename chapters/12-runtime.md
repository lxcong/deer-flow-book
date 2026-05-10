# 第 12 章 Run 生命周期、流式输出双路径与 Checkpointer

> 同一个 agent 工厂跑出来的事件流，要同时喂给浏览器里 React 的 `useStream` hook、飞书的卡片 patch、Slack bot、Jupyter notebook 里 `for event in client.stream(...)` 的 Python 调用栈，以及一份要写进 SQLite 的 token usage 账本。这些消费者的网络模型、序列化要求、生命周期长度通通不同。本章拆开 DeerFlow runtime 是怎么把"一次 agent 调用"切成 Run 生命周期、把同一份事件流分到两条**故意不合并**的路径上、再把过程审计塞进一个不打扰流式延迟的 journal 里——以及为什么这一切看起来违反 DRY，其实是把复杂度放到了正确的边界上。

---

## 12.1 第一节：Run 生命周期

### 12.1.1 Run 是什么——thread 内一次 agent 调用

LangGraph Platform 把一个 agent 的执行单元叫做 **run**。一个 thread 内可以跑多次 run（每次用户回复一条消息就是一次 run），thread 是持久的会话上下文，run 是其中的一次"按下回车"。

DeerFlow 的 runtime 沿用了这个划分：

```
thread_id (会话)
   │
   ├── run_1   2026-05-09T10:00:00Z   "你好"             status=success
   ├── run_2   2026-05-09T10:00:30Z   "帮我查一下天气"   status=success
   ├── run_3   2026-05-09T10:01:15Z   "再换一个城市"     status=interrupted   (用户中途取消)
   └── run_4   2026-05-09T10:01:50Z   "上海呢"           status=running       (正在跑)
```

为什么要把 run 抽出来？因为 thread 之内的"一轮对话"是有边界的可观测对象：它要被写进 RunStore（持久化）、要发 SSE（实时）、要支持取消（生命周期）、要对接 RunJournal（审计）。如果只有 thread，这些都没地方挂。

`RunRecord` 定义在 `backend/packages/harness/deerflow/runtime/runs/manager.py:21-38`，关键字段：

```python
@dataclass
class RunRecord:
    run_id: str                        # uuid4，每次 create 时生成
    thread_id: str                     # 关联到 thread
    assistant_id: str | None           # LangGraph Platform 兼容字段，DeerFlow 通常 None
    status: RunStatus                  # pending/running/success/error/timeout/interrupted
    on_disconnect: DisconnectMode      # 客户端断连时的语义
    multitask_strategy: str = "reject" # 同 thread 已有 inflight run 时的策略
    metadata: dict
    kwargs: dict
    created_at: str                    # ISO timestamp
    updated_at: str
    task: asyncio.Task | None          # 实际跑 agent 的协程
    abort_event: asyncio.Event         # cancel 信号
    abort_action: str = "interrupt"    # interrupt vs rollback
    error: str | None
```

注意 `task` 和 `abort_event` 是 `repr=False`——这两个是非序列化的 asyncio 句柄，**不能**写到 RunStore 里。这种"可序列化字段 + 进程内运行时句柄"混在一个 dataclass 的写法在 Pydantic 严格派看来是脏的，但对 RunManager 这种"in-memory 主权 + 持久化镜像"的角色非常自然——in-memory 才是真相，store 只是它的 best-effort 镜像。

### 12.1.2 RunManager——in-memory dict + asyncio Lock + 可选 RunStore

RunManager（`runs/manager.py:41-242`）的存储结构异常朴素：

```python
class RunManager:
    def __init__(self, store: RunStore | None = None) -> None:
        self._runs: dict[str, RunRecord] = {}       # 主存：run_id -> RunRecord
        self._lock = asyncio.Lock()                 # 所有突变都过这把锁
        self._store = store                         # 可选的 RunStore，只是镜像
```

所有写操作都在 `async with self._lock:` 内完成。这把锁解决两件事：

1. **race condition**——`create_or_reject` 必须把"扫描 thread 内 inflight + 决定接不接受 + 创建新 record"做成一个原子操作。不然两个并发请求会双双通过 reject 检查、双双 insert，违反 multitask 不变式（`manager.py:165-229`）。
2. **持久化的延迟分离**——锁内只动 `self._runs`，写 store 的 IO 在锁外做（`manager.py:54-70` 的 `_persist_to_store` 是 best-effort 异步调用）。这样 store 的延迟不会卡住其他 run 的注册。

`get` 是少数不上锁的方法（`manager.py:111-113`）——读单个 dict key 在 CPython 里是原子的，加锁纯属浪费。

为什么 store 是 optional？因为 in-memory 模式下（开发环境、测试）根本不需要 run 历史持久化，进程一重启所有 run 都没了也没关系。生产环境配 SQLite/PG 的 RunStore 后，`update_run_completion` 会把 token usage、message_count 写进 RunRow（`manager.py:72-78`）——但即使 store 写失败，in-memory 状态依然推进，不阻塞流。

### 12.1.3 Run 状态机

`RunStatus` 是个 6 值枚举（`runs/schemas.py:6-14`）：

```
                ┌─────────┐
                │ pending │  <-- create() 后的初始态
                └────┬────┘
                     │ worker 拿到 record，调用 set_status(running)
                     ▼
                ┌─────────┐
       ┌────────│ running │────────┐
       │        └────┬────┘        │
       │             │             │
       │             │ 正常退出     │  worker 抛异常
       │             ▼             ▼
       │        ┌─────────┐   ┌───────┐
       │        │ success │   │ error │
       │        └─────────┘   └───────┘
       │
       │ cancel() 或 multitask 抢占
       ▼
  ┌─────────────┐
  │ interrupted │   <-- abort_action == "interrupt"
  └─────────────┘
       
       注：abort_action == "rollback" 走 error 分支并恢复 pre-run checkpoint
       
       timeout 状态当前未由 worker 主动设置，预留给将来的 deadline 守护
```

实际状态转换发生在两个地方：

- `RunManager.set_status`（`manager.py:122-138`）——锁内突变 + 锁外持久化。所有外部状态推进都过这里。
- `RunManager.cancel`（`manager.py:140-163`）——把 `abort_event` 标志位拉起来 + cancel 协程 + 直接把 status 改成 `interrupted`。

这里有个细节：`cancel` 不会等 worker 真的退出。它 set 了 abort 信号、cancel 了 task、就当 run 结束了。worker 那边 `record.abort_event.is_set()` 会在下一次 chunk 到达时被检查到（`worker.py:276`），然后退出循环走清理。这意味着"cancel 返回 True"和"agent 真的停下来"之间有一个 chunk 周期的延迟——对 SSE 消费者来说肉眼不可见，但对单元测试来说要小心：cancel 后立刻断言 status 是对的，但断言"没有更多 chunk 进来"得 await 至少一次事件循环。

### 12.1.4 断连语义 DisconnectMode

```python
class DisconnectMode(StrEnum):
    cancel = "cancel"
    continue_ = "continue"
```

这是 LangGraph Platform 的概念：当 SSE 客户端主动断开（关浏览器、网络中断），run 应该怎么办？

- **cancel**——SSE 连接断了就把 run 取消掉。适合"用户想停"语义，比如 Web UI 上的 stop 按钮其实就是关掉 SSE。
- **continue**——不管前端，run 继续在后台跑完，结果写进 checkpoint。下次客户端重连同一个 thread 就能拿到结果。适合长 run（比如 deep research，跑 20 分钟出报告）。

DeerFlow 的实现方式很巧——这个语义不在 `run_agent` 里硬编码，而是由 SSE consumer（`app/gateway/services.py::sse_consumer`）在它的 finally 块里根据 `record.on_disconnect` 决定要不要调 `run_manager.cancel(run_id)`。worker 本身只关心 `abort_event`，不关心是谁拉起来的。这种"信号 + 多个触发源"的设计让 cancel 的来源和 cancel 的执行解耦：cancel 可以来自 HTTP DELETE、可以来自客户端断连、也可以来自 multitask 抢占，worker 一视同仁。

### 12.1.5 Multitask 策略

同一个 thread 上已经有 pending/running 的 run 时，新请求该怎么办？`create_or_reject`（`manager.py:165-229`）支持三种策略：

| 策略 | 行为 | 用法 |
|---|---|---|
| `reject` | 抛 `ConflictError`，新请求失败 | 默认，前端要保证一次只发一条 |
| `interrupt` | cancel 已有 run，保留 checkpoint，新 run 接着跑 | 用户改主意，想换问题但保留前面的对话 |
| `rollback` | cancel 已有 run，**回滚到 pre-run checkpoint**，新 run 从干净状态开始 | 用户想完全废掉刚才那一轮 |

`rollback` 是最复杂的：worker 在开始执行前会做一次 `pre_run_snapshot` 快照（`worker.py:182-197`），把 `checkpoint_id` / `checkpoint` / `metadata` / `pending_writes` 全 deepcopy 下来。如果途中收到 rollback abort，finally 段会调 `_rollback_to_pre_run_checkpoint`（`worker.py:411-501`）把 checkpoint 写回去。这条路径上有个不显眼的安全阀：**如果 snapshot 抓取失败**（`snapshot_capture_failed=True`），rollback 会被跳过而不是把 thread 搞坏（`worker.py:425-427`）。"宁可少回滚也不要破坏数据"是这种 best-effort 持久化路径的标配。

### 12.1.6 Worker 的入口——run_agent

`run_agent`（`worker.py:120-392`）是 Gateway 路径的核心。它做的事按时间顺序：

```
async def run_agent(bridge, run_manager, record, *, ctx, agent_factory, graph_input, config, ...):
    1. (try block 内) 创建 RunJournal（如果 event_store 配置了）
    2. set_status(running)
    3. 抓 pre_run_snapshot（如果 checkpointer 存在）
    4. bridge.publish("metadata", {run_id, thread_id})    <-- 第一个 SSE 事件
    5. 构造 RunnableConfig：
        - 注入 runtime_context（thread_id / run_id / app_config）
        - 把 RunJournal 挂到 callbacks 上
        - 通过 __pregel_runtime 把 Runtime 对象塞进去
    6. agent_factory(config=...) 拿到 graph 实例
    7. 把 checkpointer / store / interrupt_before / interrupt_after 接到 graph 上
    8. 把 stream_modes 翻译成 LangGraph 内部模式名（messages-tuple → messages）
    9. async for chunk in agent.astream(...):
        - 检查 abort_event，set 了就 break
        - serialize(chunk, mode=mode) 转 JSON
        - bridge.publish(run_id, sse_event_name, payload)
    10. 根据 abort_event 决定最终 status：
        - abort + rollback → error + 回滚 checkpoint
        - abort + interrupt → interrupted
        - 正常完成 → success
    
    except CancelledError: 走 abort 分支
    except Exception:      走 error 分支 + bridge.publish("error", ...)
    
    finally:
        - journal.flush() + run_manager.update_run_completion()  <-- 写 token usage
        - 从 checkpoint 同步 title 到 thread_store.display_name
        - update thread_store status
        - bridge.publish_end(run_id)                              <-- 关流的 sentinel
        - 60 秒后 cleanup bridge
```

这一套流程里值得拎出来的细节：

**`metadata` 事件必须在最前面**（`worker.py:200-207`）。前端的 `useStream` hook 需要 `run_id` 和 `thread_id` 来建索引、做断连重连。如果 `metadata` 在中间才发，前端可能已经收到了几个 `messages-tuple` 事件但不知道挂到哪个 run 上。

**finally 段里发的 `publish_end`** 是消费者的关流信号。即使 worker 在 try 段崩了，finally 也会发——这意味着 SSE consumer 永远会收到 `END_SENTINEL`，永远不会"挂着等"。这是流式系统的基本卫生：每条进入的流都必须有出口。

**`bridge.cleanup(run_id, delay=60)` 用 `asyncio.create_task` 异步跑**（`worker.py:392`）。worker 不等 cleanup 完成，立刻返回。60 秒延迟是给迟到的订阅者重连用的——SSE 客户端如果在最后一秒断网，60 秒内重连还能拿到 `END_SENTINEL`。

---

## 12.2 第二节：流式输出双路径

整章最反直觉的设计：DeerFlow 把"agent 事件流送给消费者"这件事做成了**两条不共享代码的并行路径**。STREAMING.md 把这件事说得很清楚——这一节我们用工程师视角再解读一遍。

### 12.2.1 为什么有两条路径——8 维度差异

```
                 Gateway 路径                 |   DeerFlowClient 路径
─────────────────────────────────────────────┼─────────────────────────────────
入口          POST /runs/stream (FastAPI)   |   client.stream(message)
触发层        worker.py::run_agent           |   client.py::DeerFlowClient.stream
执行模型      async def + agent.astream()    |   sync generator + agent.stream()
事件传输      StreamBridge (asyncio.Queue)   |   直接 yield
序列化        serialize(chunk) → JSON dict   |   StreamEvent.data 携带原生对象
消费者        浏览器 useStream / 飞书 / Slack |   Jupyter / pytest / 内部脚本
生命周期      RunManager + run_id 跟踪       |   函数返回即结束，无 run 概念
断连恢复      Last-Event-ID SSE 重连         |   不需要
```

8 个维度 8 条不一样。这不是"代码重复"，是两种**消费者模型**的根本差异：

- HTTP 消费者是**跨进程跨网络**的，必须 JSON-able、必须能断连重连、必须解耦生产消费。
- 嵌入式消费者是**同进程同栈**的，原生 LangChain 对象、调用方在 for loop 里同步消费。

让我们用一张图把两条路径并起来看：

```mermaid
flowchart TB
    classDef gateway fill:#B8C5D1,stroke:#5A6B7A,color:#2C3E50
    classDef client fill:#C9B8A8,stroke:#7A6B5A,color:#2C3E50
    classDef shared fill:#B5C4B1,stroke:#5A7A5A,color:#2C3E50

    subgraph Shared["共享上游：create_agent 工厂"]
        Factory["create_agent(model, tools, middleware, ...)"]
    end

    subgraph G["Gateway 路径 (async / HTTP)"]
        direction TB
        WorkerNode["run_agent (asyncio.Task)"]
        AStream["agent.astream(stream_mode=lg_modes)"]
        Serialize["serialize(chunk, mode)"]
        Bridge["StreamBridge.publish"]
        SSE["sse_consumer → SSE wire"]
    end

    subgraph C["DeerFlowClient 路径 (sync / in-process)"]
        direction TB
        ClientStream["DeerFlowClient.stream"]
        SyncStream["agent.stream(stream_mode=[v,m,c])"]
        ThreeSets["seen_ids / streamed_ids / counted_usage_ids"]
        DirectYield["yield StreamEvent"]
    end

    Factory --> WorkerNode
    Factory --> ClientStream

    WorkerNode --> AStream --> Serialize --> Bridge --> SSE
    ClientStream --> SyncStream --> ThreeSets --> DirectYield

    class Factory shared
    class WorkerNode,AStream,Serialize,Bridge,SSE gateway
    class ClientStream,SyncStream,ThreeSets,DirectYield client
```

**唯一的共享点是 `create_agent()` 工厂**。从这里开始，两条路径分叉，永不再汇。

### 12.2.2 为什么不能合并——三种被否决的方案

这是本章最该把它讲透的部分。每一个维护过这套代码的人都会问："明明都是订阅 LangGraph stream，为什么不抽一个共享层？"答案分三段，每段对应一种诱人但有问题的方案：

**方案 1：让 client.stream() 变成 async def client.astream()**

直觉上最干净——既然 Gateway 已经写了 async 实现，让 client 也变 async，复用 worker 的代码，不就完事了？

实际后果：

```python
# 用户的 Jupyter notebook：
async def chat():
    async for event in client.astream("hi"):
        print(event)

# 现在每个 cell 要写：
import asyncio
asyncio.run(chat())

# 或者更糟，notebook 已经在 IPython 的事件循环里：
import nest_asyncio
nest_asyncio.apply()
asyncio.run(chat())
```

DeerFlowClient 的整个卖点是"把 agent 当普通函数调用"——脚本里写 `for event in client.stream(...)`，pytest 里直接 `assert client.chat(...) == ...`。把 async 推到调用方，等于把整个嵌入式用户群推到了 asyncio 的复杂度泥潭里。**为了消除一份代码重复，付出的代价是每个调用点都变复杂**——这是错误的成本分配方向。

**方案 2：在 client.stream() 内部起独立事件循环线程，用 StreamBridge 桥接**

听上去更聪明——让 client 内部维护一个 background thread 跑 asyncio loop，async worker 在 thread 里跑，sync generator 通过队列从 thread 读结果。理论上这样 sync 调用方无感，async 实现可以复用。

实际后果：

```
sync caller thread       │  background thread (asyncio)
  for event in stream():  │
    ↓                     │
    queue.get()    ←──────│   await bridge.subscribe()  ←─── run_agent (asyncio.Task)
                          │
   (用户代码)              │
```

代价清单：
- 多一个 thread。Python 进程启动多了一份开销。
- 多一个 queue。生产者-消费者跨线程跨语义。
- thread shutdown 要做对——异常路径上的清理、loop 的 close、ThreadPoolExecutor 的 lifecycle。
- 调试体验变差：堆栈跨两个线程，pdb step 不进 worker。
- 性能下降：每个 event 走"async loop → queue → sync iterator"两次跳转。

这是典型的 "wrong abstraction"——为了**消除代码重复**，引入了**架构复杂度**。代码行数省了一些，但理解成本、调试成本、运行时开销都涨了。重复的代码是显式的，复杂度是隐式的。**显式的重复比隐式的复杂度好维护**。

**方案 3：让 run_agent 自己兼容 sync mode**

也就是 `run_agent` 加一个 `if sync_mode: ...; else: ...` 分支，sync 路径里跳过 StreamBridge、跳过 RunManager、跳过 serialize，直接 yield。

实际后果：worker.py 的核心循环变成"两条几乎独立的代码路径用一些公共变量串起来"。维护时每读一行都要问"这是 sync 路径在乎的还是 async 路径在乎的"。Gateway 的逻辑被一个它永远用不到的死分支污染。**为了一个用不到的能力降低主路径的可读性**，这是 over-engineering。

这三种方案都被否决之后，剩下的就是现在这种"两条路径并行、唯一共享 `create_agent` 工厂"的形态。STREAMING.md 把它叫做 **"DRY 的刻意妥协"**：DRY 是好原则，但 DRY 是对相同抽象层级的相同概念做去重，不是对相似但语义不同的概念做合并。两条路径长得像，但消费者模型根本不同——它们是**两个抽象**，不是同一个抽象的两份实现。

### 12.2.3 LangGraph stream_mode 三层语义

要理解 DeerFlow 的流式设计，必须先把 LangGraph 的 `stream_mode` 弄清。它接受一个**列表**，每个元素是一个**独立的事件源**：

| Mode | 发射时机 | Payload | 粒度 |
|---|---|---|---|
| `values` | 每个 graph 节点完成后 | 完整 state dict（messages、artifacts、title） | 节点级 |
| `messages` | LLM 每 yield 一个 chunk；tool 节点完成时 | `(AIMessageChunk \| ToolMessage, metadata)` | token 级 |
| `custom` | 用户代码显式调 `StreamWriter.write()` | 任意 dict | 应用定义 |

```mermaid
flowchart LR
    classDef values fill:#B8C5D1,stroke:#5A6B7A,color:#2C3E50
    classDef messages fill:#C9B8A8,stroke:#7A6B5A,color:#2C3E50
    classDef custom fill:#B5C4B1,stroke:#5A7A5A,color:#2C3E50

    subgraph LG["LangGraph agent"]
        N1["LLM 节点"]
        N2["Tool 节点"]
        N3["Reducer"]
    end

    LG -->|"节点完成"| V["values: 完整 state"]
    N1 -->|"每个 token chunk"| M["messages: (chunk, meta)"]
    N1 -->|"StreamWriter.write"| C["custom: dict"]

    class V values
    class M messages
    class C custom
```

**最关键的认知**：这三种模式**不是详细程度的梯度**，是三个独立的事件源。开发者第一次看到 `stream_mode=["values", "messages"]` 很容易以为"`messages` 是 `values` 的更细粒度版本"——错的。它们订阅的是 graph 内部完全不同的钩子。

后果：

- 想要 token 流（前端打字机效果）→ 必须显式订阅 `messages`。光订阅 `values` 永远拿不到 token 级 delta。
- 想要 state 快照（拿到完整 message 列表用来渲染对话历史）→ 必须订阅 `values`。
- 想要应用层自定义事件（中间件主动 push 进度）→ 必须订阅 `custom`。

DeerFlowClient 默认订阅三个全要（`client.py:637`：`stream_mode=["values", "messages", "custom"]`）。Gateway 看请求方传过来的 modes 决定。

### 12.2.4 三套命名——messages / messages-tuple / SSE messages

同一件事在三个协议层有三个名字：

```
Application                 HTTP / SSE                   LangGraph Graph
┌──────────────┐            ┌──────────────┐             ┌──────────────┐
│ frontend     │            │ LangGraph    │             │ agent.astream│
│ useStream    │ "messages- │ Platform SDK │  "messages" │ graph.astream│
│ Feishu IM    │  tuple" ───│ HTTP wire    │─────────────│              │
└──────────────┘            └──────────────┘             └──────────────┘
```

- **Graph 层**：LangGraph Python 直接 API，mode 名是 `"messages"`。
- **Platform SDK 层**：跨进程 HTTP 契约，mode 名是 `"messages-tuple"`。
- **SSE 帧**：客户端订阅 `messages-tuple`，但 SSE event 名仍叫 `"messages"`（`worker.py:509-518`）。

worker.py 第 248-256 行做翻译：

```python
lg_modes: list[str] = []
for m in requested_modes:
    if m == "messages-tuple":
        lg_modes.append("messages")
    elif m == "events":
        continue
    elif m in _VALID_LG_MODES:
        lg_modes.append(m)
```

`DeerFlowClient.stream()` 直接调 `agent.stream()`（Graph 层），所以传 `"messages"`。`app/channels/manager.py` 通过 `langgraph-sdk` 走 HTTP，所以传 `"messages-tuple"`。

**为什么不能抽一个共享常量？** 因为这两个字符串是**不同协议层的 type alias**。Graph 层叫 `messages`，HTTP 层叫 `messages-tuple`，是因为 HTTP wire 上还有一种叫 `messages` 的 mode（complete message updates，不带 tuple），SDK 起 `messages-tuple` 这个名字是为了消歧义。如果硬抽一个共享常量 `MESSAGES_MODE = "messages"`，Channels 那边用就错了——它必须是 `messages-tuple`。共享常量只能描述一层语义，跨层共享只会让某一层"说不是它母语的话"。

### 12.2.5 StreamBridge——asyncio.Queue 之上的薄抽象

Gateway 路径需要一个能在生产者（worker 协程）和消费者（HTTP SSE 协程）之间传事件的中介。这就是 StreamBridge。

抽象签名（`stream_bridge/base.py:37-72`）：

```python
class StreamBridge(abc.ABC):
    async def publish(self, run_id: str, event: str, data: Any) -> None: ...
    async def publish_end(self, run_id: str) -> None: ...
    def subscribe(self, run_id: str, *, last_event_id: str | None = None,
                  heartbeat_interval: float = 15.0) -> AsyncIterator[StreamEvent]: ...
    async def cleanup(self, run_id: str, *, delay: float = 0) -> None: ...
```

`StreamEvent` 携带三个字段：`id`（单调递增，SSE `id:` 字段，支持 Last-Event-ID 重连）、`event`（事件名）、`data`（任意 JSON-able payload）。

#### MemoryStreamBridge 的内存实现

`MemoryStreamBridge`（`stream_bridge/memory.py:25-133`）的核心数据结构：

```python
@dataclass
class _RunStream:
    events: list[StreamEvent]      # 环形 buffer，maxsize=256
    condition: asyncio.Condition   # 通知订阅者有新事件
    ended: bool                    # publish_end 标志
    start_offset: int              # 因 maxsize 截断而被丢掉的事件数
```

每个 run 一个 `_RunStream`。`publish` 把事件 append 到 list，超过 maxsize 时把最早的 `overflow` 个砍掉，`start_offset += overflow` 记账（`memory.py:68-77`）。

**Last-Event-ID 重连的实现**（`memory.py:51-64`）：

```python
def _resolve_start_offset(self, stream, last_event_id):
    if last_event_id is None:
        return stream.start_offset
    for index, entry in enumerate(stream.events):
        if entry.id == last_event_id:
            return stream.start_offset + index + 1   # 从下一条开始
    if stream.events:
        logger.warning("last_event_id=%s not found...", last_event_id)
    return stream.start_offset
```

如果客户端给的 `last_event_id` 还在 buffer 里——从下一条开始重放。如果已经被 maxsize 挤掉了——警告并从最早的事件开始重放，让前端自己去重（前端按 event id 去重）。

**heartbeat 的实现**（`memory.py:96-118`）：

```python
while True:
    async with stream.condition:
        if 有可读事件:
            entry = stream.events[local_index]; next_offset += 1
        elif stream.ended:
            entry = END_SENTINEL
        else:
            try:
                await asyncio.wait_for(stream.condition.wait(), timeout=heartbeat_interval)
            except TimeoutError:
                entry = HEARTBEAT_SENTINEL
            else:
                continue   # 被唤醒，下一轮 while 会拿到事件
    # 锁外 yield
```

15 秒没新事件就发一个心跳——保证 nginx / 浏览器不会因为闲置太久关掉连接。心跳走 `__heartbeat__` 这个特殊事件名，SSE consumer 转成空 `: ping\n\n` 注释帧（注释帧浏览器接收但不触发 onmessage）。

#### 跨进程的 Redis 实现

`async_provider.py:52` 把 redis 留作 NotImplementedError："Redis stream bridge planned for Phase 2"。逻辑上 Redis 实现要解决：多 Gateway 实例下，run_agent 跑在 worker A、SSE consumer 接在 worker B 的情况。MemoryStreamBridge 不能跨进程，所以这种场景必须用 Redis Pub/Sub + Streams（保留事件历史给 Last-Event-ID 用）。

DeerFlow 当前部署模式（单 Gateway 进程 + 多 channels 在同进程内）暂时用不到 Redis。但抽象已经留好——`StreamBridge` 的接口里没有任何 in-memory 假设，添加 RedisStreamBridge 不需要改 worker。

### 12.2.6 DeerFlowClient 的三个 set——三个独立不变式

DeerFlowClient.stream() 在一次调用生命周期内维护三个 `set[str]`（`client.py:581-588`）：

```python
seen_ids: set[str] = set()           # values 路径内部 dedup
streamed_ids: set[str] = set()       # messages → values 跨模式 dedup
counted_usage_ids: set[str] = set()  # usage_metadata 幂等计数
```

乍看像"三份几乎一样的东西"，可不可以合成一个？答案是**绝对不行**，每个 set 管的不变式不同：

| Set | 不变式 | 加入时机 | 查询时机 |
|---|---|---|---|
| `seen_ids` | 连续 values 快照里同一条 message 只生成一个 messages-tuple | values 分支处理一条消息后 | values 分支处理下一条消息前 |
| `streamed_ids` | 已经通过 messages mode token 级流过的消息，values 快照不再合成完整事件 | messages 分支每发一个 AI/tool 事件后 | values 分支看到消息时 |
| `counted_usage_ids` | 同一份 usage_metadata 在 messages 末尾 chunk 和 values 快照里各一份，只算一次 | `_account_usage()` 第一次接受时 | `_account_usage()` 每次调用 |

#### 时序图——为什么不能只用一个 set

```mermaid
sequenceDiagram
    participant M as messages mode
    participant V as values mode
    participant SS as streamed_ids
    participant SU as counted_usage_ids
    participant SE as seen_ids

    Note over M: 第一个 AI text chunk 到达 (id=ai-1)
    M->>SS: add(ai-1)
    Note over M: 中间若干 chunks
    Note over M: 最后一个 chunk 带 usage_metadata
    M->>SU: add(ai-1)
    Note over V: snapshot 到达，包含同一条 AIMessage(ai-1)
    V->>SE: add(ai-1)
    V->>SS: 查询 → 已存在，跳过文本合成
    V->>SU: 查询 → 已存在，不重复计数
```

关键观察：**同一个 message id 在三个 set 里的"加入时间点"不同**。

- `seen_ids` 永远在 values 快照到达时加入。一条只出现在 messages 流而 values 还没到达的消息，永远不在 `seen_ids` 里。
- `streamed_ids` 在 messages 流的第一个有效事件时加入。一条只通过 values 快照到达的非 AI 消息（HumanMessage、被 truncate 的 tool 消息），永远不在 `streamed_ids` 里。
- `counted_usage_ids` 只在看到非空 `usage_metadata` 时加入。一条没有 usage 的消息（tool message、错误消息），永远不进去。

**集合包含关系**：`counted_usage_ids ⊆ (streamed_ids ∪ seen_ids)` 大致成立，但**不严格**——一条消息可能在 messages 模式流完文本但**在最后那个带 usage 的 chunk 之前**就被 values snapshot 赶上。此时它已经在 `streamed_ids`，但还不在 `counted_usage_ids`。

如果合并成一个 dict-of-flags，这个微妙的时序依赖会**从类型系统里消失**，变成注释里的一句话。三个独立 set 把不变式显式化：每个 set 名对应一个"我管什么"的口头答案。改代码的人看到 `streamed_ids.add(msg_id)` 立刻知道"这是 messages → values 的 handoff 标记"，看到 `counted_usage_ids` 知道"这是 usage 幂等"。**显式的不变式胜过隐式的注释**——这是和"两条路径不合并"同一种工程哲学。

---

## 12.3 第三节：RunJournal 与可观测性

到目前为止，我们关心的都是事件**流向消费者**。但 run 还有一份事件流要写到**审计日志**：每个 LLM 请求/响应、每次中间件改动、每条 token usage——这些不能丢。RunJournal（`runtime/journal.py`）就是这件事的实现。

### 12.3.1 LangChain callback 集成

RunJournal 继承 `BaseCallbackHandler`（`journal.py:37-49`），在 worker 构建 RunnableConfig 时挂到 `callbacks` 列表里（`worker.py:222-225`）：

```python
if journal is not None:
    config.setdefault("callbacks", []).append(journal)
```

然后 LangGraph 在 graph 执行的各个 hook 上自动调它的方法。RunJournal 实现了这些 hook：

| 回调 | 触发时机 | 写入的事件 |
|---|---|---|
| `on_chain_start` (parent_run_id=None) | 根 graph 启动 | `run.start` (trace) |
| `on_chain_end` | 根 graph 结束 | `run.end` (outputs) |
| `on_chain_error` | 根 graph 异常 | `run.error` (error) |
| `on_chat_model_start` | LLM 调用开始 | `llm.human.input` (首条 human message) |
| `on_llm_end` | LLM 调用结束 | `llm.ai.response` + token 累计 |
| `on_llm_error` | LLM 调用失败 | `llm.error` (trace) |
| `on_tool_end` | tool 调用返回 | `llm.tool.result` (message) |

**故意不实现 `on_llm_new_token`**（`journal.py:8`）。理由是审计日志只需要"完整消息"粒度，不需要 token 粒度——后者一次 LLM 调用能产生上千个事件，写到 SQLite 会把延迟拖死。token 流给消费者就行了，审计走 message 级别。

`on_chat_model_start` 是抓 first human message 的最佳位置（`journal.py:117-160`）：

```python
if not self._first_human_msg and messages:
    for batch in reversed(messages):
        for m in reversed(batch):
            if isinstance(m, HumanMessage) and m.name != "summary":
                ...
                self.set_first_human_message(m.text)
                self._put(event_type="llm.human.input", ...)
                break
```

为什么不在 `on_chain_start` 抓？因为 `on_chain_start` 在每个 graph 节点都会触发，而且早期节点的 messages 可能被 summarization 改写。LLM 调用前的那一刻是最稳定的——messages 完全结构化、就是模型要看的内容。

`on_llm_end` 做两件事（`journal.py:166-228`）：

1. 写 `llm.ai.response` 事件，content 是 `message.model_dump()`，metadata 携带 `caller`、`usage`、`latency_ms`、`llm_call_index`。
2. 累计 token usage 到 `_total_input_tokens` / `_total_output_tokens` / `_total_tokens` / `_llm_call_count`。

### 12.3.2 Caller 识别——tags 注入

```
journal._identify_caller(tags) → "lead_agent" | "subagent:{name}" | "middleware:{name}"
```

实现（`journal.py:321-329`）：

```python
def _identify_caller(self, tags: list[str] | None) -> str:
    _tags = tags or []
    for tag in _tags:
        if isinstance(tag, str) and (tag.startswith("subagent:") or tag.startswith("middleware:") or tag == "lead_agent"):
            return tag
    return "lead_agent"
```

每个事件都带 `caller` 字段，方便事后统计："这个 thread 的 token 消耗里 subagent:bash 占了多少？" "title 中间件总共调了几次 LLM？"

注意 lead agent 不主动注入 tag，缺省就是 `"lead_agent"`。subagent 和 middleware 必须自己 tag——这把"显式标记"的成本放在了少数派身上，多数派零成本。

### 12.3.3 token usage 累计——in-memory + flush_threshold 批量写

`_put` 把事件追加到 `self._buffer: list[dict]`（`journal.py:260-273`）。当 buffer 满 `flush_threshold=20` 时调 `_flush_sync`：

```python
def _flush_sync(self) -> None:
    if not self._buffer: return
    if self._pending_flush_tasks: return       # 避免并发写
    try:
        loop = asyncio.get_running_loop()
    except RuntimeError:
        return                                  # 没 loop，留在 buffer
    batch = self._buffer.copy()
    self._buffer.clear()
    task = loop.create_task(self._flush_async(batch))
    self._pending_flush_tasks.add(task)
    task.add_done_callback(self._on_flush_done)
```

为什么这么繁？因为 `BaseCallbackHandler` 的方法是**同步**的，但 `RunEventStore.put_batch` 是 async。RunJournal 必须在同步 callback 里 fire-and-forget 一个 async task。三个保护机制：

1. **`_pending_flush_tasks` 防并发**——同一时间只允许一个 flush in-flight。SQLite 不喜欢同一连接被多个协程并发写。
2. **`get_running_loop` 失败时不丢事件**——保留在 buffer，等 worker 的 finally 段同步调 `await journal.flush()` 排空。
3. **flush 失败时事件回吐**（`_flush_async` 异常分支，`journal.py:308-311`）——`self._buffer = batch + self._buffer`，下一次 flush 重试。

`get_completion_data`（`journal.py:372-382`）返回 token 总量、message_count、last_ai_message、first_human_message——worker 把这些写进 `run_manager.update_run_completion(run_id, ...)`，最终落到 RunStore 的 RunRow 里。前端的"本次回复用了多少 token"就是从这儿读的。

---

## 12.4 第四节：Checkpointer / Store

LangGraph 的状态持久化分两层：**Checkpointer**（per-thread state 快照）和 **Store**（跨 thread 的 KV 存储）。DeerFlow runtime 都做了配置化封装。

### 12.4.1 Checkpointer vs Store——一张图说清

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Checkpointer                                │
│                                                                       │
│  thread_id="t1"  ──→ checkpoint_v1, checkpoint_v2, checkpoint_v3     │
│  thread_id="t2"  ──→ checkpoint_v1, checkpoint_v2                    │
│  thread_id="t3"  ──→ checkpoint_v1                                    │
│                                                                       │
│  每个 checkpoint 是一份 ThreadState 的完整快照（messages/title/...）  │
│  按 thread_id 分组，按 timestamp 形成有向链                            │
│  作用：会话历史持久化、HITL 恢复、rollback 支持                        │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                              Store                                   │
│                                                                       │
│  ns=("memory", "user-default")     key="facts"      value={...}      │
│  ns=("threads",)                   key="t1"         value={...}      │
│  ns=("uploads", "t1")              key="report.pdf" value=<bytes>    │
│                                                                       │
│  跨 thread 的 KV 存储，namespace 是 tuple                              │
│  作用：跨会话记忆、用户偏好、共享资源                                   │
└─────────────────────────────────────────────────────────────────────┘
```

两个完全不同的关注点：

- **Checkpointer**——你这一次会话的状态快照。中断恢复、回滚、checkpoint history 都靠它。
- **Store**——跨会话的"我记得你"。memory 模块、thread metadata、artifact registry 都用它。

实现上两者**共用同一个数据库连接配置**（`store/provider.py` 注释："The backend mirrors the configured checkpointer"）。配 SQLite 就两个都 SQLite，配 Postgres 两个都 Postgres——避免半 SQLite 半 Postgres 的怪配置。

### 12.4.2 Provider 抽象——sync / async 双供给

DeerFlow 给 checkpointer 和 store 各提供两套入口：

```
checkpointer/
├── provider.py        get_checkpointer()      ← sync 单例（CLI、DeerFlowClient）
│                       checkpointer_context() ← sync context manager
└── async_provider.py  make_checkpointer()     ← async context manager（FastAPI lifespan）
```

为什么两套都要？因为 LangGraph 的 sync/async checkpointer 是**两个不同的类**：

- 同步路径：`SqliteSaver` / `PostgresSaver` / `InMemorySaver`
- 异步路径：`AsyncSqliteSaver` / `AsyncPostgresSaver` / `InMemorySaver`（in-memory 同一个）

```python
# provider.py:65-92 (sync)
from langgraph.checkpoint.sqlite import SqliteSaver
with SqliteSaver.from_conn_string(conn_str) as saver: ...

# async_provider.py:52-62 (async)
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver
async with AsyncSqliteSaver.from_conn_string(conn_str) as saver: ...
```

DeerFlowClient 用 sync（`client.py:243-248`：`from deerflow.runtime.checkpointer import get_checkpointer`），Gateway 用 async（FastAPI lifespan：`async with make_checkpointer(app_config) as cp:`）。两套实现自己处理 connection pool、setup、cleanup。

### 12.4.3 配置化切换

`config.yaml` 里的 `checkpointer` 段：

```yaml
checkpointer:
  type: sqlite                           # memory | sqlite | postgres
  connection_string: "data/store.db"     # SQLite 路径或 PG URL
```

或者使用统一的 `database` 段（async_provider 支持，`async_provider.py:86-122`）：

```yaml
database:
  backend: postgres                      # memory | sqlite | postgres
  postgres_url: "postgresql://..."
  checkpointer_sqlite_path: "data/store.db"
```

工厂函数依次走：

```
make_checkpointer(app_config)
    ↓
1. app_config.checkpointer != None ?         (legacy 优先)
   Yes → _async_checkpointer(checkpointer_cfg)
2. app_config.database != None and != memory ?
   Yes → _async_checkpointer_from_database(db_cfg)
3. fallback → InMemorySaver()
```

兼容老配置 + 引导新统一配置。

InMemorySaver 是默认 fallback——这意味着即使用户什么都不配，DeerFlow 也跑得起来。代价是进程重启所有 thread 历史就没了。这种"零配置即可用、配置后才持久化"的渐进式默认值是 SDK 友好性的关键——开箱即用 + 上生产再换持久化后端。

---

## 12.5 综合：工程启示

把整章串起来，三个反复出现的工程原则：

### 12.5.1 复用 = 复杂度迁移

写代码的时候我们都被教过 DRY——Don't Repeat Yourself。但 DRY 本质是**对相同抽象层级的相同概念去重**。当两段相似代码服务于不同消费者模型（async HTTP vs sync in-process）、不同序列化要求（JSON wire vs 原生对象）、不同生命周期（run-tracked vs ephemeral）时，强行去重等于把这些差异塞到一个共享层里——共享层会膨胀、会长出条件分支、会变成 god object。

**复用不是免费的**。复用消除的是"代码行数的重复"，引入的是"运行时复杂度"——线程、队列、事件循环桥接、抽象漏洞。问题不在"行数 vs 复杂度哪个该优化"，而在"哪个对维护者更友好"。**显式的代码重复比隐式的架构复杂度好维护**——前者读到第 N 行就明白，后者要在脑子里维护一张多层调用图。

DeerFlow 两条流式路径就是这个原则的现身说法：8 个维度的差异说明它们是两个抽象，不是同一个抽象的两份实现。共享的只有 `create_agent()` 工厂——那才是真正同层概念。再往下走每一行重复都是值得的。

### 12.5.2 命名一致性 vs 跨协议层正确性

`messages` / `messages-tuple` / SSE `messages` 是同一概念在三个协议层的名字。直觉上"用同一个常量"是对的——但实际行不通：HTTP wire 上 `messages` 已经被另一种 mode 占用（complete updates，无 tuple），所以 SDK 必须叫 `messages-tuple`。

这是一种很隐蔽的紧耦合：**命名一致性**和**协议层正确性**冲突时，正确性胜出。DeerFlow 的解法是 worker.py 第 248-256 行做显式翻译——而不是让上游或下游"用错的名字"。每一层说自己的母语，翻译只在边界发生。

教训：**抽象常量只能描述一层**。跨层共享会让某一层说错语言。如果你抽出了一个 `STREAM_MODE_MESSAGES` 常量，然后在 Channels 里用，bug 立刻出现——因为 Channels 走 HTTP，需要的是 `"messages-tuple"`。这种"看起来该共享其实不能共享"的字符串，应该让翻译显式化、让每个协议层在自己的入口做转换。

### 12.5.3 三个 set = 三个不变式

DeerFlowClient 的 `seen_ids` / `streamed_ids` / `counted_usage_ids` 看起来高度冗余。合并成一个 dict-of-flags 能省内存、省代码。但合并后**不变式在哪里？** 答案是"在 commit message 里"或"在长长的注释里"——也就是说，**从类型系统里消失了**。

三个独立 set 的好处不是"集合操作快"，而是**每个 set 名是一个可以口头回答的问题**：

- `seen_ids` 里有什么？"values 路径已经处理过的 message id"。
- `streamed_ids` 里有什么？"已经通过 messages mode token 流过的 message id"。
- `counted_usage_ids` 里有什么？"usage_metadata 已经算进总量的 message id"。

改代码的人看到 `streamed_ids.add(msg_id)` 立刻知道这一行的语义。合并成 `processed_ids[msg_id] = {"streamed": True, "usage_counted": True, "snapshot_seen": False}` 之后，每次读这一行都得先看 dict 的字段定义。**显式状态机的可读性远胜于隐式 flag 字典**。

---

## 12.6 小结：runtime 是 SDK 的真正边界

第 3 章讲三层 SDK 时我们说，DeerFlow 的入口是三套：HTTP API、嵌入式 client、LangGraph CLI。本章把 runtime 这一层拆开后，可以看到这三套入口在 runtime 层汇聚成两条流式路径 + 一个 RunManager + 一份 RunJournal。

```
┌──────────────────────────────────────────────────────────────────────────┐
│                       Application Layer (三套入口)                        │
│   HTTP /api/runs/stream        DeerFlowClient.stream()        Studio CLI  │
└──────────┬─────────────────────────────┬─────────────────────────────┬────┘
           │                             │                             │
           ▼                             ▼                             ▼
┌────────────────────────┐   ┌────────────────────────┐   ┌────────────────┐
│ Gateway 路径            │   │ DeerFlowClient 路径    │   │ Studio 路径     │
│  RunManager + Worker    │   │   sync stream()        │   │ langgraph dev   │
│  StreamBridge + SSE     │   │   3 sets dedup         │   │ 自带 in-mem    │
│  RunJournal             │   │                        │   │ checkpointer   │
└──────────┬──────────────┘   └──────────┬─────────────┘   └────────┬──────┘
           │                             │                          │
           └─────────────┬───────────────┴──────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    Shared: create_agent() factory                         │
│                Checkpointer (per-thread state)                            │
│                Store (cross-thread KV)                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

runtime 不是 agent 的内部实现细节，它是 SDK 形态分化的真正边界。三套入口在这一层各自取自己需要的能力组合：

- Gateway 要 RunManager（生命周期）、StreamBridge（跨进程事件）、Journal（审计）。
- DeerFlowClient 全都不要，直接 yield。
- Studio 走 LangGraph 自己的 in-memory 实现，DeerFlow 这一层基本透明。

**同一个 agent 工厂，三种生命周期管理，两条流式路径，一份 checkpoint 抽象**——这就是 runtime 这一层的设计形状。它不优雅，但每一处看起来"重复"的地方都对应一个真实存在的边界差异：跨进程边界、sync/async 边界、协议层边界、消费者模型边界。把这些边界看清，runtime 就不再是一团乱麻，而是一组**各管一种边界**的薄抽象。

下一章我们换个视角，从单进程转到多进程——看 DeerFlow 如何把这套 runtime 包装成可水平扩展的 Gateway 服务，以及 nginx + langgraph-sdk + IM channels 如何在外层把"一份 runtime"分发给不同的接入端。
