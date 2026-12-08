---
name: sciautoharness
description: "Plan, review, execute, and recover long-horizon multi-stage scientific research projects with human approval gates and traceable evidence; run routine coding, debugging, and bounded analyses directly."
license: MIT
---

# SCIAutoHarness

Organize complex scientific campaigns into a reviewable layered plan, stage constraints, original-run tracking, and verifiable acceptance evidence. The current agent host reasons and executes authorized work; the local Node runtime manages contracts, state, execution identity, and receipts without granting extra model, network, installation, or background-service permissions.

## 1. Classify the request and choose the entry route

Reserve Harness for long-horizon, multi-stage scientific research projects (end-to-end experimental or simulation pipelines, full theoretical proof-and-manuscript campaigns, multi-phase research deliverables), workspaces with an existing `project/harness/<id>` entry, or explicit user requests. Execute routine multi-file coding with tests, debugging, refactoring, multi-module code reviews, and bounded investigations directly end-to-end.

Resolve project-relative paths against the supplied task directory rather than host cwd; without an in-scope Git baseline, review current files directly and mark historical evidence unverified.

Select one of three entry routes:

1. **New task (no existing Harness):** Read necessary authorized inputs and follow [authoring](references/authoring.md) to prepare the complete review package yourself. Missing approval never blocks planning, while formal proofs, results, conclusions, and manuscripts wait for direct final-human approval. Without file-write permission, deliver the complete session-only package in chat without inventing a disk digest or invoking disk CLI operations.
2. **Existing Harness (`project/harness/<id>`):** First read ONLY `HARNESS.md` (master) and `RECOVERY.md`, optionally check [runtime](references/runtime.md), and immediately derive `context`. Defer `SCOPE`, `README`, directory enumeration, raw `state.json`, and prior receipts until `context` identifies a specific gap. Keep active runs on the original controller, host, and executor that began them.
3. **Delegated subtask:** Follow [context and collaboration](references/context-hygiene.md). Default native delegates are independently read-only while the primary agent remains the sole business writer and Harness controller. Within a valid approval, inherit original `ID/revision`, approval provenance, phase, permissions, and acceptance; for unapproved or materially changed work, prepare and return a complete pending-review package for the final human.

## 2. Core invariants

- **Direct human approval gate:** Present the complete current package (`ID/revision`, master, all major phases, applicable protocols, recovery, unknowns, and acceptance) and await direct final-human approval bound to `ID/revision/digest` and real user text. Silence, initial intent, another task's approval, or agent self-assessment never grants approval.
- **Material-change invalidation:** Routine progress within approved methods proceeds without repeat approval. Material changes to sources, methods, endpoints, exclusions, permissions, budgets, or acceptance require a revised complete review and invalidate affected downstream evidence.
- **Record contract & lifecycle:** Use only `format="sciautoharness"`, `schemaVersion=1`, and typed entry kinds under `project/harness/<id>`, leaving unsupported records untouched. Distinguish `todo`, `executing`, `pending`, `verified`, `failed`, `blocked`, and `stale`: file existence, logs, hashes, and `exit 0` never establish semantic or scientific validity. Preserve negative, null, opposite, and inconclusive findings.
- **Closure & rework discipline:** Observe actual business termination before `submit` (for spawned CLI runs, process exit is only `process_observed` and requires `--business-end-reference`). Use `rework` before modifying closed `pending/verified/stale` artifacts; failed executions use direct retry. Reassess needed skills at phase transitions without bulk-loading.

## 3. Select the active host profile

Load only the profile matching the current host when discovery, tool mapping, CLI execution, or installation applies:

- [Codex](references/hosts/codex.md): `codex` discovery, native tools, `agents/openai.yaml`, and headless `exec`.
- [Claude Code](references/hosts/claude-code.md): `claude-code` discovery, `CLAUDE.md`, native tools, and `-p` print mode.
- [DeepSeek Harness](references/hosts/deepseek-harness.md): official `dsh` (`@deepseek-ai/dsh` `0.2.1-rc.2`) discovery and `--profile headless`.

## 4. Progressive reference routing

Load only the reference required by the current phase or event:

- **Package creation & revision:** [authoring](references/authoring.md) for layered master/phase/protocol/recovery authoring, `refs`, `prepare-review` link scanning, and session-only plans.
- **CLI & record lifecycle:** [runtime](references/runtime.md) for `draft`, `refs`, `prepare-review`, `context`, `begin`, `submit`, `rework`, `review-snapshot`, `verify`, `run`, and `install` / `rollback`.
- **Scientific methodology & artifacts:** [research evidence rules](references/research.md) for study-type planning, material/parameter provenance, estimands, uncertainty, proof obligations, and artifact chains; [artifact files and archives](references/artifact-examples.md) for loose-file versus archive ownership.
- **Software & general delivery:** [domain routing](references/domains.md) for non-research engineering or document deliverables.
- **Method decomposition:** [outcome-oriented work](references/outcome-oriented-work.md) for altitude/depth/range analysis and discriminating checks.
- **Prioritization, drift & phase checkpoints:** [execution judgment](references/execution-judgment.md) for decision-frontier questions, earliest-refuting-premise ordering, method admission, revision drift checks, and 2–3 question user checkpoints between phases.
- **Delegation & multi-chat handoffs:** [context and collaboration](references/context-hygiene.md) for output bounding, ownership transfer, read-only verification, and the four handoff packets.
- **Interruption & fault recovery:** [recovery](references/recovery-maintenance.md) for resuming active runs, damaged-contract factual closure, and stale-evidence repair.
- **Infeasible or stalled plans:** [self-audit and complete replanning](references/replanning.md) for whole-objective audit and full Harness replacement.
