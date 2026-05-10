# DeerFlow 工程实践指南

> **副标题**：从一个 Super Agent Harness 看 AI 应用的工程演进
>
> **目标读者**：希望从一个生产级 LLM Agent 框架中获得最佳实践与工程启示的工程师、架构师、AI Infra 开发者
>
> **基于版本**：DeerFlow 2.0 (`main` 分支)
>
> **本书不讲什么**：不是 LangChain / LangGraph 入门；不是 prompt 教程；不是“大模型综述”。本书聚焦于「工程取舍」与「可复用模式」。

---

## 目录

### 第 0 部分　开篇

- [前言：为什么读这本书](./chapters/00-preface.md)

### 第 I 部分　全局视野

- [第 1 章　DeerFlow 全景：从 Deep Research 到 Super Agent Harness](./chapters/01-overview.md)
- [第 2 章　系统拓扑与组件边界：Nginx + LangGraph + Gateway + Next.js](./chapters/02-system-topology.md)

### 第 II 部分　Agent 内核

- [第 3 章　三层 SDK：DeerFlowClient / make_lead_agent / create_deerflow_agent](./chapters/03-three-layer-sdk.md)
- [第 4 章　Middleware 链：18 个中间件的执行流与设计学](./chapters/04-middleware-chain.md)
- [第 5 章　ThreadState 与 Prompt 工程：Prefix Cache 友好的动态上下文](./chapters/05-thread-state-and-prompt.md)

### 第 III 部分　工具与执行环境

- [第 6 章　工具体系：Built-in / Configured / MCP 三轨整合与 Tool Search](./chapters/06-tool-system.md)
- [第 7 章　Sandbox 抽象与文件操作工具：Local vs AioSandbox](./chapters/07-sandbox.md)
- [第 8 章　Subagent 执行引擎：隔离事件循环与 Task 工具](./chapters/08-subagents.md)

### 第 IV 部分　Skills 与可扩展性

- [第 9 章　Skill 系统：SKILL.md 协议、安装、tool policy](./chapters/09-skills.md)

### 第 V 部分　模型层

- [第 10 章　Model Factory、反射加载与 CLI-backed Provider](./chapters/10-model-layer.md)

### 第 VI 部分　上下文管理

- [第 11 章　Summarization、长期记忆与 Loop Detection](./chapters/11-context-management.md)

### 第 VII 部分　运行时基础设施

- [第 12 章　Run 生命周期、流式输出双路径与 Checkpointer](./chapters/12-runtime.md)

### 第 VIII 部分　安全与治理

- [第 13 章　认证、Guardrails 与 Sandbox 安全边界](./chapters/13-security.md)

### 第 IX 部分　多入口与集成

- [第 14 章　IM Channels、Embedded Python Client 与 MCP 集成](./chapters/14-channels-and-integrations.md)

### 第 X 部分　前端

- [第 15 章　Next.js Workspace 与 SSE 消费](./chapters/15-frontend.md)

### 第 XI 部分　工程实践

- [第 16 章　配置、可观测性、测试与部署](./chapters/16-engineering-practice.md)
- [第 17 章　设计哲学与工程取舍录](./chapters/17-philosophy.md)

---

## 章节关键字索引

| 章节 | 关键技术点 |
|------|------|
| 1 | 从 v1 到 v2 的范式跃迁、harness 概念、核心特性 |
| 2 | Nginx 反代、langgraph.json、进程边界 |
| 3 | 三层 API 演进、纯参数 SDK、harness 边界合规 |
| 4 | wrap_tool_call、before/after 时序、ClarificationMiddleware 必须最后 |
| 5 | system-reminder HumanMessage、frozen-snapshot、prefix cache |
| 6 | get_available_tools、deferred tool、Tool Search、MCP 集成 |
| 7 | Sandbox / Provider 抽象、虚拟路径映射、文件锁 |
| 8 | SubagentResult 状态机、独立事件循环、backend polling |
| 9 | SKILL.md frontmatter、缓存预热、tool_policy、zip 安全 |
| 10 | LangChain 字符串反射、CLI 凭证多源加载、prompt caching |
| 11 | trigger 多策略、skill rescue、TF-IDF 路线图、Loop Detection |
| 12 | RunManager、StreamBridge、values/messages/custom、Last-Event-ID |
| 13 | JWT + CSRF Double Submit、Guardrail Provider、host bash gate |
| 14 | Feishu/Slack/Telegram、message_bus、DeerFlowClient sync API |
| 15 | useStream、core/api、消息合并、Token usage |
| 16 | config_version 升级、Alembic、200+ 测试、Docker provisioner |
| 17 | DRY 不是教条、为何不合并双流式路径、RFC 演进 |
