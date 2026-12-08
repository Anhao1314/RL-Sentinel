# Frozen replay core

[events](events.py) validates schema-v2; [engine](engine.py) constructs as-of views; [policy](policy.py) defines distinct frozen rule IDs; [metrics](metrics.py), [reporting](reporting.py), [storage](storage.py) support evidence; [controlled](controlled.py) runs synthetic Q-learning trials. [CLI](__main__.py).

Standard library only. [Protocol](../docs/RELIABILITY_V2.md) · [claims](../CLAIMS.json) · [restart criteria](../RESTART.md). Do not change thresholds or mix future labels into factors.
