# Observation-only training watchdog

[Producer](producer.py) · [Agent](agent.py) · [Bridge](bridge.py) · [Resilience](resilience.py) · [Console](console.py) · [CLI](__main__.py).

Framework adapters: [SB3](integrations/sb3.py), [Lightning](integrations/lightning.py), [forwarding](integrations/forwarding.py). [Integration guide](../docs/WATCHDOG_INTEGRATIONS.md).

Staleness alerts measure data silence, not confirmed process failure. Resume lineage and lost steps are derived views. No intervention authority; optional webhook only with operator configuration.
