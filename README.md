<p align="right">
  <strong>简体中文</strong> · <a href="./README_EN.md">English</a> · <a href="https://www.wisdomprime.com/">岳峙亭渊 Blog</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Fang — AI Product Engineer & Deterministic Agent Systems" src="./assets/hero-light.svg" width="100%" />
</picture>

对外经济贸易大学（UIBE '27）· 确定性代码锁定硬约束与算账，模型处理模糊理解与解释，拒绝黑盒抢跑。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Three-layer agent control architecture: Probabilistic -> Governance Gate -> Deterministic" src="./assets/architecture-light.svg" width="100%" />
</picture>

## 代表项目

| 项目与入口 | 架构与解决的问题 | 已验证证据 |
| :--- | :--- | :--- |
| **AgentMesh Lab**<br>[Demo](https://f22363712-dotcom.github.io/agentmesh-lab/) / [Repo](https://github.com/f22363712-dotcom/agentmesh-lab) | Open Agentic Web 0.3 跨站 DAG 编排、审计与轨迹差分台；默认拒绝人工授权与 SSRF/密钥护栏（TS / React 19） | 主站 **27/27 PASS**、伴生节点 **22/22 PASS**；零密钥演示、BYOK 与 ZIP 导出 |
| **Compass v2**<br>[Org Repo](https://github.com/get-compass/compass) | 本地优先、零依赖 AI 编程跨会话决策账本；由 v1.7.1（8-tool MCP + 脑图）演进至 v2（SQLite WAL/FTS5） | `dependencies = []`（Apache-2.0），中文全文检索，不污染目标 `git status` |
| **FBD Skill**<br>[Repo](https://github.com/f22363712-dotcom/fbd-skill) | Router → Executor 双层技能集（20+）与跨端工程宪章；含 **computer-use-lite** Windows 桌面 MCP/CLI | 规则 **< 4 KB** 跨端复用；**UIA 树 + WinRT OCR** 双引擎定位 |
| **Lucid / Focus**<br>清醒一下<br>[Portal](https://f22363712-dotcom.github.io/lucid-beta-portal/) / [Case](https://github.com/f22363712-dotcom/focus-attention-agent-showcase) | 端侧 Android 注意力 Agent，拒绝暴力锁机；「前置微意图契约 + 3 分钟体面退场」与离线降级 | **Honor X50 真机验证**（53 测试）；门户与案例公开（源码私有） |
| **Easy Course Picker**<br>惠选<br>[Demo](https://easy-course-picker-yida.pages.dev/) / [Org](https://github.com/easy-course-picker/.github) | 高校选课规划 Agent（UIBE 团队），解耦 LLM 意图理解与学分、先修及逐周冲突硬约束 | **~25s** 校验 **255** 组合出 3 套课表；换课重核 **~14s**（源码私有） |

## 开源贡献

- [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)（6.4k+ stars · Google Antigravity MCP 加速器）— **2 Merged PRs**：CLI 误用提示（[PR #123](https://github.com/INK-Q/agy-fast/pull/123)）、`swarm-brief` 子代理零开销接入生成器（[PR #170](https://github.com/INK-Q/agy-fast/pull/170)）。
- [Xhhemoing/gemini-app-mcp](https://github.com/Xhhemoing/gemini-app-mcp)（Gemini Web App 零标签页 MCP Server）— **2 Open PRs（审查中）**：Node Keep-Alive TCP 流式上传支持 100 MiB 附件与 100× 提速（[PR #2](https://github.com/Xhhemoing/gemini-app-mcp/pull/2)）、WS 断连续活与 SW 重启云端恢复（[PR #3](https://github.com/Xhhemoing/gemini-app-mcp/pull/3)）。

## 私有研发与生产流水线

- **OriginLedger（溯源账）**（私有研发 · 提审中）— 面向跨境贸易原产地核查与现金流压测的非对话式 4 节点画布：以 `SHA-256` 冻结规则包与 **< 1ms 确定性现金流引擎**隔离算账幻觉，实测 **20/20 live `pass^3`**（同底模裸模型基线 1/20）。
- **AI 漫剧工作室** — 自动化 FFmpeg 多频段 -15 LUFS 影院混音、0.25s 拼图声画质检扫描器与多平台封面/文案打包流水线。
- **Token Meter** — 本地 Antigravity MCP App 侧边栏插件，零额外 Token 实时追踪单轮消耗、缓存命中率与配额水位。
- **Obsidian 情报与数字书斋** — 基于 Windmill / Python / Obsidian REST API 的每日科技与地缘情报抓取与 `#decision` ICE 分诊流，方法论与复盘沉淀于 **[岳峙亭渊 | 数字书斋](https://www.wisdomprime.com/)**。

## 背景与联系

- **教育**：对外经济贸易大学（UIBE，2023–2027，北京）· 国际政治（经济外交）
- **实习**：**LangAlpha**（10 款金融 Agent 评测、失效模式分类与人工兜底） · **奇绩创坛 MiraclePlus**（校友社区运营与嘉宾/创始人自动化调研流） · **清研智库**（全球政策与地缘情报、Python/RPA 自动化）
- **联系**：[wisdomprime.com](https://www.wisdomprime.com/) · [15329695992@163.com](mailto:15329695992@163.com) · [GitHub](https://github.com/f22363712-dotcom)
