<div align="center">

# RL Sentinel

**Evidence-Driven RL Training Reliability**

Observe · Replay · Verify

What was knowable at checkpoint T, and what decision did that evidence justify?

[简体中文](README.zh-CN.md) · [Quick start](#quick-start) · [Watchdog](#training-platform-watchdog) · [Evidence](#evidence) · [Documentation](docs/README.md)

</div>

---

<a id="why-this-exists"></a>
## 🎯 Research

Training dashboards describe what happened. RL Sentinel studies what could have been known **at the time**, and whether training telemetry is still alive.

The original outcome-prediction and automatic early-stopping goal was retired, not achieved. The strict replay core is frozen; the v0.4 watchdog is observation-only. See [research decision](docs/adr/0001-from-prediction-to-evidence.md), [restart criteria](RESTART.md) and [current status](docs/CURRENT_STATUS.md).

<a id="what-it-does"></a>
<a id="architecture"></a>
## 🧠 Architecture

```text
Training loop (Go2W / SB3 / Lightning / generic)
          ↓
Producer SDK → schema-v2 events (event_time + available_at)
          ├─ Strict replay → as-of decisions → hashed evidence
          ├─ Research → dataset → factors → cohort backtest
          └─ Watchdog → staleness / lineage → console / alerts
```

| Layer | Responsibility |
| --- | --- |
| [Strict core](rl_risk_replay/README.md) | Standard-library event validation, chronological replay, recommendations and evidence bundles |
| [Research](research/README.md) | Versioned Parquet / DuckDB data, 24 factors at 30/50/70% checkpoints, cohort backtest |
| [Watchdog](sentinel_agent/README.md) | Producer silence, event deduplication, replay recovery, resume lineage and operator console |
| [Audit](audit/README.md) · [Contracts](contracts/README.md) | Recompute claims, validate temporal isolation, rule IDs, dependencies and archive hashes |

Labels score decisions; they never feed checkpoint factors. Legacy data without availability time stays offline. The core and watchdog use the standard library; research and framework adapters have separate dependencies.

<a id="quick-start"></a>
## 🚀 Quick start

Python 3.12+. The controlled demo needs no GPU, API key or third-party runtime package.

<!-- sentinel:quickstart -->
```bash
git clone https://github.com/Anhao1314/RL-Sentinel.git
cd RL-Sentinel
python -m rl_risk_replay experiment --out artifacts/sentinel-demo
python -m rl_risk_replay verify --bundle artifacts/sentinel-demo
```
<!-- /sentinel:quickstart -->

Open `artifacts/sentinel-demo/report.html`. The output directory must be new. Package name and command identifiers remain stable for compatibility.

<a id="training-platform-watchdog"></a>
<a id="live-training"></a>
## 🛡️ Training watchdog

A healthy last metric does not mean the trainer is still running. The watchdog measures wall-clock producer silence independently of reward or loss, exposes Prometheus metrics and shows events in a local console. Optional notifications require explicit operator configuration. It does not stop or tune training.

```bash
python -m sentinel_agent selftest --out artifacts/watchdog-selftest
```

The deterministic virtual-clock self-test covers silence alerts and resume lineage; it is not a tuned production hang detector. [Framework integration](docs/WATCHDOG_INTEGRATIONS.md) · [Deployment](deploy/README.md) · [Historical interface previews](docs/assets/README.md).

<a id="research-system"></a>
## 📊 Research pipeline

Versioned runs / events / labels → checkpoint factors → as-of cohort backtest → report. Dataset versions are content-addressed. Missing measurements are N/A, not zero. Readiness requires at least five passing and ten failing observed runs; that is data sufficiency, not effectiveness.

The two frozen rules have different machine IDs: `rules-v2/strict-replay@1` and `rules-v2/cohort-backtest@1`. Do not combine their results. See [research system](docs/RESEARCH_SYSTEM.md) and [event protocol](docs/RELIABILITY_V2.md).

<a id="evidence"></a>
## 🔬 Evidence

Controlled Q-learning experiment: six seeds × three conditions, 18 trials. At 70% of the budget:

| Policy | Failed runs identified | False stops | Coverage |
| --- | ---: | ---: | ---: |
| Always continue | 0/12 | 0/6 | 18/18 |
| Always stop | 12/12 | 6/6 | 18/18 |
| Strict replay rules | 6/12 | 0/6 | 17/18 |

Rule ID: `rules-v2/strict-replay@1`. It caught six late policy resets but missed all six disabled-learning failures; one abstention. Readiness remains blocked. Zero false stops in six passing trials does not establish population safety.

Historical Go2W cohort (2026-10-19): 18 observed runs (6 pass, 12 controlled zero-S0 failures) and 48 legacy runs. At 30%, `rules-v2/cohort-backtest@1` recorded two true stops and one false stop; at 50/70% no stops. This cohort statistic is **unverified** on main; archived inputs and external data are needed. [Matrix](docs/MATRIX_2026-10-19.md) · [Claims register](CLAIMS.json) · [Archive](ARCHIVE.md).

<a id="repository-map"></a>
## 📂 Repository

| Path | Role |
| --- | --- |
| [rl_risk_replay](rl_risk_replay/README.md) · [contracts](contracts/README.md) | Frozen replay and time isolation |
| [sentinel_agent](sentinel_agent/README.md) · [deploy](deploy/README.md) | Monitoring and operator integration |
| [research](research/README.md) · [audit](audit/README.md) | Quantitative research and claim verification |
| [tests_v2](tests_v2/README.md) · [tests_agent](tests_agent/README.md) · [tests_research](tests_research/README.md) | Regression and adversarial checks |
| [scripts](scripts/README.md) · [docs](docs/README.md) | Reproduction, protocols and historical records |
| [data/manifest.json](data/manifest.json) | Hash anchor for 142 archived artifacts |

<a id="development"></a>
## ⚙️ Verification

```bash
python -m pip install -r requirements-core-dev.txt
python -m pip install --no-deps -e .
python -m pytest tests_v2 tests_agent -q
python -m pyright --project pyright-core.json
python -m pyright --project pyright-agent.json
python -m audit claims --verify
python scripts/check_documentation.py
```

Research tests require the research dependencies. Full checks: [CI](.github/workflows/ci.yml) · [documentation workflow](.github/workflows/documentation.yml).

<a id="design-rules"></a>
<a id="scope"></a>
## 🧭 Boundaries

No automatic stopping, realized compute savings, natural-failure generalization or production intervention safety is established. Hashes are integrity checks, not authenticated provenance. Preserve the frozen protocol and original failure evidence; no history rewrite. See [security](SECURITY.md) for the historical incident.

<a id="documentation"></a>
[Documentation](docs/README.md) · [Previous detailed README](https://github.com/Anhao1314/RL-Sentinel/blob/3a4cefc2fdf1e2a565ee681e6d5dae7088e041b1/README.md) · [AGENTS](AGENTS.md) · [Changelog](CHANGELOG.md) · [License](LICENSE)

**Observe before acting. Verify before claiming.**

Maintained by [Anhao1314](https://github.com/Anhao1314) and [Claude-Anhao](https://github.com/Claude-Anhao).

<!-- Historical heading aliases -->
<a id="versioned-dataset"></a>
<a id="factor-panel"></a>
<a id="as-of-backtest"></a>
<a id="report-and-live-page"></a>
<a id="live-training-integration"></a>
<a id="controlled-fault-injection-v02"></a>
<a id="observed-go2w-matrix-2026-10-19"></a>
