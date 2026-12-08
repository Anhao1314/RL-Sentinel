# AGENTS.md — RL Sentinel collaboration

Read [README](README.md), [current status](docs/CURRENT_STATUS.md), [frozen protocol](docs/RELIABILITY_V2.md), [restart criteria](RESTART.md) and the actual source. The retired v1 guidelines remain in [Git history](https://github.com/Anhao1314/RL-Sentinel/blob/3a4cefc2fdf1e2a565ee681e6d5dae7088e041b1/AGENTS.md).

- Strict replay is frozen: safety, reproducibility and documentation corrections only. The existing watchdog is observation-only. No new stopping policy, threshold tuning or effectiveness claim without the restart criteria and separate authorization.
- Respect event_time and available_at; labels are scoring-only. Keep controlled, observed and legacy data distinct; missing values are not zero.
- Preserve rule IDs, frozen protocols, CLAIMS.json, archive hashes and failed experiments. New evidence uses new output directories; do not overwrite or relax validation.
- Producer silence is not proof of a crashed process. Resume lineage is derived; lost steps are a lower bound, not actual compute cost.
- No automatic stop, tune, resize, paid training or live notifications without independent authorization; never read or print private credentials or historical secret values. See [security](SECURITY.md).
- Do not move package paths, alter archived data or rewrite Git history. Verify actual baseline and report unrun or blocked gates.

Checks from root: `python -m pytest tests_v2 tests_agent -q`, `python -m pyright --project pyright-core.json`, `python -m pyright --project pyright-agent.json`, `python -m audit claims --verify`, `python scripts/check_documentation.py`. Research tests and archive checks require their respective inputs; see [CI](.github/workflows/ci.yml).
