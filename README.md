# DeerFlow 工程实践指南

> 从一个 Super Agent Harness 看 AI 应用的工程演进
>
> 一本面向 AI Infra 工程师的开源技术书，基于 [DeerFlow 2.0](https://github.com/bytedance/deer-flow)（`main` 分支）撰写。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## 这本书写给谁

希望从一个**生产级 LLM Agent 框架**中获得最佳实践与工程启示的：

- AI Infra 工程师
- LLM 应用开发者
- Agent 框架设计者
- 想把自己的 LLM demo 走向产品的工程师

## 这本书不讲什么

- 不是 LangChain / LangGraph 入门
- 不是 prompt 教程
- 不是“大模型综述”

本书聚焦**工程取舍**与**可复用模式**——为什么这样设计、不这样会怎样、可以从中学到什么。

## 目录

完整目录见 [SUMMARY.md](./SUMMARY.md)。

| 部分 | 章节 |
|------|------|
| 0 | [前言](./chapters/00-preface.md) |
| I 全局 | [1. DeerFlow 全景](./chapters/01-overview.md) · [2. 系统拓扑](./chapters/02-system-topology.md) |
| II Agent 内核 | [3. 三层 SDK](./chapters/03-three-layer-sdk.md) · [4. 中间件链](./chapters/04-middleware-chain.md) · [5. ThreadState 与 Prompt](./chapters/05-thread-state-and-prompt.md) |
| III 工具与执行 | [6. 工具体系](./chapters/06-tool-system.md) · [7. Sandbox](./chapters/07-sandbox.md) · [8. Subagents](./chapters/08-subagents.md) |
| IV 可扩展性 | [9. Skill 系统](./chapters/09-skills.md) |
| V 模型层 | [10. Model Factory](./chapters/10-model-layer.md) |
| VI 上下文 | [11. Summarization / Memory / Loop](./chapters/11-context-management.md) |
| VII 运行时 | [12. Run / Streaming / Checkpointer](./chapters/12-runtime.md) |
| VIII 安全 | [13. 认证 / Guardrails / Sandbox 边界](./chapters/13-security.md) |
| IX 集成 | [14. IM Channels / Embedded / MCP](./chapters/14-channels-and-integrations.md) |
| X 前端 | [15. Next.js Workspace](./chapters/15-frontend.md) |
| XI 工程实践 | [16. 配置 / 可观测性 / 测试 / 部署](./chapters/16-engineering-practice.md) · [17. 设计哲学](./chapters/17-philosophy.md) |

## 阅读方式

- **顺序读**：按 Part 顺序读最完整，能看到 agent 如何从一个 LangGraph factory 长成多入口、多租户、可观测的生产服务
- **跳读**：每章独立成篇，可以按你当前的工程问题切入（如做 SDK 看第 3 章、做 sandbox 看第 7 章、做流式看第 12 章）

## 关于源码引用

每章都把论点锚定到 DeerFlow 源码的具体路径与行号（格式：`path/to/file.py:行号`）。建议在阅读时同时打开 [DeerFlow 仓库](https://github.com/bytedance/deer-flow) 对照查看。

本书基于 DeerFlow `main` 分支（最近 commit `08ee7ade`）撰写。

## 致谢

感谢 ByteDance DeerFlow 团队把这样一个组织良好、文档充足、设计精致的 AI Agent harness 开源出来——这是工程师最好的活体教材。

## 许可

本书以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布。你可以自由分享、改编、商用，只需署名。

DeerFlow 项目本身在 [MIT 许可](https://github.com/bytedance/deer-flow/blob/main/LICENSE) 下发布；本书引用其源码片段属于评论/教育目的的合理使用。

## 贡献

发现错误、想补充内容、有不同理解，欢迎提 Issue 或 PR。

---

*本书由 Claude Code 协助研究与撰写。*
