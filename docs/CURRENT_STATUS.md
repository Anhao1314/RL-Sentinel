# RL Sentinel — current status

2026-12-09 documentation snapshot at remote baseline `3a4cefc2fdf1e2a565ee681e6d5dae7088e041b1`. No new experiments.

| Area | Evidence status |
| --- | --- |
| Strict core | Frozen, recommendation-only; [protocol](RELIABILITY_V2.md) |
| Watchdog | Virtual-clock selftests registered; [integrations](WATCHDOG_INTEGRATIONS.md) |
| Controlled early-stop rules | 6/12 failures caught, 0/6 false stops at 70%, 1 abstention; blocked |
| Historical Go2W | Cohort figures unverified on main; [matrix](MATRIX_2026-10-19.md), [claims](../CLAIMS.json) |
| Original prediction goal | Retired; all four restart conditions recorded as unmet in [RESTART](../RESTART.md); not independently reassessed |
| CI baseline | [Documentation](https://github.com/Anhao1314/RL-Sentinel/actions/runs/42088301256) and [Reliability](https://github.com/Anhao1314/RL-Sentinel/actions/runs/42088301405) passed |

Original v1 code, 265 historical tests and 142 artifact bodies remain on archive/v1. Main pins the manifest. See [archive](../ARCHIVE.md). No production savings, authenticated provenance or natural-failure generalization established. Current changes do not reopen the frozen research objective.
