# 第一篇：基础篇（以 Pi 为对象）—— 剥离到最简，看清 Agent 最小闭环

> 定位：以 [Pi](https://github.com/earendil-works/pi) 为主要源码研究对象，从真实任务轨迹倒推到底层 Agent Loop，并手写零框架教学版 `mini-harness v0` 与统一模型适配层。

## 规划章节

- `1.1` 先跑起来：一个真实任务在 Pi 里如何从输入走到停止
- `1.2` 源码下钻：追踪 Pi 的核心 Agent Loop
- `1.3` 职责划界与“克制哲学”：哪些该归模型，哪些该归 Harness？
- `1.4` 动手复现：用 300 行 TypeScript 写一个教学用 `mini-harness v0`
- `1.5` 统一模型适配层与开源模型（DeepSeek / GLM）实战要点

> 状态：待锁定 Pi 版本并撰写（大纲见 [PROJECT_PLAN.md](../../PROJECT_PLAN.md)）。
