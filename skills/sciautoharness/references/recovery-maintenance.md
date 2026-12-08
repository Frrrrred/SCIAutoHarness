# Recovery and semantic maintenance

Use this quick-action runbook when resuming across sessions, recovering from interruptions/timeouts, handling damaged contracts, or resolving artifact drift. Formal CLI syntax and record schemas live in [runtime](runtime.md).

## 1. Context-first resumption

Read ONLY `HARNESS.md` (master) and `RECOVERY.md` first, then run `context` to load current approval provenance, active-run/acceptance/rework summaries, and verified dependency summaries. Inspect raw logs or receipts only for a specific gap, preserving the full objective, owners, input/output versions, and negative or inconclusive findings.

## 2. Active runs and unknown termination

- **Never assume a run ended:** An `executing` label, tool timeout, post-spawn error, kill failure, or direct child exit does not prove business writers or detached descendants stopped. Retain the original `runId`, controller, host/executor, and observer handle, blocking any second writer until termination is confirmed.
- **Close factually once ended:** For spawned CLI work (`process_observed`), verify all business activity ended and submit same-run `--business-end-reference`. Replay an existing complete same-run receipt only when path, hash, bindings, and caller facts match identically. Keep `.writer-lock`, `state.json`, and receipts intact rather than deleting locks or restarting to clear uncertainty.

## 3. Damaged contracts vs corrupt state

- **Unsupported or corrupt state:** Leave unsupported record formats untouched without automatic conversion or inherited approval. If `state.json` itself is unknown or corrupt, stop all control writes, preserve raw bytes/handles/diagnostics, and report for manual recovery.
- **Broken contract after trusted `begin`:** When `state.json` and a unique `begin` are intact, `status`/`context` return `recovery-context` (`data.kind`): new `decision`/`begin`/`verify` are blocked, and once the active run finishes it closes only as `stale` (`acceptedForVerification=false`). Fixing contract text later still requires fresh review approval.

## 4. Drift, rework, and stalled plans

- **Retry vs `rework`:** `failed` executions retry directly under valid approval. Any modification to closed `pending`, `verified`, or `stale` artifacts requires explicit `rework` first (which preserves prior receipts and invalidates downstream acceptance; administrative `rework` can also dispose trusted closed runs after approval loss without restoring approval). Failed acceptance criteria require repair, a fresh `review-snapshot`, and actual re-reading of bound files.
- **Escalation & installation rollback:** When critical assumptions fail or repeated rounds stall acceptance, escalate to [self-audit and complete replanning](replanning.md). Roll back skill installations only from a completed `install-record` after full backup/target preflight (`harness.mjs rollback`), and coordinate role transfers under [context and collaboration](context-hygiene.md) without spawning background daemons or extra ledgers.
