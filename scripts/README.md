# Reproduction and validation scripts

[check_documentation.py](check_documentation.py) verifies documentation and executes allowlisted controlled demo/replay commands; [validate_reliability_v2.py](validate_reliability_v2.py) runs controlled and future-mutation checks; [sb3_real_demo.py](sb3_real_demo.py) requires its training dependencies and separate resource authorization.

Use fresh output directories; do not overwrite evidence. [CI](../.github/workflows/ci.yml) · [documentation workflow](../.github/workflows/documentation.yml).
