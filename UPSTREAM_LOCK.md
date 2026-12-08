# 上游研究对象版本锁定与源码拆解范围

核验与锁定日期：**2026-11-27**
机读锁文件：[upstream.lock.json](./upstream.lock.json)

本教程所有源码证据卡（文件路径、符号与调用链）均严格锚定在以下三个上游仓库的**锁定 Tag 与 Commit SHA** 上。上游源码不拷贝进本仓库，需要本地查阅时统一拉取至 `.upstream/`（已在 `.gitignore` 中忽略）。

---

## 1. 锁定版本总表

| 项目 | 仓库 | 锁定 Tag | Commit SHA | 发布日期 (UTC) | 许可证 (SPDX) | 语言与运行要求 |
| --- | --- | --- | --- | --- | --- | --- |
| **Pi (`pi-agent`)** | [earendil-works/pi](https://github.com/earendil-works/pi) | `v1.6.1`（`stable`） | `ef4a1cfcca62b77ad3558337ff3e1c7f6beeadfe` | 2026-11-25 | **MIT** | TypeScript；Node `>= 22.19.0` |
| **DeepSeek Harness (DSH)** | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | `dsh-v0.2.2-rc.5` | `9c2670d3bce5275e0d1610272958121af87787bb` | 2026-11-18 | **MIT** | TypeScript；Node `>= 24.9.0`、`pnpm 11.x` |
| **OpenAI Codex** | [openai/codex](https://github.com/openai/codex) | `rust-v0.172.0` | `3d86e43b075adeba2193ec5c22ac92f55afd82e6` | 2026-11-24 | **Apache-2.0** | Rust（`codex-rs/`）；教程仅需阅读源码与采集 CLI/App Server 轨迹 |

> **DSH 版本选择说明**：截至 2026-11-27，DSH 尚无正式 GA 标签。`dsh-v0.2.3-alpha.2`（`master` HEAD，`4b399c39...`）为早期 alpha 且将 Node 要求提高到 `24.22.3 / 26.13.1`；因此锁定更稳定的 RC 版本 **`dsh-v0.2.2-rc.5`**（Node `>= 24.9.0`）。另注：仅运行本仓库教学版 `mini-harness` 只需 Node `>= 22.19`；如需本地从源码运行 DSH 才需 Node `>= 24.9`。
>
> **Codex Tag 说明**：`rust-v0.172.0` 为 annotated tag（tag 对象 SHA `fc3036dba44468096953f0e832f3fecd3adc0228`），解引用后指向提交 `3d86e43b075adeba2193ec5c22ac92f55afd82e6`。所有结论仅限该开源版本及公开集成边界，不自动推广至托管产品形态。

---

## 2. 许可证合规边界

- **Pi（MIT，`Copyright (c) 2026 Earendil Inc.`）** 与 **DSH（MIT，`Copyright (c) 2026 DeepSeek`）**：允许教程引用简短源码片段用于剖析与证据卡标注，并在引用处标明仓库、版本号、路径与版权归属；不整包分发上游代码。
- **Codex（Apache-2.0，`Copyright OpenAI`）**：允许源码剖析、引用与对照，注明 Apache-2.0 许可与来源路径；如涉及任何修改或衍生分发，须保留版权声明与变更说明。

---

## 3. 各项目源码拆解范围（边界划定）

### 3.1 Pi（基础篇：`1.1`–`1.5`）

`v1.6.1` 的 `packages/` 共包含 12 个包（`agent`, `ai`, `chord`, `codemode`, `coding-agent`, `durable`, `env`, `evals`, `mcp`, `schema`, `telemetry`, `tui`）。基础篇严格聚焦最小闭环：

- **核心必拆（3 个）**：
  - `packages/ai` — 统一 LLM API 与多 Provider 适配抽象（对照 `1.5`）
  - `packages/agent` — 核心 Agent Loop、消息流转与工具调度（对照 `1.2`、`1.3`）
  - `packages/coding-agent` — 极简 System Prompt、4 个内置核心工具（`read`/`write`/`edit`/`bash`）、Extension 扩展边界与 print/JSON/RPC 入口（对照 `1.1`–`1.3`）
- **按需查阅**：`packages/schema`、`packages/mcp`
- **显式排除**：`packages/tui`（终端 UI）、`packages/durable` & `packages/chord`（长运行持久化实验基座）、`packages/codemode`、`packages/telemetry`、`packages/evals`、`packages/env`、`apps/*`

### 3.2 DeepSeek Harness / DSH（模块篇：`2.0`–`2.4`）

`dsh-v0.2.2-rc.5` 按能力系列（Capability Seam：Service Definition / Provider / Consumer）将包组织在 `packages/*/*` 下（共 50+ 能力组）。模块篇按章节精准切入：

- **`2.0` 架构与 Cordis 运行时导览**：
  - `vendor/*`（Cordis 运行时依赖）、`packages/core/`（会话、提示词、工具、agent 服务与具体循环 `dsh-agent-loop`）、`packages/preset/`（`cordis.yml` 按会话组装）、`packages/llm/`（模型抽象与提供方；注：含 `llm-pi-ai`，可顺带展示生态复用）
- **`2.1` 模块一：工具设计与反馈闭环**：
  - `packages/fs/`（文件系统 seam 与模型工具）、`packages/shell/`（Bash 执行与工具）、`packages/spill/`（**工具结果溢出与裁剪策略**）、`packages/mcp/`（MCP 外部工具接入边界）
- **`2.2` 模块二：上下文工程**：
  - `packages/context/`（模型可见请求上下文：workspace 指令、时间上下文、引用）、`packages/compaction/`（压缩 Service Definition、基础提供方与命令 Consumer）
- **`2.3` 模块三：验证与修复**：
  - `packages/core/`（停止条件与循环生命周期）、`packages/guard/`（**循环卫生守卫：重复调用提醒与工具执行截止时间控制**）、`packages/deliverables/`（轮次交付物与改动记录）、`packages/test-support/`（回放与测试基础设施）
- **`2.4` 二期模块价值地图索引（首版仅概览）**：
  - `packages/plan/`、`packages/todo/`、`packages/skill/`、`packages/session/`、`packages/session-query/`、`packages/sandbox/`、`packages/interaction/`、`packages/subagent/`、`packages/team/`、`packages/jobs/`
- **显式排除**：`packages/host/`、`packages/client/`（Web GUI）、`packages/browser-use/`、`packages/computer-use/`、`packages/document/`、`packages/experimental/`、`apps/*`、`website/`

### 3.3 OpenAI Codex（案例篇：`3.0`–`3.3`）

`rust-v0.172.0` 的 `codex-rs/` 包含 127 个目录/crate。案例篇按生产级运行时主题做外科手术式阅读：

- **`3.0` 架构与 App Server 协议（v1 必交）**：
  - `codex-rs/app-server`、`codex-rs/app-server-protocol`、`codex-rs/app-server-transport`、`codex-rs/protocol`、`codex-rs/core-api`、`codex-rs/cli`
- **`3.1` 案例一：端到端缺陷修复（v1 必交）**：
  - `codex-rs/core`、`codex-rs/tools`、`codex-rs/apply-patch`、`codex-rs/shell-command`、`codex-rs/context-fragments`、`codex-rs/prompts`、`codex-rs/hooks`、`codex-rs/rollout`
- **`3.2` 案例二：执行边界、沙箱与人工介入**：
  - `codex-rs/sandboxing`、`codex-rs/execpolicy`、`codex-rs/config`、`codex-rs/user-input`（平台后端按需查阅 `linux-sandbox` / `bwrap` / `windows-sandbox-rs`）
- **`3.3` 案例三：任务中断与状态恢复**：
  - `codex-rs/state`、`codex-rs/thread-store`、`codex-rs/rollout`、`codex-rs/message-history`
- **显式排除**：`tui`、`voice-host`、`realtime-webrtc`、`cloud-*`、`chatgpt`、`connectors`、`code-mode*`、`guardian-context`、`otel*`、`v8-poc`

---

## 4. 本地浅克隆复现命令（可选）

如需在本地拉取锁定版本对照阅读（不会进入本仓库 Git 追踪）：

```bash
mkdir -p .upstream

git clone --depth 1 --branch v1.6.1 https://github.com/earendil-works/pi.git .upstream/pi
git clone --depth 1 --branch dsh-v0.2.2-rc.5 https://github.com/deepseek-ai/deepseek-harness.git .upstream/dsh
git clone --depth 1 --branch rust-v0.172.0 https://github.com/openai/codex.git .upstream/codex
```
