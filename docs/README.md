# RL Sentinel documentation · 文档导航

[English project home](../README.md) · [中文项目首页](../README.zh-CN.md)

[Current status / 当前状态](CURRENT_STATUS.md) · [Agent guidelines / 协作规范](../AGENTS.md)

Start with the task you need to complete. Historical records remain separate from current usage instructions.
按你的目标选择入口；历史记录与当前使用说明分开维护。

| Goal / 目标 | Document / 文档 |
| --- | --- |
| Run an experiment / 跑通实验 | [Getting started](GETTING_STARTED.md) · [中文使用指南](GETTING_STARTED.zh-CN.md) |
| Run quantitative research / 做量化研究 | [Research system / 研究系统](RESEARCH_SYSTEM.md) |
| Watch live training with the watchdog / 用守护层看在线训练 | [Watchdog integrations](WATCHDOG_INTEGRATIONS.md) |
| Understand event and replay semantics / 理解事件与回放 | [v0.2 protocol, API and migration / 协议、API 与迁移](RELIABILITY_V2.md) |
| Inspect measured evidence / 核查实测证据 | [October 6, 2026 validation / 2026-10-06 验收记录](VALIDATION_V2_2026-10-06.md) · [Observed matrix, 2026-10-19 / 2026-10-19 observed 矩阵](MATRIX_2026-10-19.md) |
| Read the strict implementation / 阅读严格新核心 | [Source](../rl_risk_replay/) · [Tests](../tests_v2/) |
| Reproduce older analyses / 复核历史分析 | [Historical validation](portfolio-validation.md) · [Archive index](../ARCHIVE.md)（`archive/v1` 分支） |

## Current identity / 当前命名

The repository and display name are **RL-Sentinel / RL Sentinel**. The Python module `rl_risk_replay`, installed command `rl-risk`, distribution metadata and historical filenames remain unchanged for compatibility. A historical URL in a frozen validation record belongs to that record; current navigation uses the renamed repository.

仓库名与展示名为 **RL-Sentinel / RL Sentinel**。Python 模块 `rl_risk_replay`、安装后的命令 `rl-risk`、包元信息与历史文件名保持兼容，不随品牌更名批量替换。冻结验收记录中的旧 URL 属于历史证据；当前导航使用新仓库地址。

## Reading results / 阅读结果

Read the data origin, checkpoint and decision coverage together. A `controlled` experiment remains blocked from operational effectiveness claims. An integrity check does not certify a producer, and a passing core type gate does not clear historical type debt.

阅读结果时同时查看数据来源、检查点与决策覆盖率。`controlled` 受控实验不能被视为生产有效性证明；完整性校验不是来源认证，新核心类型检查通过也不等于历史类型债务清零。

## Source and evidence map / 源码与证据

[Strict replay](../rl_risk_replay/README.md) · [Research](../research/README.md) · [Watchdog](../sentinel_agent/README.md) · [Audit](../audit/README.md) · [Contracts](../contracts/README.md) · [Deployment](../deploy/README.md) · [Scripts](../scripts/README.md).

[Historical visual assets](assets/README.md) are preserved. The current homepage uses native Markdown rather than decorative images. The social cover source does not imply a changed GitHub social-preview setting.
