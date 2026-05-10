# 第 15 章 Next.js Workspace 与 SSE 消费

> 后端再优雅，用户也只看到一个浏览器窗口。本章把 DeerFlow 的前端工程拆开看：一个基于 Next.js 16 / React 19 / TanStack Query 的 Workspace 应用，怎样接住后端 LangGraph SSE 流、把 messages-tuple chunk 拼成消息气泡、在内嵌 artifacts 的同时维护乐观更新。和后端章节相比，这里的核心事实是——后端的 SSE 协议越稳定，前端消费层就越简单，简单到一个 `useStream` hook 就够了。

## 15.1 技术栈速览

DeerFlow 前端的 stack 在 `frontend/package.json` 里能一眼看到：Next.js 16（App Router + Turbopack）、React 19、TypeScript 5.8、Tailwind v4、shadcn/ui、TanStack Query 5、`@langchain/langgraph-sdk` 1.5、Vercel AI SDK Elements、Vitest 4 / Playwright 1。

这些选型不是凑齐"现代"，每个都对应一个具体问题：

- **Next.js 16 App Router**：需要 Server Components 在 SSR 阶段读 cookie 做认证（见 `frontend/src/app/workspace/layout.tsx:15`），同时给 `/workspace/chats/[thread_id]` 这种动态路由一个干净的文件结构。Turbopack 让 dev 启动快到毫秒级——前端 dogfood 频率高的项目，HMR 体验比构建产物体积更重要。
- **React 19**：用了它的 `use()` 和并发渲染 API，但前端最关键的依赖是 `@langchain/langgraph-sdk/react` 提供的 `useStream` hook，这个 hook 内部用 React 19 的能力把 SSE 流塞进 React state。
- **TanStack Query**：所有 REST 状态（threads 列表、token usage、runs 历史）都走 query cache，配合 `invalidateQueries` 在 SSE finish 后做 selective refresh（`frontend/src/core/threads/hooks.ts:309`）。
- **Tailwind v4 + shadcn/ui**：UI primitive 从 Radix UI 派生、用 `cn()` 拼接 class。`components/ui/` 是注册表自动生成的，`components/workspace/` 才是业务组件——这个分层让换主题不用碰业务代码。
- **`@langchain/langgraph-sdk`**：直接消费 LangGraph Server 的协议（runs / threads / messages-tuple），省得自己写 SSE 解析器和 Last-Event-ID 重连。
- **Nextra 4**：把文档站塞进 `app/[lang]/docs/[[...mdxPath]]`，和主应用共享同一个 Next.js 进程。

整个栈的设计取舍是"消费层尽量薄"——业务复杂度都让后端 LangGraph + Gateway 扛，前端只负责把 SSE 流渲染成消息流、把用户输入推回去。

## 15.2 目录结构：app / components / core 三分

打开 `frontend/src/`，三个一级目录分得很清楚：

```
src/
├── app/         # Next.js App Router 路由文件
│   ├── workspace/                         # 主应用
│   │   ├── layout.tsx                     # 认证 + Sidebar
│   │   ├── workspace-content.tsx          # QueryClient + CommandPalette
│   │   └── chats/[thread_id]/page.tsx     # 单 thread 视图
│   ├── [lang]/docs/[[...mdxPath]]/        # Nextra 文档站
│   ├── (auth)/                            # /login /setup
│   └── api/                               # Next.js API routes（少量）
├── components/  # React 组件
│   ├── ui/                # shadcn 自动生成（ESLint 忽略）
│   ├── ai-elements/       # Vercel AI SDK Elements（自动生成）
│   ├── workspace/         # 业务组件
│   └── landing/           # 落地页
└── core/        # 业务/数据/API
    ├── api/               # LangGraph Client + fetch wrapper
    ├── threads/           # 线程 hooks 和类型
    ├── messages/          # 消息分组、token usage
    ├── artifacts/         # 制品 URL/loader
    ├── auth/              # 认证状态
    ├── i18n/              # 国际化 (en/zh)
    ├── settings/          # localStorage 偏好
    ├── models/            # 模型列表 hooks
    └── ...
```

这个分层的取舍很明确：**`app/` 只放路由、`components/` 只放视图、`core/` 放所有"换 UI 也不用动"的逻辑**。`frontend/CLAUDE.md` 把规则写得直白——Server Components by default，`"use client"` 只在交互组件里加；Thread hooks 是主要 API 接口；LangGraph client 用 singleton。

最值得抄的一点是 `ui/` 和 `ai-elements/` 被显式标注为 ESLint ignored、auto-generated——这两个目录是从 shadcn / MagicUI / React Bits / Vercel AI SDK Elements 注册表拉下来的，不允许人工编辑。这意味着升级"组件库"是 `npx shadcn add` 而不是手动 merge，业务组件和 UI primitive 永远不耦合。

## 15.3 API client 层：CSRF 和 Gateway 契约

后端 Gateway 在 `frontend/next.config.js:24-71` 通过 `rewrites()` 暴露给前端——所有 `/api/*` 路径在没有显式 `NEXT_PUBLIC_BACKEND_BASE_URL` 时走 Next.js dev server 反代到 `http://127.0.0.1:8001`。这层 rewrite 让前端代码永远写 `/api/threads/...`，部署时不用关心 Gateway 实际跑在哪个 host。

API 调用走两条路：

1. **REST 端点**：`fetch as fetchWithAuth`，定义在 `frontend/src/core/api/fetcher.ts:56`。
2. **LangGraph SDK**：`getAPIClient()`，定义在 `frontend/src/core/api/api-client.ts:62`。

两条路都要解决同一个问题——CSRF。Gateway 用 Double Submit Cookie：登录时下发 `csrf_token` cookie（非 HttpOnly，前端能读），所有状态变更请求（POST/PUT/DELETE/PATCH）必须把这个 token 放到 `X-CSRF-Token` header 里，Gateway 比较 cookie 和 header 一致才放行。

`fetcher.ts` 的实现把这个契约浓缩成一个 wrapper：

```typescript
// frontend/src/core/api/fetcher.ts:56
export async function fetch(input, init?) {
  let headers = init?.headers;
  if (isStateChangingMethod(init?.method ?? "GET")) {
    const token = readCsrfCookie();
    if (token) {
      const merged = new Headers(headers);
      if (!merged.has("X-CSRF-Token")) merged.set("X-CSRF-Token", token);
      headers = merged;
    }
  }
  const res = await globalThis.fetch(url, { ...init, headers, credentials: "include" });
  if (res.status === 401) {
    window.location.href = buildLoginUrl(window.location.pathname);
    throw new Error("Unauthorized");
  }
  return res;
}
```

两个固定动作：`credentials: "include"` 让 HttpOnly 的 `access_token` cookie 跟着请求走；GET/HEAD/OPTIONS 不注 CSRF（这正好镜像 Gateway 的 `should_check_csrf`）。401 直接重定向到 `/login` 是个朴素但够用的策略——单页应用很少遇到 401，遇到了基本就是 cookie 过期了，强制重新登录比 silent refresh 简单。

LangGraph SDK 这边走的是 `onRequest` hook（`frontend/src/core/api/api-client.ts:21`）：

```typescript
function injectCsrfHeader(_url, init) {
  if (!isStateChangingMethod(init.method ?? "GET")) return init;
  const token = readCsrfCookie();
  if (!token) return init;
  const headers = new Headers(init.headers);
  if (!headers.has("X-CSRF-Token")) headers.set("X-CSRF-Token", token);
  return { ...init, headers };
}
```

注释里有一句很关键："读 cookie per-request 而不是构造时塞 defaultHeaders，这样登录/登出/改密的 cookie 轮换才能透明处理"——这是把契约设计在数据流而不是状态里。两条路径共用 `readCsrfCookie()` 和 `STATE_CHANGING_METHODS`，确保不会出现 SDK 走某条路径忘了注 CSRF 的情况。

`api-client.ts` 还做了一件有意思的事：用 `getAPIClient()` 缓存了两个 client（default 和 mock），在 `client.runs.stream` / `client.runs.joinStream` 上 monkey-patch 了一层 `sanitizeRunStreamOptions`（见 15.4）。

## 15.4 stream-mode.ts：SSE 消费核心

DeerFlow 没有自己解析 SSE——直接用 `@langchain/langgraph-sdk/react` 的 `useStream` hook。这个 hook 内部干了三件事：

1. 调 `client.runs.stream(threadId, assistantId, payload)` 拿一个 ReadableStream。
2. 解析 SSE event（`event: messages-tuple` / `event: updates` / `event: custom` 等），按 mode 分发回调。
3. 网络断了用 `Last-Event-ID` 自动重连——这个能力是 LangGraph Server 端配合的：每个 SSE event 都带递增 id，重连时 server 从 id 之后续传。

`useStream` 的 mode 列表是 LangGraph 协议级的——`values` / `messages-tuple` / `updates` / `events` / `custom` / `tasks` / `checkpoints` 等。问题是：如果调用方写错了一个 mode，SDK 会向 server 发一个 server 不认的 mode，server 直接 400。

`frontend/src/core/api/stream-mode.ts:1-11` 定义了一个白名单，`sanitizeRunStreamOptions` 在请求出去之前过滤掉不支持的 mode：

```typescript
const SUPPORTED_RUN_STREAM_MODES = new Set([
  "values", "messages", "messages-tuple", "updates",
  "events", "debug", "tasks", "checkpoints", "custom",
] as const);

export function sanitizeRunStreamOptions<T>(options: T): T {
  // ...过滤 streamMode，对 dropped 的 mode 在 console.warn 一次
}
```

这层 sanitize 看起来是过度设计，但读 git 历史能看到它的来由：LangGraph SDK 升级会引入新 mode 名字，前端 vendoring 的 SDK 版本和 server 版本一旦错开，最容易发生的事就是一个看似合法的 mode 字符串发过去 server 不认。把白名单写在前端这一侧、用 monkey-patch 把所有 stream/joinStream 调用都包上，等于给前后端协议加了一道版本兼容层。`warnedUnsupportedStreamModes` 用 Set 去重，保证同一个错的 mode 名字只 warn 一次，不会刷爆 console。

### SSE 消息生命周期序列图

后端发的 SSE event 怎么从 wire 到 React state，整条链路串起来是这样：

```
[后端 Gateway / LangGraph Server]
   │
   │  SSE: event: messages-tuple
   │       data: { id: "abc", type: "ai", content: "你好" }
   │       id: 42
   │
   ▼
[浏览器 fetch ReadableStream]
   │
   │  byte chunk → SSE parser
   │
   ▼
[LangGraph SDK Client]
   │
   │  分发到 streamMode 对应的 callback
   │  - messages-tuple → 内部消息合并器
   │  - updates        → onUpdateEvent
   │  - custom         → onCustomEvent
   │  - events         → onLangChainEvent
   │
   ▼
[useStream hook]
   │
   │  按 message_id 把同一条消息的多个 chunk 合并
   │  thread.messages: Message[]
   │  thread.isLoading: boolean
   │
   ▼
[useThreadStream]                 ◀── frontend/src/core/threads/hooks.ts:125
   │
   │  - mergeMessages(history, thread.messages, optimistic)
   │  - 处理 SummarizationMiddleware.before_model 事件
   │  - 处理 task_running / llm_retry custom event
   │
   ▼
[MessageList / MessageGroup]
   │
   │  getMessageGroups(messages) → 分桶成 human / processing / assistant / ...
   │
   ▼
[用户屏幕]
```

这条路径里前端真正的工作就是从 `useStream` 之后那两步——`mergeMessages` 把历史和实时流拼起来，`getMessageGroups` 把扁平的 `Message[]` 折成可视化分组。前面的 SSE 解析、Last-Event-ID 重连、message-tuple chunk 合并，全是 SDK 内置的。

## 15.5 threads / messages：hooks 层与乐观更新

`useThreadStream` 是整个前端最核心的 hook，定义在 `frontend/src/core/threads/hooks.ts:125`，调用方是 chat 页面的根组件。它做的事：

1. **包装 `useStream`**（`hooks.ts:186`）：传 `assistantId: "lead_agent"`、`reconnectOnMount: true`、`fetchStateHistory: { limit: 1 }`。
2. **历史拉取**：通过 `useThreadHistory(onStreamThreadId)` 走 REST `GET /api/threads/{id}/runs/{run_id}/messages`（`hooks.ts:633`），按 run 倒序分页。
3. **乐观消息**：`sendMessage` 在 `thread.submit` 之前先 `setOptimisticMessages([humanMsg, ...uploadingFilesMsg])`（`hooks.ts:418-437`），让用户输入立即显示。
4. **消息合并**：`mergeMessages(history, thread.messages, optimistic)` 用 message id / tool_call_id 做去重（`hooks.ts:48-83`）。
5. **TanStack Query invalidation**：`onFinish` 里 `invalidateQueries({ queryKey: ["threads", "search"] })` 触发 sidebar 刷新（`hooks.ts:309`）；token usage 在 stream 结束后单独 invalidate（`hooks.ts:311-313`）。

乐观更新的细节里藏了几个坑作者已经踩过了：

- **何时清掉乐观消息？** 不能等 `thread.messages.length` 变了就清——`messages-tuple` event 的 AI chunk 可能比 `values` event 里的 human input 先到。`hooks.ts:368-378` 的处理是：如果 optimistic 里有 human 消息，必须等 `humanMessageCount > prevHumanMsgCountRef.current` 才清；如果只是上传中的占位 AI 消息，立即清。
- **send 防重入**：`sendInFlightRef` 在 `sendMessage` 入口判断、finally 里 reset（`hooks.ts:387-571`）。一个 promise 没 settle 之前再点发送会被吞掉。
- **跨 thread 切换时的状态泄漏**：`useEffect(..., [threadId])` 在 `hooks.ts:339-345` 主动 reset `startedRef` / `sendInFlightRef` / `pendingUsageBaselineMessageIdsRef` / `prevHumanMsgCountRef`——切到另一个 chat 时不重置，这些 ref 会继承上一个 thread 的状态，把当前 thread 的乐观消息提前清掉。

`mergeMessages` 的去重逻辑值得多看一眼。历史消息（来自 `useThreadHistory`）和实时消息（来自 `useStream`）会有重叠——刚发的消息在两边都存在。它的算法是从历史末尾倒着扫，遇到第一个不在 thread 集合里的消息就停（`hooks.ts:62-76`）：

```typescript
let cutoff = historyMessages.length;
for (let i = historyMessages.length - 1; i >= 0; i--) {
  const msg = historyMessages[i];
  if ((msg?.id && threadMessageIds.has(msg.id)) ||
      ("tool_call_id" in msg && threadMessageIds.has(msg.tool_call_id))) {
    cutoff = i;
  } else {
    break;
  }
}
return [...historyMessages.slice(0, cutoff), ...threadMessages, ...optimisticMessages];
```

这个"重叠是连续后缀"的假设来自后端协议——`messages-tuple` 总是按时间序发，历史 API 也按时间序返回。算法 O(n) 但 break 后通常很快返回。

`onUpdateEvent`（`hooks.ts:210-265`）里还做了一件特别的事：当后端发 `SummarizationMiddleware.before_model` event 时，前端把"被压缩掉的消息"从 thread.messages 移到 history，因为下一轮 `useStream` 里的 `thread.messages` 不会再包含它们。这是前后端 summarization 协议的最后一步——后端压缩、前端把旧消息搬到历史侧让 UI 能继续渲染（参考第 11 章 summarization）。

## 15.6 Workspace UI：sidebar / input / 消息流

Workspace 的 layout 结构很简单（`frontend/src/app/workspace/workspace-content.tsx`）：

```tsx
<QueryClientProvider>
  <SidebarProvider defaultOpen={initialSidebarOpen}>
    <WorkspaceSidebar />
    <SidebarInset>{children}</SidebarInset>
  </SidebarProvider>
  <CommandPalette />
  <Toaster />
</QueryClientProvider>
```

`SidebarProvider` 的 `defaultOpen` 来自 `cookies().get("sidebar_state")`——sidebar 折叠状态用 cookie 持久化，让 SSR 第一帧就渲染对的状态，避免 hydration 闪烁。`Toaster` 用 sonner，全局错误（fetch 401 重定向、stream onError）都打到 top-center toast。

#### Input Box

`frontend/src/components/workspace/input-box.tsx` 是个 770+ 行的"重型组件"——本来想把它拆开，但拆完会引入很多 prop drilling，最后保留单文件。它干的事：

- 接 `@/components/ai-elements/prompt-input` 的多模态 input（textarea + 附件 + 命令菜单）。
- **多附件上传**：`PromptInputAttachments` 收文件，在 `useThreadStream.sendMessage` 内部走 `uploadFiles(threadId, files)` 上传，再把 `uploaded` 状态的文件元数据塞进 `additional_kwargs.files`（见 15.5）。
- **Mode 切换**：flash / thinking / pro / ultra 四档，`handleModeSelect`（`input-box.tsx:227-243`）对应不同的 `reasoning_effort` 和 `is_plan_mode` / `subagent_enabled` context（参考 hooks.ts:548-559）。
- **Followups**：每次 stream 结束、新 AI 消息到达，调 `POST /api/threads/{id}/suggestions` 拿后续问题建议，渲染为可点击的 Suggestion chips（`input-box.tsx:371-442`）。
- **IME / 多行 / 提交快捷键**：交给 `PromptInput` 组件处理。中文输入法 compose 中按 Enter 不应当触发 submit——这层逻辑在 `ai-elements/prompt-input` 内部，业务侧不用管。

#### 消息流

`components/workspace/messages/message-list.tsx` 渲染 `useThreadStream` 返回的 `thread.messages`。渲染前先调 `getMessageGroups(messages)` 把扁平消息分桶（`frontend/src/core/messages/utils.ts:29-125`）：

- `human` → 一个 group。
- `ai` 带 reasoning 或 tool_calls → 累积成 `assistant:processing` group（同一轮里多条 thinking/tool 调用合并显示）。
- `ai` 带 content 且无 tool_calls → 单独 `assistant` group。
- `ai` 带 `present_files` tool call → `assistant:present-files` group（artifact 卡片）。
- `ai` 带 `task` tool call（subagent）→ `assistant:subagent` group。
- `tool` 消息 → 追加到上一个 open group；如果是 `ask_clarification`，再额外开一个 `assistant:clarification` group 突出显示。

这个分组逻辑是前端"消息合并与去重"的核心：SSE messages-tuple 流出来是一个一个的 chunk，message id 相同的会被 SDK 合并成一条 `Message`；多条独立 Message 又被前端按"一轮 assistant 处理过程"折成一个 group。最终用户看到的"AI 在思考、调了 read_file、又调了 write_file、最后输出答案"这个视觉单元，是 SDK + `getMessageGroups` 两层合并的产物。

`getAssistantTurnUsageMessages`（`utils.ts:136-168`）扫一遍 group，把每一轮 assistant turn 的 token usage 挂到 turn 末尾的 group——这给"per-turn token usage"视图（见下文）提供数据。

#### Streaming Indicator

`frontend/src/components/workspace/streaming-indicator.tsx` 是三个跳动的圆点。极简组件，但承担一个隐含约定：UI 显示 streaming 与否的唯一信号源是 `thread.isLoading`。React 19 的 transition 不是这里——`useStream` 内部维护 `isLoading` flag，stream 一开始 true、`onFinish` / `onError` 后 false，组件订阅它就够。

#### Token Usage Indicator

`frontend/src/components/workspace/token-usage-indicator.tsx` 是 header 角落的那个 coin 按钮。数据源是 `selectHeaderTokenUsage`（`utils.ts:54-62`），优先级：`backendUsage` > 从 `messages` 里聚合的 `response_metadata.usage_metadata`。

为什么要 backend usage 优先？早期版本只从前端消息聚合，结果发现两个问题：（1）summarization 把老消息搬走了，前端只能看到当前 window 的 token；（2）失败重试的 LLM call 计了费但没体现在最终消息里。所以最近一次重构（`fix: use backend thread token usage for header total`，commit 41741608）把后端 `/api/threads/{id}/token-usage` 端点设为权威源，前端聚合只在 streaming 中或后端不可达时作为 fallback。

## 15.7 artifacts 渲染

后端把 agent 生成的文件落到 `outputs/{thread_id}/`。前端通过两条路径访问：

1. **直接引用**：消息里出现 `present_files` tool call，args 带 `filepaths`，前端按 path 渲染卡片（`utils.ts:331-344`）。
2. **URL 拉取**：`urlOfArtifact({ filepath, threadId })` 拼出 `${BACKEND}/api/threads/${threadId}/artifacts${filepath}`（`frontend/src/core/artifacts/utils.ts:4-19`），`<img>` / `<iframe>` / `fetch` 直接消费。

`loadArtifactContent`（`frontend/src/core/artifacts/loader.ts:7-24`）针对 `.skill` 目录加了一个特殊处理——如果路径以 `.skill` 结尾，自动追加 `/SKILL.md`，因为 skill 是目录形式存的。这个细节让前端展示 skill 时不需要知道目录结构。

不同类型 artifact 的内嵌渲染分别走：

- 代码文件 → `@uiw/react-codemirror` + `@codemirror/lang-*`。
- Markdown → `streamdown`（streaming-friendly markdown 渲染）+ remark-gfm + remark-math + rehype-katex。
- 图片 / PDF → `<img>` 或 `<iframe src=...>`。
- 流程图 → `@xyflow/react`。

这里不展开每种 viewer，原则是一致的：**artifact 元数据从消息里来、内容从 artifact URL 拉**。元数据快、内容慢，渲染时分两阶段，先骨架屏再填内容。

## 15.8 i18n 与文档站

DeerFlow 把文档站和主应用塞在同一个 Next.js 项目里，文档走 `app/[lang]/docs/[[...mdxPath]]/page.tsx`（4 行 catch-all 路由）：

```typescript
export const generateStaticParams = generateStaticParamsFor("mdxPath");
const Wrapper = getMDXComponents().wrapper;

export default async function Page(props) {
  const params = await props.params;
  const { default: MDXContent, toc, metadata, sourceCode } = await importPage(params.mdxPath, params.lang);
  return <Wrapper toc={toc} metadata={metadata} sourceCode={sourceCode}><MDXContent {...props} params={params} /></Wrapper>;
}
```

MDX 内容放在 `frontend/src/content/{en,zh}/`，Nextra 的 `importPage` 在构建时按路径拼出 page object。`mdx-components.ts` 极简——只 re-export `nextra-theme-docs` 默认组件。

这种"文档站和应用在一个 monorepo 里"的结构有两个好处：（1）改 API 时同时改文档，PR 一起 review；（2）共享 Tailwind 主题、共享认证 cookie。代价是构建时 docs 静态生成的页面会膨胀 build 时间——`next.config.js` 用 `withNextra(config)` 包了一层就是这个意思。

i18n 走 `next.config.js:19` 的 `i18n: { locales: ["en", "zh"], defaultLocale: "en" }`——但这是 docs 的 i18n。主应用的 i18n 走 `frontend/src/core/i18n/`，用 cookie 存 locale，hooks 是 `useI18n()`。两套 i18n 并存是因为 docs 用 Nextra 的路径前缀方案（`/zh/docs/...`），主应用要全局动态切换。

## 15.9 认证流：HttpOnly cookie + CSRF Token

登录、登出、setup 走 `app/(auth)/login/` 和 `app/(auth)/setup/`。流程：

1. 用户提交 `/api/v1/auth/login`，Gateway 校验后种两个 cookie：
   - `access_token`：HttpOnly，前端 JS 读不到。
   - `csrf_token`：可读，前端 JS 在 state-changing 请求时取出来塞到 `X-CSRF-Token` header。
2. 之后所有请求 `credentials: "include"` 自动带 `access_token`，CSRF header 由 `fetcher.ts` / `api-client.ts` 注入。
3. Server Component 在 `workspace/layout.tsx` 调 `getServerSideUser()` 验证当前 cookie，分支处理：`authenticated` / `needs_setup` / `unauthenticated` / `gateway_unavailable` / `config_error`。

`gateway_unavailable` 分支特别值得抄——后端冷启动时不直接报错，渲染一个"服务暂时不可用，请稍候"页面带 Retry 按钮（`workspace/layout.tsx:30-54`）。这把"backend 抖动"转成"前端可见但可恢复的状态"，比白屏 500 友好得多。

`AuthProvider` 把 `initialUser` 作为 React Context 传下去，子组件 `useAuth()` 拿当前用户。这是把认证状态注入到 React tree 的标准做法——SSR 拿一次、CSR 复用，不再每个组件都去 `/me` 拉一遍。

## 15.10 快捷键与命令面板

`frontend/src/hooks/use-global-shortcuts.ts` 是个 50 行的 hook，注册 `keydown` listener 在 window 上：

```typescript
function handleKeyDown(event: KeyboardEvent) {
  const meta = event.metaKey || event.ctrlKey;
  for (const shortcut of shortcuts) {
    if (event.key.toLowerCase() === shortcut.key.toLowerCase() &&
        meta === shortcut.meta && (shortcut.shift ?? false) === event.shiftKey) {
      // Cmd+K 在 input 里也响应（标准 command palette 行为）
      if (shortcut.key !== "k") {
        const target = event.target as HTMLElement;
        if (target.tagName === "INPUT" || target.tagName === "TEXTAREA" || target.isContentEditable) continue;
      }
      event.preventDefault();
      shortcut.action();
      return;
    }
  }
}
```

`CommandPalette`（`frontend/src/components/workspace/command-palette.tsx`）注册四个快捷键：`⌘K` 打开面板、`⌘⇧N` 新对话、`⌘,` 设置、`⌘/` 帮助。Cmd+K 即使在 textarea 里也响应——这是 Linear / Notion 等工具的约定俗成。其他快捷键在 input focus 时跳过，避免和打字冲突。

命令面板的实现用 `cmdk` 库（package.json:60），shadcn `<CommandDialog>` 是 Radix Dialog + cmdk 的组合，自带键盘导航和模糊搜索。

## 15.11 工程启示：协议薄、消费层就薄

读完整个 frontend，最大的启示是：**后端 SSE 协议越稳定、契约越清楚，前端消费层就越薄**。

DeerFlow 后端走 LangGraph 的标准协议——`runs/stream` 端点 + `messages-tuple` event + Last-Event-ID 重连。这套协议本身就是为流式 agent 设计的：消息按 message_id 合并、tool call / tool message 通过 tool_call_id 关联、custom event 走 `custom` mode、agent 内部 update 走 `updates` mode。前端只要直接用 LangGraph SDK 的 `useStream`，整个 SSE 解析层就是 zero LOC。

如果后端不走标准协议、自己定义 SSE event 格式，前端立刻就要写一个 SSE parser、自己处理 message id 合并、自己实现 Last-Event-ID 重连——以我个人的观察，自己写至少要 500 行代码、还很难做对。

`core/` 和 `components/` 的分层是另一条线索。所有"消费 SSE / 管 React state / 调 REST"的代码都在 `core/`，组件只读 hook / 渲染 JSX。这意味着：

- 把 shadcn 换成另一个组件库，`core/` 不动。
- 给主应用做一个 mobile WebView 版本，`core/` 不动。
- 单测：`tests/unit/core/` 只测纯逻辑，不需要 React testing library。

`frontend/CLAUDE.md` 把这条规则写成 onboarding 文档的一部分——新人来不用读源码，看一眼就知道哪些目录是业务、哪些是 UI、哪些是不能编辑的生成文件。这种"在 README 级别的强约束"是中型前端项目能维持秩序的关键。

最后一个不显眼但关键的设计：`stream-mode.ts` 的白名单。这是给前后端协议加版本兼容层的范式——不在每个调用点判断，而是在 SDK client 上做 monkey patch，让所有 stream 调用经过同一个过滤器。前端跟后端协议小幅 drift 不再是 P0 故障，而是 console 里一个 warning。

到这里，整个 DeerFlow 前端工程的轮廓清楚了：Next.js App Router 撑路由，LangGraph SDK 撑协议，TanStack Query 撑 REST 状态，hooks 层撑业务逻辑，组件层撑视图。每一层都做自己擅长的事，每一层都换得起。**这就是把"消费"做轻的代价和回报**。

下一章我们把视角从前端拉回后端，看 DeerFlow 怎么把这些前端请求路由到 LangGraph、又把 LangGraph 的 SSE 流推回浏览器——也就是 Gateway 层。
