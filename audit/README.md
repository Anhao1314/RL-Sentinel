# Repository self-audit

[claims](claims.py) recomputes registered verified claims; [data](data.py) verifies archive hashes; [deps](deps.py) checks dependency declarations; [secrets](secrets.py) enforces the documented incident allowlist. [CLI](__main__.py).

See [CLAIMS](../CLAIMS.json), [SECURITY](../SECURITY.md) and [CI](../.github/workflows/ci.yml). Never disclose matched secret values. Integrity checks do not authenticate producers or establish predictive effectiveness.
