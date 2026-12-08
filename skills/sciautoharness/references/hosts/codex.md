# Codex host

Read only when running under OpenAI Codex or targeting the `codex` host profile. Shared lifecycle and recovery rules live in [runtime](../runtime.md) and [collaboration](../context-hygiene.md).

## Native skill discovery and execution

Codex discovers skills from project and user `.agents/skills/sciautoharness` alongside `AGENTS.md` instructions (`agents/openai.yaml` supplies Codex UI metadata; invoke via `$sciautoharness` or matching tasks). Use the actual file, patch, terminal, and read-only delegation tools exposed in the active session, follow `HARNESS.md` + `RECOVERY.md` → `context`, call `begin` under an approved `codex` policy, and close finished native work with `--executor codex-native`.

## Independent CLI run

When independent process/model execution is authorized, `run --host codex --executable LOCAL` invokes `codex` (`cwd` = project, `shell: false`, prompt via `stdin`/EOF) with:

```text
exec --sandbox workspace-write -c approval_policy="on-request" --skip-git-repo-check --json -
```

Supported npm entries resolve directly without shim shells, preserving Codex's own sandbox/approval enforcement without extra providers, downloads, hooks, or fallbacks.

## Installation and execution binding

`install-preview --host codex --host-home HOME --skill-root ROOT` targets only `HOME/AGENTS.md` and `ROOT/sciautoharness` (flagging nearby `AGENTS.override.md` files for review). Contracts must permit `codex` in `execution.allowedHosts`/`defaultHost`; native (`codex-native`) and spawned CLI (`processObservation` + `--business-end-reference`) bindings remain distinct on the original run per [runtime](../runtime.md) and [recovery](../recovery-maintenance.md).
