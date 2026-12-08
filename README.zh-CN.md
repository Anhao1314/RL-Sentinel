<div align="center">

# RL Sentinel

**Evidence-Driven RL Training Reliability**

Observe · Replay · Verify

研究训练在某一时点真正可见的信息，以及这些信息能够支持什么决策。

[English](README.md) · [快速开始](#quick-start) · [训练守护](#training-platform-watchdog) · [实验与证据](#evidence) · [文档导航](docs/README.md)

</div>

---

## 🎯 研究目标

训练面板回答发生了什么，RL Sentinel 研究当时能够知道什么，以及训练数据是否仍在更新。

原有预测结果与自动早停目标已退役，而非达成。严格回放核心保持冻结；v0.4 守护层仅观察训练。详见 [研究决定](docs/adr/0001-from-prediction-to-evidence.md)、[重启判据](RESTART.md) 和 [当前状态](docs/CURRENT_STATUS.md)。

<a id="what-it-does"></a>
<a id="architecture"></a>
## 🧠 系统架构

```text
Training loop (Go2W / SB3 / Lightning / generic)
          ↓
Producer SDK → schema-v2 events (event_time + available_at)
          ├─ Strict replay → as-of decisions → hashed evidence
          ├─ Research → dataset → factors → cohort backtest
          └─ Watchdog → staleness / lineage → console / alerts
```

| 模块 | 职责 |
| --- | --- |
| [严格回放核心](rl_risk_replay/README.md) | 标准库事件校验、时点回放、建议与证据包 |
| [研究层](research/README.md) | 版本化 Parquet / DuckDB 数据、30/50/70% 检查点的 24 个因子、队列回测 |
| [训练守护层](sentinel_agent/README.md) | 数据源静默、去重、重放恢复、续跑谱系与操作台 |
| [审计](audit/README.md) · [契约](contracts/README.md) | 主张复算、时间隔离、规则 ID、依赖与归档校验 |

标签仅用于评分，不进入因子。缺少可用时间的历史数据不进入操作门槛。核心与守护层仅使用标准库；研究层与框架适配器有独立依赖。

<a id="quick-start"></a>
## 🚀 快速开始

Python 3.12+。受控演示无需 GPU、API key 或第三方运行时依赖。

<!-- sentinel:quickstart -->
```bash
git clone https://github.com/Anhao1314/RL-Sentinel.git
cd RL-Sentinel
python -m rl_risk_replay experiment --out artifacts/sentinel-demo
python -m rl_risk_replay verify --bundle artifacts/sentinel-demo
```
<!-- /sentinel:quickstart -->

打开 `artifacts/sentinel-demo/report.html`。输出目录必须为新目录，不能覆盖证据。保留已有 Python 包名及命令标识。

<a id="training-platform-watchdog"></a>
<a id="live-training"></a>
## 🛡️ 训练守护

最后一个指标健康，不代表训练进程仍在运行。守护层独立测量 producer 的墙钟静默时间，提供 Prometheus 指标、本地操作台与显式配置的可选通知。不会停止或调整训练。

```bash
python -m sentinel_agent selftest --out artifacts/watchdog-selftest
```

虚拟时钟自测覆盖静默告警及续跑谱系，不代表生产挂死检测已调优。[框架接入](docs/WATCHDOG_INTEGRATIONS.md) · [部署](deploy/README.md) · [历史界面](docs/assets/README.md)。

<a id="research-system"></a>
## 📊 量化研究

版本化数据 → checkpoint 因子 → as-of 队列回测 → 报告。数据版本由内容确定，缺失显示 N/A 而非零。至少 5 条通过及 10 条失败的 observed run 是样本充分性门槛，不是效果证明。

两套冻结策略分别为 `rules-v2/strict-replay@1` 与 `rules-v2/cohort-backtest@1`，结果不可混用。详见 [研究系统](docs/RESEARCH_SYSTEM.md) 与 [事件协议](docs/RELIABILITY_V2.md)。

<a id="evidence"></a>
## 🔬 实验与证据

受控 Q-learning 实验：6 个种子 × 3 种条件，共 18 次试验。70% 训练预算时：

| 策略 | 识别失败 | 误停成功 | 决策覆盖 |
| --- | ---: | ---: | ---: |
| 始终继续 | 0/12 | 0/6 | 18/18 |
| 始终停止 | 12/12 | 6/6 | 18/18 |
| 严格回放规则 | 6/12 | 0/6 | 17/18 |

规则 ID：`rules-v2/strict-replay@1`。捕获 6 次后期策略重置失败，漏掉全部 6 次禁用学习失败；1 次弃权。Readiness 仍为 blocked，6 次成功试验中零误停不能证明总体安全。

历史 Go2W 队列（2026-10-19）：18 条 observed（6 通过、12 条 zero-S0 受控消融失败）与 48 条 legacy。30% 时 `rules-v2/cohort-backtest@1` 记录 2 次正确停止、1 次误停；50/70% 无停止。该历史统计在 main 中仍为 **unverified**，需要归档及外部数据。[矩阵报告](docs/MATRIX_2026-10-19.md) · [主张登记](CLAIMS.json) · [归档](ARCHIVE.md)。

<a id="repository-map"></a>
## 📂 仓库导航

| 目录 | 职责 |
| --- | --- |
| [rl_risk_replay](rl_risk_replay/README.md) · [contracts](contracts/README.md) | 冻结回放及时间隔离 |
| [sentinel_agent](sentinel_agent/README.md) · [deploy](deploy/README.md) | 训练监控与操作员接入 |
| [research](research/README.md) · [audit](audit/README.md) | 量化研究与主张验证 |
| [tests_v2](tests_v2/README.md) · [tests_agent](tests_agent/README.md) · [tests_research](tests_research/README.md) | 回归与对抗测试 |
| [scripts](scripts/README.md) · [docs](docs/README.md) | 实验复现、协议与历史 |
| [data/manifest.json](data/manifest.json) | 142 份历史产物的哈希锚点 |

<a id="development"></a>
## ⚙️ 工程验证

```bash
python -m pip install -r requirements-core-dev.txt
python -m pip install --no-deps -e .
python -m pytest tests_v2 tests_agent -q
python -m pyright --project pyright-core.json
python -m pyright --project pyright-agent.json
python -m audit claims --verify
python scripts/check_documentation.py
```

研究测试需额外安装研究依赖。[CI](.github/workflows/ci.yml) · [文档验证](.github/workflows/documentation.yml)。

<a id="design-rules"></a>
<a id="scope"></a>
## 🧭 研究边界

不宣称自动早停、真实算力节省、自然失败泛化或生产干预安全。哈希用于完整性检查，不是来源认证。保留冻结协议与失败证据，不改写 Git 历史。历史安全事件见 [SECURITY](SECURITY.md)。

<a id="documentation"></a>
[文档导航](docs/README.md) · [前版详细首页](https://github.com/Anhao1314/RL-Sentinel/blob/3a4cefc2fdf1e2a565ee681e6d5dae7088e041b1/README.zh-CN.md) · [AGENTS](AGENTS.md) · [变更记录](CHANGELOG.md) · [许可](LICENSE)

**Observe before acting. Verify before claiming.**

维护者：[Anhao1314](https://github.com/Anhao1314) 与 [Claude-Anhao](https://github.com/Claude-Anhao)。

<!-- Historical heading aliases -->
<a id="为什么需要它"></a>
<a id="它包含什么"></a>
<a id="架构"></a>
<a id="快速开始"></a>
<a id="研究系统"></a>
<a id="版本化数据集"></a>
<a id="因子面板"></a>
<a id="as-of-回测"></a>
<a id="报告与-live-页面"></a>
<a id="实时训练接入"></a>
<a id="训练平台守护"></a>
<a id="证据"></a>
<a id="受控故障注入v02"></a>
<a id="observed-go2w-matrix2026-10-19"></a>
<a id="设计原则"></a>
<a id="开发与验证"></a>
<a id="仓库地图"></a>
<a id="文档"></a>
<a id="范围与边界"></a>
