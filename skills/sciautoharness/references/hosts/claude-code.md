# Claude Code host

Read only when running under Claude Code or targeting the `claude-code` host profile. Shared lifecycle and recovery rules live in [runtime](../runtime.md) and [collaboration](../context-hygiene.md).

## Native skill discovery and execution

Claude Code discovers `~/.claude/skills/sciautoharness` and project `.claude/skills/sciautoharness` alongside `CLAUDE.md` instructions (invoked via `/sciautoharness` or matching tasks; `agents/openai.yaml` is ignored). Use the session's exposed `Read`/`Glob`/`Grep`/`Edit`/`Write`/`Bash` tools (and `Agent` for read-only delegation when permitted), follow `HARNESS.md` + `RECOVERY.md` → `context`, call `begin` under an approved `claude-code` policy, and close finished native work with `--executor claude-code-native`.

## Independent CLI run

When independent process/model execution is authorized, `run --host claude-code --executable LOCAL` invokes the resolved native binary or official npm JS entry (`cwd` = project, `shell: false`, prompt via `stdin`/EOF, no shim shells) with:

```text
-p
```

Configured print-mode permissions apply as-is; non-interactive permission denials record as real failures without weaker-mode fallbacks or provider overrides.

## Installation and execution binding

`install-preview --host claude-code --host-home HOME --skill-root ROOT` targets only `HOME/CLAUDE.md` and `ROOT/sciautoharness`. Contracts must permit `claude-code` in `execution.allowedHosts`/`defaultHost`; native (`claude-code-native`) and spawned CLI (`processObservation` + `--business-end-reference`) bindings remain distinct on the original run per [runtime](../runtime.md) and [recovery](../recovery-maintenance.md).
