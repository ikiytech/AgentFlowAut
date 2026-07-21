# Security policy

Report vulnerabilities privately to the repository maintainers. Do not include secrets or production data in reports.

## Trust model

AgentFlow plugins execute Python code in the host process and must be treated as trusted code. Production deployments should use an explicit plugin allowlist. The foundation release does not sandbox plugins or tools.

Knowledge provenance and grounding validation reduce unsupported model claims but do not guarantee factual correctness. Side-effecting tools should be least-privileged, non-retryable by default, and idempotent where possible. Interrupted tools are automatically replayed by `RegistryTaskRunner` only when they explicitly declare idempotency; exactly-once behavior still requires external idempotency keys or transactional tool design. Secrets should be supplied through environment-backed settings. The built-in `RedactionPolicy` sanitizes configured sensitive attributes, common credential assignments, bearer tokens, and explicitly configured literal secrets before AgentFlow structured logs, runtime failure events, and executor checkpoint errors are written. It cannot recognize every possible secret format or sanitize data written directly by application/plugin code, so deployments must configure known literals and protect sinks and SQLite state files.

The bundled fake model and memory adapters are test utilities, not production security boundaries.
