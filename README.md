# Agent Harness Lab（Agent Harness 拆解实验室）

> 面向 Agent 算法与开发工程师，通过代表性 Harness 的源码与对照实验，理解各模块的价值、适用条件和工程代价，并学会围绕任务设计自己的 Harness。

> [!NOTE]
> **当前状态**：项目规划与 v1 章节大纲已定稿（见 [PROJECT_PLAN.md](./PROJECT_PLAN.md)），正在推进源码版本锁定、教学实现与首批章节编写。未运行的实验与未核验的源码细节均不会提前给出结论。

---

## 为什么做这个项目？

很多团队在落地 Agent 时会陷入两个极端：要么把一切归因于模型能力和 Prompt，要么盲目堆砌 Plan、Memory、Multi-Agent 等复杂模块，却说不清每个模块到底带来了多少收益、引入了多少延迟与失败模式。

本教程坚持三条原则：

1. **全书自上而下**：先通过完整任务轨迹建立全景地图，再逐层下钻到源码实现与单变量实验。
2. **源码证据驱动**：所有架构判断均关联到锁定版本的仓库、文件与调用链，严格区分“源码证明”与“行为观察”。
3. **单变量对照验证**：区分跨产品端到端观察与单变量模块消融，保留有效模块，如实展示无收益或负优化反例。

---

## 研究对象与全书主线

| 篇章 | 主要研究对象 | 核心目标 | 目录 |
| --- | --- | --- | --- |
| **第 0 篇：全景导览** | 端到端轨迹 + 模块地图 | 看清模型决策与 Harness 工程职责边界，建立六大观察维度 | [`docs/00-overview/`](./docs/00-overview/) |
| **第一篇：基础篇** | [Pi](https://github.com/earendil-works/pi) | 剥离到最简闭环，追踪源码并手写 300 行 TS `mini-harness v0` 与跨模型适配层 | [`docs/01-foundations/`](./docs/01-foundations/) |
| **第二篇：模块篇** | [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) | 拆解 Cordis 插件架构，通过双轨实验评估核心模块的收益与代价 | [`docs/02-modules/`](./docs/02-modules/) |
| **第三篇：案例篇** | [Codex](https://developers.openai.com/blog/codex-as-a-platform) | 追踪生产级多端运行时（App Server）、沙箱审批与中断恢复 | [`docs/03-cases/`](./docs/03-cases/) |
| **第四篇：构建篇** | 自研定制 Harness | 从具体任务与外部验收出发，按失败归因逐步引入并筛选模块 | [`docs/04-build-your-own/`](./docs/04-build-your-own/) |

> **首版重点打样模块（3 个）**：① 工具设计与反馈闭环、② 上下文工程（选择/裁剪/压缩）、③ 验证与修复。其余模块在价值地图中保留索引，二期逐章展开。

---

## 仓库结构

```text
agent-harness-lab/
├── README.md                    # 项目总览与快速开始
├── PROJECT_PLAN.md              # 完整项目规划、实验纪律与 v1 章节大纲
├── package.json                 # pnpm workspace 根配置（Node 22+）
├── pnpm-workspace.yaml          # workspace 声明
├── tsconfig.base.json           # 统一 TypeScript 基础配置
├── .env.example                 # 模型接口环境变量模板
├── docs/
│   ├── 00-overview/             # 第 0 篇：全景导览与模块价值地图
│   ├── 01-foundations/          # 第一篇：以 Pi 拆解最小闭环与模型适配
│   ├── 02-modules/              # 第二篇：以 DSH 拆解模块机制与实验
│   ├── 03-cases/                # 第三篇：以 Codex 追踪完整任务与执行边界
│   └── 04-build-your-own/       # 第四篇：从任务出发构建定制 Harness
├── harness/                     # 教学用极简 TS 实现（mini-harness）与可切换模块
├── experiments/                 # 实验配置、运行脚本与指标汇总
├── tasks/                       # 自包含微型诊断任务集与外部验收脚本
└── results/                     # 脱敏运行轨迹（JSONL）、原始指标与分析报告
```

---

## 环境与模型准备

- **运行时**：Node.js `>= 22.19.0`、`pnpm`（仅运行教学 `mini-harness` 与 Pi；如需本地从源码运行 DSH `dsh-v0.2.2-rc.5` 则需 Node.js `>= 24.9.0`）
- **上游版本锁定**：Pi `v1.6.1`（MIT）、DSH `dsh-v0.2.2-rc.5`（MIT）、Codex `rust-v0.172.0`（Apache-2.0），详见 [UPSTREAM_LOCK.md](./UPSTREAM_LOCK.md) 与 [upstream.lock.json](./upstream.lock.json)
- **语言栈**：统一 TypeScript（与 Pi、DSH 同构；Codex 案例篇仅需阅读 Rust 源码，无需本地编写 Rust）
- **模型兼容**：架构保持模型中立，支持任意 OpenAI 兼容协议模型（DeepSeek、GLM、OpenAI、Anthropic 等）；首版公开实验主力以 **DeepSeek / GLM 等开源模型** 为复现基线。

```bash
cp .env.example .env
# 按需填入你的模型 Base URL、API Key 与 Model ID
```

---

## 规划与进展

完整的定位、六大观察维度、v1 章节清单与实验证据标准，请阅读 [PROJECT_PLAN.md](./PROJECT_PLAN.md)。
