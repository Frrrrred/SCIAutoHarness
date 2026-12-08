# Current task runtime

For an existing task, read ONLY `HARNESS.md` (master) and `RECOVERY.md` first, consult this CLI reference if needed, and immediately derive `context`. Defer `SCOPE`, `README`, directory enumeration, raw `state.json`, and prior receipts until `context` identifies a specific gap. Maintain one sole business writer and one sole Harness controller under [context and collaboration](context-hygiene.md).

The agent host performs reasoning and authorized work; this local Node runtime manages the reviewed contract, original execution identity, and acceptance records without providing authentication, OS isolation, background schedulers, or extra tool/network/model permissions.

## Records and locations

All live task packages reside at `project/harness/<id>`. Reviewed specifications (`HARNESS.md`, `contract.json`, mapped phase/protocol Markdown files, and `RECOVERY.md`) stay strictly separate from runtime-owned records (`state.json`, receipts, execution/acceptance logs, and snapshots).

Every runtime JSON record requires `format="sciautoharness"`, `schemaVersion=1`, and a closed typed `kind` (`contract`, `state`, `decision`, `submission`, `receipt`, `review-snapshot`, `reviews`, `acceptance-report`, `scan-binding`, `install-plan`, `install-record`); custom caller metadata belongs inside `extensions`. Unsupported or legacy records are refused without automatic migration or inherited approval. Active runs remain bound to the original controller, host, and executor that started them.

## Author and review

```text
node <skill>/scripts/harness.mjs draft --project ABS --id ID --goal TEXT --domain software
node <skill>/scripts/harness.mjs refs --project ABS --id ID
node <skill>/scripts/harness.mjs prepare-review --project ABS --id ID --handoff-only
```

1. **Populate the contract and documents:** Specify the full objective, inputs/sources, permissions, resources, outputs, acyclic `dependsOn`, substantive phase mappings, typed acceptance criteria (each review criterion explicitly declares `requiredFiles`, where `[]` is valid), stopping rules, and recovery. Research contracts require substantive protocol fields; unresolved placeholders or unexplained `N/A` block sealing.
2. **Scan and seal:** Run `prepare-review` to render `HARNESS.md`, validate every per-document Markdown link and declared future output (`scan-binding`), and seal a unified review digest across the contract, master, mapped documents, and bound file inputs. Any post-scan edit requires a fresh scan.
3. **Record direct human decision:** Present the complete sealed package and await the final user's explicit verdict. Decision records (`kind="decision"`, `actor="user"`) bind `taskId`, `revision`, `digest`, `decision`, and real user `message`/`source`.

## Context, execution and actual end

```text
node <skill>/scripts/harness.mjs context --project ABS --id ID --task STEP
node <skill>/scripts/harness.mjs begin --project ABS --id ID --task STEP
node <skill>/scripts/harness.mjs submit --project ABS --id ID --task STEP --run-id RUN --executor codex-native --reference TEXT --result ok
```

- **`context` (read-only):** Verifies current approval and dependency freshness, returning only mapped phase/protocol bodies, accepted dependency summaries, active run identity, latest acceptance/rework state, blockers, and next actions (`canBegin` is an observation, not extra permission; concurrent changes fail with `HARNESS_CONTEXT_SOURCE_CHANGED`).
- **`begin`:** Requires valid approval, verified prerequisites, and no active/ambiguous writer. Returns `runId` and host/mode/executor bindings; execute only the approved task scope.
- **`submit`:** Records work **only after actual business activity has ended** (`submit` never terminates a process). Timeout, tool return, or direct child exit alone does not prove detached descendants stopped; keep the original handle and block a second writer while activity is unknown. For spawned CLI runs (`process_observed`), the original controller verifies business completion and passes `--business-end-reference` on same-run `submit`.
- **Closure states:** Eligible `ok` results enter `pending_acceptance`; eligible `failed` results enter `failed`; runs that lost approval/input/dependency validity close factually as `stale` without restoring approval. Normal native `submit` uses inline CLI flags (never hand-write runtime `state.json` or receipt destinations); file mode accepts only a valid `submission` or exact idempotent same-run receipt replay.

## Recovery and rework

- **Damaged contract vs corrupt state:** If `state.json` and a unique `begin` are intact but the contract later breaks, `status`/`context` return `recovery-context` (`data.kind` in CLI): new `decision`/`begin`/`verify` are blocked, and once the active run finishes it may close factually as `stale`. Whole unknown or corrupt state halts all control writes for manual recovery.
- **`rework` vs direct retry:** Failed executions (`failed`) use direct retry within the approved method. Modifying any closed `pending`, `verified`, or `stale` artifact first requires an explicit `rework` command binding the original `runId`, receipt hash, `reason`, and `reference`, which preserves history, marks the item `stale`, and invalidates downstream acceptance (the next `begin` records `reworkOf`). After approval loss, `rework` may administratively dispose a trusted closed run without restoring approval. Never delete `.writer-lock` or rewrite `state.json` to clear active work.

## Plan revision after self-audit

Follow [self-audit and complete replanning](replanning.md) when a route proves infeasible. There is no separate `replan` CLI command:

1. Archive a readable copy of the old plan outside the live reviewed set and close any ended original run on its original controller.
2. Settle all closed eligible-`ok` runs via passed acceptance or explicit `rework --project ABS --id ID --task STEP --run-id ORIGINAL_RUN_ID --reason TEXT --reference TEXT` (`prepare-review` refuses active runs and unsettled pending results).
3. Update the complete package under the same `taskId`, increment `revision`, run `refs` and `prepare-review` to seal the new digest (resetting task statuses to `todo` while preserving prior events/receipts), and obtain direct final-user approval before `context`/`begin`.

## Review snapshots and acceptance

1. **Snapshot:** After `submit` closes a run as `pending_acceptance`, request a read-only `review-snapshot` for each declared review criterion. It binds `taskId`, `revision`, review digest, `runId`/receipt, recursive dependency digests, and canonical file hashes (`semanticReviewed=false`).
2. **Semantic review:** Inspect the actual bound file contents and record a complete `kind="reviews"` JSON file (`records` keyed by `criterionId` with `verdict`, `reviewer`, `source`, `rationale`, `binding`, and `files`, stating honest reviewer independence).
3. **Verify:** `verify` validates all review records first, executes declared acceptance commands (`shell=false`), logs outputs, and rechecks approval, state, receipt, and artifact drift after every command. Failed acceptance preserves the attempt and requires actual repair (`rework` if artifacts change), fresh snapshots, and re-verification. A task is `verified` only when every mandatory criterion passes.

## Optional local host CLI

```text
node <skill>/scripts/harness.mjs run --project ABS --id ID --task STEP --host HOST --executable LOCAL_ENTRY
```

`run` performs its own `begin` (do not call `begin` separately), invokes the local host executable with `shell=false` and prepared approved context on `stdin`/EOF (`closureProtocol=explicit-business-end`), and returns `phase="executing"`, `executionClosed=false`, and `processObservation`. After confirming all business work and descendants have exited, call same-run `submit` with matching process/log facts and `--business-end-reference`. Consult only the active host profile: [Codex](hosts/codex.md), [Claude Code](hosts/claude-code.md), or [DeepSeek Harness](hosts/deepseek-harness.md).

## Current installation and rollback

```text
node <skill>/scripts/harness.mjs install-preview --host HOST --host-home ABS --skill-root ABS --out PLAN
node <skill>/scripts/harness.mjs install --plan PLAN
node <skill>/scripts/harness.mjs rollback --manifest MANIFEST
```

`install-preview` validates the exact `source-inventory.json` file set, host profile, and target identities, preserving personal `AGENTS.md`/`CLAUDE.md` content outside the single `<!-- sciautoharness:start/end -->` block (custom managed blocks require an explicit reviewed before/after). `install` writes private backups and transactional journals under shared locks; `rollback` preflights all backup and target hashes/permissions from a completed `install-record` before restoring bytes.
