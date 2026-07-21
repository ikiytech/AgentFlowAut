# AgentFlow

AgentFlow is a model-agnostic Python framework for building grounded AI agents and executable workflows. Its core separates knowledge, organizational policy, planning, tools, execution, validation, evaluation, and observability behind typed contracts.

> **Status:** Foundation release. The included model and memory adapters are deterministic fakes for development and contract testing. They are not production AI or memory implementations.

## Principles

- Verified knowledge with source provenance is the factual boundary.
- Provider integrations live behind adapters and plugins.
- Skills declare workflows; tools own side effects.
- Execution is asynchronous, checkpointed, bounded, and observable.
- Validation fails closed when factual output is not grounded.
- Unmeasured quality dimensions are reported as `not_assessed`.

## Quick start

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -e ".[dev]"
agentflow init
agentflow knowledge ingest docs/index.md
agentflow knowledge search "What is AgentFlow?"
agentflow run "What is AgentFlow?"
```

Use `--json` on inspection and automation commands. Run `agentflow --help` for all commands.

## Development

```bash
black --check .
ruff check .
mypy src
pytest
pytest --cov=agentflow --cov-report=term-missing --cov-report=xml --cov-fail-under=90
python -m build
mkdocs build --strict
```

Architecture and extension contracts are documented in [`docs/`](docs/index.md). Security limitations and the trusted-plugin model are in [`SECURITY.md`](SECURITY.md).

`pytest` is suitable for focused runs. The explicit coverage command is the complete release gate and enforces the project-wide 90% threshold.

## License

AgentFlow is licensed under Apache-2.0. See [`LICENSE`](LICENSE).
