# DeepSeek Harness host

Read only for official [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh` CLI), pinned to commit [`687f282e8625c6b8d11ff58211a90524be2e4317`](https://github.com/deepseek-ai/deepseek-harness/tree/687f282e8625c6b8d11ff58211a90524be2e4317) (`@deepseek-ai/dsh` `0.2.1-rc.2` developer preview). Shared lifecycle and recovery rules live in [runtime](../runtime.md) and [collaboration](../context-hygiene.md).

## Native skill discovery and execution

Verify skill discovery, provider authentication, and mounted tools in the active `dsh` profile before relying on this adapter. When filesystem skills and [`dsh-tool-skill`](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/skill/tool-skill/src/index.ts) are enabled across `.dsh/skills` or `.agents/skills` (with `AGENTS.md` instructions), invoke `/sciautoharness` in user text or confirm explicit instruction loading, follow `HARNESS.md` + `RECOVERY.md` → `context`, and close native runs with `--executor deepseek-harness-native`.

## Independent CLI run

When independent process/model execution is authorized, `run --host deepseek-harness --executable LOCAL` invokes the native or official npm entry (`cwd` = project, `shell: false`, prompt via `stdin`/EOF) with:

```text
--profile headless --json -
```

The pinned [headless profile](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/headless/README.md) relies on environment/`.env` credentials rather than GUI login state. The adapter streams fatal UTF-8 JSON (`session` open → `final` → `turn_end` `reason.kind`), recording protocol errors separately from raw exit/log facts while still requiring full artifact acceptance.

## Installation and execution binding

`install-preview --host deepseek-harness --host-home HOME --skill-root ROOT` targets only `HOME/AGENTS.md` and `ROOT/sciautoharness`. Contracts must permit `deepseek-harness` in `execution.allowedHosts`/`defaultHost`; native (`deepseek-harness-native`) and spawned CLI (`processObservation` + `--business-end-reference`) bindings remain distinct on the original run per [runtime](../runtime.md) and [recovery](../recovery-maintenance.md).
