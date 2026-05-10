# 第 2 章 系统拓扑与组件边界：Nginx + LangGraph + Gateway + Next.js

> 一个看上去是"三服务"的系统，在源码里可能是两个进程；一个看上去是"LangGraph Server"的端口，背后可能是一个 FastAPI router。本章拆开 DeerFlow 的进程拓扑，解释每条线为什么这样画。

## 2.1 三服务进程拓扑：从架构图到端口表

打开 `backend/docs/ARCHITECTURE.md`，最先映入眼帘的是一张四层结构图——Client → Nginx → 三个上游 → 共享配置。把图压成端口表是这样：

| 端口 | 服务 | 角色 | 启动入口 |
| --- | --- | --- | --- |
| 2026 | Nginx | 统一反向代理、SSE 透传、CORS 终结 | `docker/nginx/nginx.conf` / `nginx.local.conf` |
| 3000 | Frontend | Next.js 16 SSR + CSR | `frontend/Dockerfile`（target: `dev`/`prod`） |
| 8001 | Gateway API | FastAPI，承载所有非 agent endpoint **以及** LangGraph 兼容协议 | `backend/app/gateway/app.py:215` |
| 2024 | LangGraph Server（架构文档形态） | LangGraph Platform 标准 runtime | `backend/langgraph.json:1` |
| 8002 | Provisioner（可选） | Kubernetes 模式下的 sandbox provisioner | `docker/provisioner/` |

按 `backend/docs/ARCHITECTURE.md:7-51` 的拓扑图重画一下，去掉装饰，只留进程边界：

```
                           +---------------------+
   Browser  ──────────▶    │   Nginx  :2026      │
                           │  (单一入口)          │
                           +---------------------+
                              │      │      │
   /api/langgraph/*  ─────────┘      │      │
   /api/*            ────────────────┘      │
   /*                ───────────────────────┘
        │                          │                     │
        ▼                          ▼                     ▼
+---------------+      +-----------------------+    +--------------+
│ LangGraph     │      │  Gateway API :8001    │    │ Frontend     │
│ Server :2024  │      │  - models / mcp       │    │ Next.js :3000│
│ - agent runtime│     │  - skills / memory    │    │ - SSR + CSR  │
│ - SSE stream  │      │  - uploads / threads  │    │              │
│ - checkpointer│      │  - artifacts          │    │              │
+---------------+      │  - suggestions / runs │    +--------------+
                       +-----------------------+
                              │             │
                              ▼             ▼
                     config.yaml   extensions_config.json
                     （唯一真相源）
```

**为什么是三服务而不是单体？**这背后有一条很硬的产品决策线：

- **LangGraph Server** 是 LangGraph Platform 的协议产物。它要求 graph 在 `langgraph.json` 里被注册（见 `backend/langgraph.json:1-17`），运行时由平台接管 thread state、checkpoint、SSE 协议、Studio 调试钩子。把它内嵌到 FastAPI 里，意味着要么放弃 Studio、放弃 LangGraph SDK 的开箱兼容，要么重新实现一份。
- **Gateway** 是普通 FastAPI（`backend/app/gateway/app.py:224`），承担一切"不像 agent"的能力——文件上传、模型清单、MCP 配置、artifact 下发、follow-up 建议生成。这些用 LangGraph 的 graph 形态去做属于杀鸡用牛刀。
- **Frontend** 是 Next.js，需要 SSR（auth 校验 + first paint）+ CSR（chat UI），独立进程是为了让 Node 运行时与 Python 解耦——Python 不想绑死 Node，Node 不想绑死 uvicorn。

**反事实**：如果把所有东西塞进 Next.js（API Routes + 嵌入式 Python via subprocess），SSR 时长会被 Python 冷启动拖崩；如果把所有东西塞进 FastAPI（用 Jinja 渲染），就丢掉 Next.js 的增量编译、React Server Components、i18n route。**三进程是接缝最自然的位置**。

## 2.2 路由分发的契约

Nginx 的契约写在 `docker/nginx/nginx.conf:49-211`，一句话总结：

```
/api/langgraph/<path>   →  rewrite 成 /api/<path>  →  upstream gateway:8001
/api/<path>             →  upstream gateway:8001（按具体 location 匹配）
/<path>                 →  upstream frontend:3000
```

注意 `nginx.conf:49-73` 那一段：

```nginx
location /api/langgraph/ {
    rewrite ^/api/langgraph/(.*) /api/$1 break;
    proxy_pass http://$gateway_upstream;
    proxy_buffering off;          # SSE 不缓冲
    proxy_set_header X-Accel-Buffering no;
    chunked_transfer_encoding on;
}
```

这条 location 把"LangGraph 协议入口"和"普通 Gateway endpoint"都丢给同一个 upstream，但前者关闭了 buffering 和 cache——这是 SSE 能流式吐 token 的硬条件。如果忘了这两行，浏览器要等到 nginx buffer 满才看到第一个字符，调一遍 LangGraph 的所有人都踩过。

更耐人寻味的是 `backend/CLAUDE.md` 暴露的事实：

> `make dev`、Docker dev 和生产环境都让 agent runtime 在 Gateway 里跑，靠 `RunManager` + `run_agent()` + `StreamBridge`（位于 `packages/harness/deerflow/runtime/`）。Nginx 把 runtime 暴露在 `/api/langgraph/*` 上，再 rewrite 到 Gateway 的 native `/api/*` router。

也就是说，**生产部署里那个端口 2024 的 LangGraph Server 进程其实并不存在**——它的协议表面被 Gateway 一个进程同时持有。`backend/langgraph.json` 只在 `langgraph dev`（LangGraph Studio 调试）和测试场景生效。这是一种"协议保留 + 进程合并"的优雅折衷：

- 对前端 SDK 来说，`/api/langgraph/*` 就是一个标准的 LangGraph Platform endpoint，`langgraph-sdk` 的 `useStream` hook 直接用（见 `frontend/CLAUDE.md` 提到的 `getAPIClient()`）。
- 对运维来说，少一个进程、少一份 systemd unit、少一套日志聚合配置。
- 对 Studio 用户来说，仍可以单独 `cd backend && langgraph dev` 拉起独立 2024 端口做断点调试。

**关键工程含义：thread 删除流被切成两半**。`backend/docs/ARCHITECTURE.md:413-425` 描述：

```
DELETE /api/langgraph/threads/{thread_id}   → LangGraph 删 checkpointer state
DELETE /api/threads/{thread_id}             → Gateway threads.py 删 .deer-flow/threads/{id}/ 目录
```

哪怕这两条路径在生产里都打到同一个 8001 进程，**它们仍然是两个不同的 router、两次独立的 HTTP 调用**（见 `backend/app/gateway/routers/threads.py:1-30` 的 module docstring，已明确把 LangGraph Platform 兼容删除和本地 filesystem 清理写进同一个文件）。前端必须发两次 DELETE。

为什么不让一次 DELETE 同时清两边？因为 thread state 的所有权在 LangGraph 协议层（checkpointer + store），filesystem 工件的所有权在 DeerFlow 应用层（uploads/outputs/workspace）。**让一个进程内部跨权限边界做"原子双删"是个反模式**——一旦其中一边失败，需要补偿事务。两次独立 HTTP 让前端 UX 显式承担"先删 state，再删盘"的顺序，删 state 失败时盘里的内容仍然可重新关联到新 thread；删盘失败时是孤儿垃圾，可以离线 GC。这是典型的"跨进程数据生命周期"问题：**进程边界 ≠ 协议边界**，DeerFlow 把协议边界保留下来作为契约文档，即便它在物理上已经塌缩成单进程。

## 2.3 Gateway API 的 router 列表与职责

`backend/app/gateway/app.py:14-30` 一次 import 进来 14 个 router 模块。`backend/app/gateway/routers/` 目录下能看到对应的 14 个文件。把 `ARCHITECTURE.md:79-94` 列举的 7 类核心 router（再加上 `backend/CLAUDE.md` 列出的扩展 router）逐条解读：

1. **`models.py` → `/api/models`**：列出 `config.yaml` 里所有 `models[]`，给前端的"模型选择器"。`GET /` 返回名字列表，`GET /{name}` 返回 thinking/vision 等能力位。前端按 capability 决定要不要显示思考开关。
2. **`mcp.py` → `/api/mcp`**：读写 `extensions_config.json` 的 `mcpServers`。`PUT /config` 写盘后，依赖 MCP manager 的 mtime cache 自动失效（`packages/harness/deerflow/mcp/`）——这是**典型的"配置即数据"模式**，避免维护内存中的副本。
3. **`skills.py` → `/api/skills`**：管理 `skills/{public,custom}` 目录下的 SKILL.md。`POST /install` 把 `.skill` ZIP 解压到 `custom/`。enabled 状态写进 `extensions_config.json`，与 MCP 共享同一份扩展配置文件。
4. **`memory.py` → `/api/memory`**：暴露 `users/{user_id}/memory.json` 的视图与重新加载入口。注意它不暴露 LLM 的 fact extraction 队列——后台 Memory 提取由 `MemoryMiddleware` 异步推动，前端只读快照。
5. **`uploads.py` → `/api/threads/{id}/uploads`**：上传走 `multipart/form-data`，Gateway 把文件放进 `.deer-flow/users/{user_id}/threads/{thread_id}/user-data/uploads/`，PDF/PPT/Excel/Word 触发 `markitdown` 异构转 Markdown。`backend/app/gateway/routers/uploads.py:1-100` 还做了 path traversal 校验、symlink 拒绝、duplicate 自动加 `_N` 后缀。
6. **`threads.py` → `/api/threads/{id}`**：上面解释过的"LangGraph 删 state，Gateway 删盘"分裂的另一半。`DELETE /` 调 `Paths.delete_thread_dir()` 清 `.deer-flow/threads/{id}/`。同一个 router 里还合并了 LangGraph Platform 兼容的 thread 创建/搜索/state 端点（见 `backend/app/gateway/routers/threads.py:1-30` 模块说明）。
7. **`artifacts.py` → `/api/threads/{id}/artifacts/{path}`**：把 sandbox 输出的文件作为 HTTP 资源对外。HTML/SVG/XHTML 强制走 `Content-Disposition: attachment` 防 XSS——这是文件托管型 endpoint 的常识但常被遗忘。
8. **`suggestions.py` → `/api/threads/{id}/suggestions`**：LLM 生成 follow-up 问题。**为什么不放进 LangGraph 的 graph？**因为它是一次性、无状态的、不需要进 thread state、用一个完全不同的低成本模型——把它放进主 graph 等于污染 ThreadState 与 checkpoint。
9. **`thread_runs.py` + `runs.py`**：LangGraph Platform 兼容的 run 生命周期（create / stream / wait / cancel / messages / events），底层走 `RunManager` + `StreamBridge`（`packages/harness/deerflow/runtime/`）。
10. **`agents.py` / `feedback.py` / `channels.py` / `assistants_compat.py` / `auth.py`**：自定义 agent CRUD、用户反馈打分、IM 渠道桥接（Feishu/Slack/Telegram/钉钉）、LangGraph assistants 协议 stub、登录/登出。

`/api/sandboxes/*`（`docker/nginx/nginx.conf:192-200`）单独被代理到 provisioner 容器（8002），只有 Kubernetes sandbox 模式启用时存在。

## 2.4 共享配置面：谁是真相源

`backend/docs/ARCHITECTURE.md:42-50` 那张"Shared Configuration"图非常精炼，但真正的工程问题是：**两份配置被 Gateway 与 LangGraph runtime 同时读取，怎么避免漂移？**

DeerFlow 的答案是"文件即真相，进程不缓存写"：

- `config.yaml`：模型、工具、sandbox、summarization 等。`get_app_config()` 内部带 mtime-aware cache（见 `backend/CLAUDE.md` "Config Caching" 段），文件 mtime 增大或路径变化就重新解析。**没有任何 endpoint 会把 config 写回 `config.yaml`**——它由人或 IaC 工具维护。
- `extensions_config.json`：MCP 服务器、skill enabled flag。**Gateway 的 `mcp.py` 与 `skills.py` 都会写**，写完之后 LangGraph 端的 MCP/skill loader 通过 mtime 检测被动 reload。

真相源的契约是这样切分的：

```
config.yaml              ──读──▶  Gateway 进程 + LangGraph runtime（同一进程，但分模块）
                            ▲
                            └────  人 / make config-upgrade

extensions_config.json   ──读──▶  Gateway 进程 + LangGraph runtime
                            ▲
                            └────  Gateway PUT /api/mcp/config 或 /api/skills/{name}
```

**反事实**：如果把"MCP enabled 状态"放进进程内存而不是文件，重启后丢失；放进数据库又要新建一张表、迁移、备份。文件 + mtime 是这一类"少量、低写频、需要外部工具可见"配置的最优载体。一旦 MCP 的写频上来（比如每小时几百次），就需要换成 Redis 或 sqlite——但那也意味着 DeerFlow 长出了一条"配置事件流"，那是另一个量级的复杂度。

## 2.5 一次请求的全程走读

照着 `ARCHITECTURE.md:347-380` 把"用户发一句 'Hello' 到 SSE 回流"这条路径细化：

```
[1] Browser
     │  POST /api/langgraph/threads/{tid}/runs/stream
     │  body: {"input": {"messages": [{"role":"user","content":"Hello"}]}}
     ▼
[2] Nginx :2026
     │  匹配 location /api/langgraph/
     │  rewrite → /api/threads/{tid}/runs/stream
     │  proxy_buffering off → 关闭中间层缓冲
     ▼
[3] Gateway :8001  (app/gateway/routers/thread_runs.py)
     │  AuthMiddleware → CSRFMiddleware → require_permission
     │  start_run() 把请求注册到 RunManager
     ▼
[4] LangGraph runtime（嵌在 Gateway 进程里）
     │  load thread state from checkpointer (langgraph.json:14)
     │  run middleware chain: ThreadDataMiddleware → UploadsMiddleware
     │    → SandboxMiddleware → DanglingToolCall → LLMErrorHandling
     │    → Guardrail → SandboxAudit → ToolErrorHandling
     │    → Summarization → TodoList → TokenUsage → Title
     │    → Memory → ViewImage → DeferredToolFilter
     │    → SubagentLimit → LoopDetection → Clarification
     │  调 model.astream() 或 model.ainvoke()
     ▼
[5] Tool 调用（如果模型决定 call tool）
     │  bash / web_search / read_file / task / ... 经 sandbox 执行
     ▼
[6] StreamBridge 把 LangGraph 的 stream_mode=["values","messages","custom"]
     │  转换成 LangGraph Platform 协议 SSE 事件
     ▼
[7] Nginx 透传 SSE（无 buffering）
     ▼
[8] Browser useStream hook 收到 message-tuple delta
```

整条链路里**进程切换只有一次**（Browser → Nginx → Gateway 是一个 TCP hop，Gateway 内部全部是 in-process function call）。这是为什么 first-token-latency 在本机能压到 200ms 以内：没有跨进程序列化、没有 IPC、没有第二次 TLS 握手。

如果按 ARCHITECTURE.md 字面理解、把 LangGraph Server 真的拉起独立进程跑在 2024 端口，那么 [3] 之后还要再过一次 nginx → 2024 → langgraph-server-process，多一次 HTTP 序列化和反序列化。**这是"协议保留 + 进程合并"在性能上的具体收益**。

## 2.6 文件上传跨服务流：为什么走 Gateway 而非 LangGraph

`ARCHITECTURE.md:386-410` 把上传画成四步。问题是：**LangGraph Server 也支持 multipart 上传 endpoint，为什么 DeerFlow 选择走 Gateway？**

```
[1] Browser
    POST /api/threads/{tid}/uploads     （注意没有 /langgraph/ 前缀）
    multipart/form-data: files[]
    │
    ▼
[2] Nginx 匹配 location ~ ^/api/threads/[^/]+/uploads
    │  client_max_body_size 100M
    │  proxy_request_buffering off
    │
    ▼
[3] Gateway uploads.py
    │  路径校验 → claim_unique_filename → open_upload_file_no_symlink
    │  写入 .deer-flow/users/{uid}/threads/{tid}/user-data/uploads/
    │  PDF/PPT/.. → markitdown 异步转 Markdown
    │
    ▼
[4] 返回 {filename, virtual_path, artifact_url}
    │
    ▼
[5] 下一次 agent run
    UploadsMiddleware 扫目录，把文件清单注入 messages
```

**核心区分点：上传的是无状态文件，不是 thread state**。LangGraph 的 thread state 存在 checkpointer（SQLite/Postgres）里，是受版本/分支控制的有状态对象；上传文件则是放在文件系统里、由 sandbox virtual path（`/mnt/user-data/uploads/`）映射出去的不可变 blob。如果硬塞进 LangGraph：

- 要么把文件 base64 进 ThreadState（checkpoint 体积爆炸，每次状态快照都要拷贝）；
- 要么写一个 LangGraph custom endpoint（绕开 LangGraph Platform 协议规范，再失去 SDK 兼容）。

让 Gateway 持有上传，等 agent 跑起来时由 `UploadsMiddleware` 主动扫盘并注入消息列表，是**"状态留 LangGraph、副作用留 Gateway"**这条边界的典型应用。同样的逻辑解释了 `artifacts.py` 为什么也在 Gateway——它读的是 sandbox 写出来的物理文件，不是 thread state。

## 2.7 进程边界的工程取舍

把上面所有线索汇总成两条对称的反事实问题：

**Q1：为什么不把 Gateway 的 endpoint 全塞进 LangGraph？**

LangGraph Server 是托管协议产物。每加一个 custom endpoint，等于给协议挂一个非标准凸起。结果是：

- 升级 LangGraph 版本时 break risk 累积；
- Studio、SDK、Cloud 部署都看不见这些 endpoint；
- 把 FastAPI 中间件（CSRF、Auth、CORS）注入 LangGraph runtime 比直接用 FastAPI 复杂得多。

DeerFlow 的当前做法（让 Gateway 同时持有 LangGraph 兼容 router 和 native router）已经把这条收益吃满——既保留 LangGraph 协议表面，又能在同一个 FastAPI app 里挂任意 native endpoint。

**Q2：为什么不把 LangGraph 的 endpoint 全代理到 Gateway？**

实际上 DeerFlow 已经这么做了。但**协议表面必须保留**。如果把 `/api/langgraph/threads/{id}/runs/stream` 改名成 `/api/runs/stream`，代价是：

- `langgraph-sdk` 的 `useStream` hook 不再能用，要 fork 或改 client；
- LangGraph Studio 接不上；
- 第三方 LangGraph 集成（监控、调试、记忆扩展）全部失效。

**两个方向的反事实都指向同一个结论**：进程合并是性能优化的自由度，协议保留是生态绑定的硬约束。DeerFlow 把这两条解耦。

## 2.8 本地开发 vs Docker vs Apple Container

同一份代码、三种运行形态：

| 形态 | 启动命令 | Nginx | Gateway | Frontend | 沙盒 |
| --- | --- | --- | --- | --- | --- |
| 本地前台 | `make dev`（`Makefile:115-118`） | 本地 nginx + `nginx.local.conf` | `uv run uvicorn ... --reload` | `pnpm dev` Turbopack | LocalSandboxProvider（无容器） |
| 本地守护 | `make dev-daemon` | 同上 | 同上 + 后台 | 同上 + 后台 | 同上 |
| Docker dev | `make docker-start`（`docker/docker-compose-dev.yaml`） | nginx:alpine 容器 | `uv run uvicorn ... --reload` 容器 | `pnpm dev` 容器 | DooD（host 的 docker.sock） |
| Docker prod | `make up`（`docker/docker-compose.yaml`） | nginx:alpine 容器 | `uvicorn ... --workers 4` | `next start` | DooD 或 K8s provisioner |
| Apple Container | `make dev` + 自动检测（`backend/docs/APPLE_CONTAINER.md`） | 本地 | 本地 | 本地 | AioSandboxProvider 优先用 `container` CLI，落不到则回 Docker |

几个关键差异藏在配置里：

- **Nginx 配置**：`docker/nginx/nginx.conf` 用 `gateway:8001` / `frontend:3000` 这样的 Docker DNS 名（`nginx.conf:28-29`）。本地直跑用 `nginx.local.conf`，里面是 `127.0.0.1:8001` 这样的 loopback。这是 Docker 与本地的唯一不可共享部分。
- **配置文件挂载**：Docker prod 把 `config.yaml` 和 `extensions_config.json` 用 read-only volume 挂进容器（`docker/docker-compose.yaml` Gateway service 段）。read-only 表示生产里 MCP 配置无法热改——这是一个权衡：production 安全 vs dev 便利。本地 `make dev` 没有这个限制。
- **DooD（Docker out of Docker）**：Gateway 容器把 host 的 `/var/run/docker.sock` mount 进来，让 `AioSandboxProvider` 直接拉 sandbox 容器作为 sibling 而不是 child（`docker/docker-compose.yaml` Gateway volumes）。如果用 DinD（容器套容器），sandbox 容器会被 cgroup 二次嵌套、网络要 NAT、文件系统要 overlay 上加 overlay——性能与运维都吃亏。
- **Apple Container 路径**：`backend/docs/APPLE_CONTAINER.md` 说在 Apple Silicon Mac 上优先用 `container` CLI（基于 Virtualization.framework，原生 ARM64），落不到再退回 Docker。这是一个**运行时探测 + 优雅降级**的样板：用户体感无感，性能在合适机器上自动起飞。

## 小结

把 DeerFlow 的拓扑当作"教科书三服务 + 一份配置"来读是入门，但真正的工程意图藏在三对张力里：

1. **协议保留 vs 进程合并**：LangGraph Platform 的 endpoint 形态完整保留在 `/api/langgraph/*`，但底层是 Gateway 的同一个 FastAPI 进程。SDK、Studio、生态全可用，又省一个进程。
2. **状态边界 vs 副作用边界**：thread state 在 LangGraph checkpointer，filesystem 工件在 Gateway 路径下。上传、artifact、cleanup 都跨这条边界，前端用两次 HTTP 显式承担生命周期顺序。
3. **配置真相 vs 进程缓存**：`config.yaml` 与 `extensions_config.json` 是文件形态的真相源，进程靠 mtime 被动 reload；不维护内存副本、不引入消息总线。

下一章会沿着请求走读那条路径继续深入：从 `RunManager` 与 `StreamBridge` 的源码看 LangGraph runtime 是如何被嵌入到 FastAPI 进程里的。
