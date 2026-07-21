# Contributing

AgentFlow requires Python 3.12 or newer. Install the `dev` extra, make changes through a layer's public contracts, and add tests proportional to the behavior changed.

Before submitting a change, run Black, Ruff, mypy, focused Pytest as needed, the complete coverage gate (`pytest --cov=agentflow --cov-report=term-missing --cov-report=xml --cov-fail-under=90`), the package build, and the strict MkDocs build. The single root Pytest configuration keeps strict markers/configuration for every invocation; package-wide coverage is intentionally enforced only for the complete suite. New adapters must pass the applicable contract suite. New side-effecting tools must declare idempotency, timeout behavior, and compensation support. Architectural decisions that change dependency direction require an ADR.
