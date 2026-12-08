---
title: "00｜Agent Harness 的演进历史与本次课程计划"
series: Agent Harness Lab
chapter: "00"
date: 2026-12-05
tags:
  - Agent-Harness-Lab
  - AI-Agent
  - Harness-Engineering
---

> 1. Agent Harness 从哪来、经历了哪几代演进，为什么在模型飞速变强的今天依然是刚需？
> 2. Agent Harness Lab 这套开源课程怎么拆、拆什么、用什么实验方法？

- 过去一年，基座模型迭代得极快，几乎每隔几周就有更强的新模型刷新榜单。
- 社区里也反复出现一种质疑：“模型本身越来越强，外围的 Agent 脚手架（Harness）是不是很快就会被模型吃掉？”

- 本课程的出发点则是：

> **好的 Harness 依然是刚需——尤其是在真正落地垂域应用场景的时候。**
> 如果做个工程类比，**Harness 之于 AI 应用，相当于传统软件架构里的「后端」**；
> 但不同于传统后端的是，**当前模型的训练与能力上限本身也高度依赖 Harness 的表现**。

- 理解 Harness，不应只是少数框架作者的事，而是每一个 **AI 应用开发工程师** 与 **AI 算法工程师** 的必经之路。
- 我想做一个系统的 blog 来梳理 Harness 的技术特点，通过了解高质量的 Harness 来指导我们研发自己的 Harness。

---

## 一、从 Prompt 到 Harness Engineering：四代演进史

### 1. 为什么叫「Harness」，而不只叫「框架」？

![图 1-1：Agent = Model + Harness 核心定义](./assets/00/01-agent-equals-model-plus-harness.svg)

行业经过几轮试错后，逐渐收敛出一个简洁的共识：

**`Agent = Model + Harness`**

- **Model（模型）**是一台极强、但**无状态、非确定性**的推理引擎：给它这一帧的上下文，它输出下一段思考、文本，或者一个“我想调用某个工具”的意图。它本身没有持久记忆、不能直接操作磁盘与终端、不会自我限流，也无法独立证明自己的修改真正通过了验收。
- **Harness** 原意是套在马匹身上的“挽具”，在工程领域常指“线束”或“测试台架”。在 Agent 系统里，它指**包裹在模型外围的确定性工程系统**——负责把一次次无状态的模型推理，编织成有状态、有边界、能观察环境、能纠错、可验收、可恢复的持续闭环。

早期的“Agent 框架”往往强调替开发者封装掉调用链和抽象类；

而今天谈 **Harness**，重点不再是“胶水封装”，而是**对模型可见的观测分布、动作空间、执行隔离与反馈回路做系统工程设计**，这是 Agentic 的基础。

### 2. 四代范式演进（2022 → 2026）

![图 1-2：从 Prompt 到 Harness Engineering 的四代范式演进](./assets/00/02-four-eras-timeline.svg)

把过去四年的实践拉成一条时间线，可以清楚看到：**每一次范式切换，都是基座模型能力上了一个台阶后，瓶颈转移到了外围工程系统。**

| 阶段 | 时间 | 代表实践与里程碑 | 核心关注点 | 撞上的工程瓶颈 |
| --- | --- | --- | --- | --- |
| **第一代：Prompt & Chain** | 2022–2023 | ReAct、AutoGPT、早期 LangChain | 用提示词技巧和硬编码链条把多步任务串起来 | 工具调用不稳定、输出格式易碎，一步出错全盘崩溃 |
| **第二代：Workflow & Context Engineering** | 2024 | 稳定 Function Calling、强代码/推理模型普及、Anthropic 区分 *Workflow* 与 *Agent* | 不再只调单句 Prompt，转向控制“每轮上下文窗口里放什么” | 编排图越来越复杂，但面对开放式长任务仍缺乏自主纠错能力 |
| **第三代：原生终端与长运行 Harness** | 2025 | Claude Code、Codex CLI 等走出对话框接管终端；MCP 推动工具接入标准化；Anthropic 发布 *Effective Harnesses for Long-Running Agents* | 让模型在真实工作区里自主循环执行，用持久化工件与交接机制跨越上下文窗口 | 长轨迹上下文退化、跨会话失忆（shift-change problem）、大日志撑爆窗口、模型自信“假完成” |
| **第四代：Harness Engineering 正式成型与架构分化** | 2026 | OpenAI 发布 *Harness Engineering* 与 *Codex as a Platform*；社区将 Harness Engineering 确立为独立工程实践；开源生态分化出多条清晰架构路线 | 工程师核心职责从“替模型写死逻辑”转向**设计环境、约束边界、验证回路与多端运行时** | 模块堆砌带来延迟、成本与耦合失控，缺乏定量归因手段 |

目前呢，开源社区在 Harness 架构上已经分化出三条非常清晰、极具研究价值的代表路线：

- **极简内核派（以 Pi 为代表）**：把核心循环压缩到极致——极简系统提示词、4 个核心内置工具（`read` / `bash` / `edit` / `write`）与干净的生命周期钩子，把 Plan、复杂记忆、多 Agent 等高阶能力全部踢出核心、交给扩展。
- **万物皆插件派（以 DeepSeek Harness / DSH 为代表）**：基于 Cordis 插件运行时，把循环、模型适配器、工具、结果溢出裁剪（`spill`）、上下文压缩（`compaction`）、循环守卫（`guard`）全部拆成按能力边界（Capability Seam）解耦的可插拔模块。
- **生产级多端运行时派（以 Codex 为代表）**：用 Rust 构建常驻执行内核，通过 App Server（JSON-RPC over stdio）的 `Thread / Turn / Item` 原语统一驱动 CLI、IDE 与桌面端，把 OS 级沙箱、权限审批与中断恢复做成一等公民。

### 3. 为什么好的 Harness 依然是刚需？

![图 1-3：AI 应用开发与 AI 算法训练双重视角](./assets/00/03-dual-perspective-backend-and-rl.svg)

- **对 AI 应用开发工程师：Harness 是垂域落地的「后端」**
  做过真实业务的同学就会发现，把一个通用模型放进真实的研发、运维、数据或垂直业务流程里，模型分数无法决定系统能不能上线、敢不敢放权的，更需要关注的是工具粒度是否贴合业务、长输出怎么裁剪、危险动作怎么拦截、任务中断后能不能续跑、以及什么时候该让人工介入。

- **对 AI 算法工程师：Harness 同样决定了模型的训练表现**
  这是 Harness 和传统 Web 后端最本质的差别。今天在 Agentic RL、轨迹采样与合成数据闭环中，**模型在训练时看到的观测分布、可选的动作空间以及环境的验证奖励信号，本质上都是由 Harness 塑造的**。换一套 Harness，同一个基座模型在相同任务上的行为轨迹和上限可以发生剧烈变化。

---

## 二、Harness：边界、六大维度与模块价值地图

- 为了在后续拆解 Pi、DSH、Codex 时始终站在同一坐标系里，我们先建立全书通用的拆解模式。
- 在视频分享中，细节怪之秋招必学系列我们就拆解过 Claude Code 和 Hermes ，当时也是使用这六个维度的方法，目前看来仍然适用。

### 1. Model vs Harness：一次 4 轮任务里各自在干什么？

![图 2-1：Model vs Harness 四轮修 Bug 教学示意轨迹](./assets/00/04-four-turn-trace-split.svg)

下面是一段**教学示意轨迹**（*注：仅用于建立职责边界直觉；正式实验版将在 `tasks/T0` 实跑后替换为脱敏真实轨迹*），任务是“修复 `src/parser.ts` 空行崩溃问题并确保单测通过”：

| 轮次 | 任务推进过程 | **Model 的职责（语义决策）** | **Harness 的职责（工程控制）** |
| --- | --- | --- | --- |
| **Turn 1** | 接收任务、探索代码 | 判断先读哪个文件，发出 `read("src/parser.ts")` | 组装系统提示词、注入工具 Schema 与 `cwd`、统一不同模型协议、执行工具并捕获异常 |
| **Turn 2** | 跑单测吐出 3,500 行日志 | 从报错堆栈里推断根因 | **输出裁剪/溢出保护**（如 Pi `truncateTail` 的 2000 行 / 50KB 双限，或 DSH 的 `spill` 策略），避免噪声撑爆窗口 |
| **Turn 3** | 修改代码撞到输出截断或参数错位 | 根据报错重新生成正确修改 | **参数校验 + 截断防御**（如 Pi 遇到 `stopReason === "length"` 直接拒执行残缺 Tool Call 并回注错误提示） |
| **Turn 4** | 模型准备宣布“已完成” | 输出总结：“问题已修复。” | **停止判定与验证闭环**：判断此刻直接结束（可能触发**假完成**），还是触发内部检查回注失败结果，并守住步数/Token/超时预算 |

### 2. 全书统一的观察框架：六问拆解法 × 六个工程层

![图 2-2：六问拆解法与六个工程层统一解剖坐标系](./assets/00/05-six-dimensions-loop.svg)

拆解任何 Agent（无论是 Pi、DSH 还是 Codex），都可以从同一个最小闭环出发：

```text
Goal → Observe → Decide → Act → Feedback → Update / Stop
```

顺着这个闭环，我们先用**六问拆解法**定位问题，再展开成**六个工程层（Agent Architecture）**——它们不是割裂的模块，而是同一个闭环的不同位置：

| 六问 | 第一性原理位置 | 对应的六个工程层 | 核心工程关注点 |
| --- | --- | --- | --- |
| **1. 它的目标是什么？** | `Goal` | **1. Goal / Task Layer** | 如何把一句用户请求变成可执行任务（用户输入、长任务、todo/plan、任务拆分、队列与完成条件） |
| **2. 它能看见什么？** | `Observe` | **2. Perception / Context Layer** | **Context Engineering**：每一轮模型到底看见了什么、以什么优先级看见（Prompt、`AGENTS.md`、检索、工具返回、上下文压缩与 Token 预算） |
| **3. 它怎么决定下一步？** | `Decide` | **3. Decision / Runtime Layer** | **Loop Engineering**：设计「行动 - 观察 - 修正 - 完成」循环（Agent Loop 形态、planner/router、subagent、失败恢复、中断续跑与停止条件） |
| **4. 它能做什么？** | `Act` | **4. Action / Tool Layer** | **Tool Engineering**：把外部能力封装成模型可理解、可调用、可审计的动作接口（文件读写、Shell、Browser、MCP、Tool Schema 与结果格式化） |
| **5. 它如何知道做得对不对？** | `Feedback` | **5. Feedback / Verification Layer** | 它怎么知道自己不是只是在自信地胡说（Tests、Lint、Typecheck、Build、Diff、人工审批与外部评测；让失败成为下一轮推理的输入） |
| **6. 它如何记住并保持可控？** | `Update / Stop` | **6. State / Memory / Policy Layer** | 如何记住进展并在边界内行动（Session/Task 状态、记忆、权限模型、沙箱、密钥保护与审计日志） |

> 特别区分第 6 层的两类信息：**规则 = 必须遵守的硬约束**（如 `AGENTS.md` 与安全策略）；**记忆 = 有助于召回的历史经验**（如跨任务偏好与项目经验）。成熟 Agent 不会把所有东西都塞进记忆。

### 3. 10 大模块价值地图

![图 2-3：10 大模块价值地图（v1 核心打样 × 二期索引）](./assets/00/06-module-value-map.svg)

很多项目失败不是因为模块太少，而是因为**在没有看到对应失败信号前就盲目堆砌模块**。下面是全书覆盖的 10 个模块专题地图：

| 所属工程层 | 模块专题 | 解决什么失败模式？ | 盲目引入的典型代价（反例） | 本课程排期 |
| --- | --- | --- | --- | --- |
| 3. Decision / Runtime Layer | **Agent Loop 与 Runtime** | 单轮无法推进、异常中断、无限循环 | 状态机过重、排查困难 | 第一篇内核 + 二期 |
| 4. Action / Tool Layer | **工具设计与反馈闭环** | 工具误用、报错死循环、长日志淹没上下文 | 工具过多稀释注意力、Schema 占满窗口 | **v1 核心打样（2.1）** |
| 2. Perception / Context Layer | **上下文工程（选择/裁剪/压缩）** | 长任务 Token 爆炸、早期硬约束遗忘 | 压缩丢掉关键细节、额外摘要拉高延迟 | **v1 核心打样（2.2）** |
| 5. Feedback / Verification Layer | **验证与修复闭环** | 模型自信“假完成”、修 A 坏 B | 校验过严导致无效重试、Token 翻倍 | **v1 核心打样（2.3）** |
| 1. Goal / Task Layer | **计划与任务状态** | 多步长任务偏航、漏做子项 | 简单任务白耗 2–3 轮、计划过时反成误导 | 二期索引（2.4） |
| 2. Perception / Context Layer | **Skills 与可复用指令** | 垂直领域 SOP 缺失、反复解释 | 误加载无关 Skill、过时规则污染上下文 | 二期索引（2.4） |
| 6. State / Memory / Policy Layer | **会话、记忆与恢复** | 中断重跑、跨任务重复踩坑 | 错误记忆传播（把历史幻觉当真）、检索噪声 | 案例篇 + 二期 |
| 6. State / Memory / Policy Layer | **权限、沙箱与人工介入** | 越界改删文件、执行危险命令 | 频繁审批打断节奏、模型在受阻后乱绕行 | 案例篇 + 二期 |
| 3. Decision / Runtime Layer | **子 Agent 与并行协作** | 单上下文装不下大规模探索、串行慢 | 汇总丢失细节、总消耗激增、协调冲突 | 二期索引（2.4） |
| 5. Feedback / Verification Layer | **轨迹与评测体系** | 改动后说不清到底变好还是变差 | 评测失真、小样本噪声误导工程决策 | 贯穿全书 + 二期 |

### 4. 贯穿本课程的两条工程铁律

![图 2-4：贯穿本课程的两条工程铁律](./assets/00/07-two-iron-laws.svg)

1. **先见失败信号，再加模块**：不要因为“大厂框架里有 Plan / Memory / Multi-Agent”就照搬；先跑通最小闭环，定位真实失败归因，再按需引入。
2. **内部验证 ≠ 外部独立验收**：Harness 内部可以加自检与修复钩子，但实验成败必须统一由**同一套外部确定性验收脚本**判定，绝不让系统“既当运动员又当裁判”。

---

## 三、本次课程的完整计划与研究方法

### 1. 研究对象与已锁定版本

![图 3-1：三大研究对象与已锁定版本总览](./assets/00/08-three-projects-lock.svg)

本教程所有源码证据卡（文件路径、符号与调用链）均严格锚定在以下锁定版本，避免上游快速迭代导致文档与代码脱节（完整清单与拉取脚本见仓库 `UPSTREAM_LOCK.md` 与 `upstream.lock.json`）：

| 研究对象 | 锁定 Tag / Commit | 许可证 | 语言 | 在课程中的核心角色 |
| --- | --- | --- | --- | --- |
| **[Pi](https://github.com/earendil-works/pi)** | `v1.6.1` (`ef4a1cfc`) | MIT | TypeScript | **第一篇（基础篇）**：拆解最小闭环、4 个核心工具与核心/扩展边界 |
| **[DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness)** | `dsh-v0.2.2-rc.5` (`9c2670d3`) | MIT | TypeScript | **第二篇（模块篇）**：拆解 Cordis 插件架构与 `spill` / `context` / `compaction` / `guard` 等核心模块 |
| **[OpenAI Codex](https://github.com/openai/codex)** | `rust-v0.172.0` (`3d86e43b`) | Apache-2.0 | Rust | **第三篇（案例篇）**：追踪 App Server 多端协议、端到端修复、OS 沙箱与中断恢复 |

> 说明：Codex 案例篇聚焦公开开源 Harness 及其集成边界，不将单个版本的源码结论自动推广至所有托管产品形态；阅读策略采用“先看端到端轨迹与协议报文，再精准定位关键 Rust 模块”，不要求读者编写 Rust。

### 2. 全书主线与排期

![图 3-2：2026 年 12 月三周拆解时间线](./assets/00/09-december-timeline.jpg)

全书采用**顶层锚定 + 篇内/章内自上而下**的结构：先用本篇立起全景地图，再按 `Pi → DSH → Codex → 自主构建` 逐层推进；每一章内部都坚持“真实任务与失败现象 → 机制与源码证据 → 动手实验 → 收益、代价与适用边界”。

2026 年最后一个月，课程按 3 周节奏推进并同步更新到 GitHub 仓库：

- **Week 1（12.08 – 12.15）｜第 0 篇全景 + 第一篇：通过 Pi 吃透最小闭环**
  - 完成本篇导论，建立历史脉络、六问六个工程层与模块价值地图。
  - 拆解 Pi `v1.6.1` 核心源码（`packages/agent`、`packages/coding-agent`、`packages/ai`），输出调用链证据卡与最小闭环图。
  - 零框架手写 300 行 TypeScript 教学版 `mini-harness v0`，并单设 `1.5` 节讲透**统一模型适配层与开源模型（DeepSeek / GLM 等）适配实战要点**（如 `reasoning_content` 多轮透传、Tool Call 容错与停机信号差异）。
- **Week 2（12.16 – 12.23）｜第二篇：通过 DSH 剖析插件架构与核心模块实验**
  - `2.0` 精简拆解 DSH 与 Cordis 插件运行时，理清能力 seam 与生命周期钩子。
  - 聚焦首批 **3 个高信噪比打样模块**完成源码剖析、单变量对照实验与《模块价值卡》：
    - `2.1` 工具设计与反馈闭环（对应 DSH `fs` / `shell` / `spill` / `mcp`）
    - `2.2` 上下文工程：选择、裁剪与压缩（对应 DSH `context` / `compaction`）
    - `2.3` 验证与修复：终结“假完成”（对应 DSH `core` / `guard` / `deliverables`）
  - `2.4` 给出其余 7 个模块的精炼价值索引，为二期预留标准章节位。
- **Week 3（12.24 – 12.31）｜第三篇（Codex）+ 第四篇（自主构建）年终收官**
  - 第三篇：拆解 Codex 三层架构与 App Server（JSON-RPC over stdio）的 `Thread / Turn / Item` 原语，跑通端到端缺陷修复追踪，剖析 OS 级沙箱审批与中断恢复切片，并完成 Pi × DSH × Codex 跨篇对照。
  - 第四篇：围绕具体任务演练“任务定义与外部验收 → 最小闭环基线 → 失败归因分类 → 逐层加模块重跑评测 → 保留有效项、砍掉负优化”，交付生产化最后 20% 清单（JSONL 轨迹日志、预算熔断、超时取消、跨模型回归）与 **Harness 选型决策树**，完成 v1 收官。

### 3. 本课程的实验纪律：源码证据 × 双轨对照

![图 3-3：源码证据与双轨对照实验流程](./assets/00/10-dual-track-experiments.svg)

为了让每一条结论经得起算法与工程双重推敲，本课程采用以下实验设计：

- **统一 TypeScript 技术栈**：`harness/` 教学实现、实验运行器与外部验收脚本统一采用 `pnpm` workspace + TypeScript，与 Pi、DSH 同构，避免读者折腾双语言环境。
- **双轨实验分工**：
  - **DSH 负责工业级插件架构剖析 + 粗粒度插件开关/替换观察**；
  - **教学 `mini-harness` 负责干净的单变量消融实验（Ablation）**，避免真实框架里的隐性耦合污染结论。两类结果严格分开标注。
- **模型策略**：整体架构与代码保持**模型中立**（通过统一 `ModelClient` 接口适配主流闭源与开源模型）；首版公开实验主力采用 **DeepSeek、GLM 等开源模型**作为复现基线，让读者花极低成本就能亲自复现实验。
- **反作弊与透明原则**：每次运行重置工作区；同一任务重复运行并报告波动与失败案例；除通过率外，同步记录耗时、输入/输出 Token、工具调用次数、人工介入与停止原因；不提前预判实验收益，如实公开脱敏轨迹与负优化反例。

### 4. 不同读者的阅读路线与上手准备

![图 3-4：三类读者分流阅读路径与本地环境速查](./assets/00/11-reader-paths-setup.svg)

- **AI 算法工程师**：重点关注每章的“观测分布 / 动作空间 / 反馈信号”分析、`1.5` 开源模型适配实务，以及第二篇的单变量消融结果与失败归因。
- **AI 应用 / 后端开发工程师**：直接沿“源码证据卡 → 调用链 → 插件与运行时边界”阅读，重点看 `2.0` Cordis 解耦、第三篇 Codex App Server 与沙箱，以及第四篇选型清单。
- **准备从 0 到 1 开发 Agent 的同学**：按顺序精读即可；第一篇已附带 Tool Calling 协议前置说明，跟着 `1.4` 亲手写完 300 行 `mini-harness v0` 就能跑通第一条完整轨迹。

**本地环境准备：**

- **开源仓库**：`https://github.com/beyondaprilzjl-lab/agent-harness-lab`
- **基础运行时**：Node.js `>= 22.19.0`、`pnpm`（仅运行教学 `mini-harness` 与 Pi；如需在本地从源码运行 DSH `dsh-v0.2.2-rc.5`，则需 Node.js `>= 24.9.0`）
- **模型接口**：复制 `.env.example` 为 `.env`，填入任意 OpenAI 兼容协议的 Base URL、API Key 与 Model ID（如 DeepSeek、GLM 或其他主流模型）。

---

## 下一篇预告

下一篇我们将正式进入 **第一篇：基础篇（以 Pi `v1.6.1` 为对象）**——先把所有花哨外挂剥干净，跑通第一条真实任务轨迹，顺着源码看清 6 个文件如何撑起一个克制而精妙的 Agent Loop，并动手写出属于我们自己的 300 行零框架 `mini-harness v0`。
