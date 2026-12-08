# 第二篇：模块篇（以 DeepSeek Harness / DSH 为对象）—— 理解模块机制与价值

> 定位：以 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 剖析工业级插件化架构，并配合 `harness/` 做干净的单变量消融实验，评估核心模块的收益与代价。

## 规划章节

- `2.0` 篇首导览：当最小闭环不够用——拆解 DSH 与 Cordis 插件运行时
- `2.1` 模块一：工具设计与反馈闭环（v1 核心打样）
- `2.2` 模块二：上下文工程——信息选择、裁剪与压缩（v1 核心打样）
- `2.3` 模块三：验证与修复——终结 Agent 的“假完成”（v1 核心打样）
- `2.4` 模块价值地图续篇（其余 7 个专题精炼索引，二期逐章展开）

> 状态：待锁定 DSH 版本并细化实验配置（大纲见 [PROJECT_PLAN.md](../../PROJECT_PLAN.md)）。
