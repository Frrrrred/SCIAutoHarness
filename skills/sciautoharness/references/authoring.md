# Author a complete review package

Use this workflow for new Harness campaigns or full plan replacements (existing file-backed tasks start with `HARNESS.md` + `RECOVERY.md` → `context`). Resolve paths against the supplied task directory without probing ancestor/sibling Git metadata unless an in-scope baseline is provided. Planning proceeds without prior approval; formal execution waits for the final human.

## 1. Choose file-backed vs session-only delivery

- **File-backed (`project/harness/<id>`):** When implementation or task-local file writes are authorized, author the canonical layered package via [runtime](runtime.md) without creating extra ledgers or background daemons.
- **Session-only (read-only):** Keep the entire review package in chat (`ID/revision`, master constraints, all major phases, applicable protocols, recovery, inputs/outputs, `dependsOn`, acceptance, unknowns, and approval provenance), verifying referenced local inputs read-only without inventing a disk digest or invoking disk CLI lifecycle commands.

## 2. Intake and objective alignment

Read only necessary in-scope inputs to define outcomes, mandatory deliverables, non-goals, host/tools, permissions, source identities, budgets, dependencies, acceptance, and unknowns:

- **Frontier questioning:** Apply [goal-alignment rules](execution-judgment.md) to ask only 1–3 settled-prerequisite questions with recommendations and tradeoffs, updating goals, deliverables, and acceptance together. Specify the phase-handoff checkpoint policy (defaulting to concise results, next tasks, 2–3 questions, and waiting for a real user reply).
- **Critical-path ordering:** Apply [block selection](execution-judgment.md#select-blocks-from-the-whole-objective) so the earliest premise capable of refuting the route is tested before dependent work and encoded in `dependsOn`.
- **Domain rules:** Load [research evidence](research.md) for empirical, ML, simulation, or theoretical proof/manuscript campaigns, [domain routing](domains.md) for software/document delivery, and [outcome-oriented planning](outcome-oriented-work.md) when decomposing methods. For infeasible existing plans, complete [self-audit and replanning](replanning.md) first.

## 3. Build the layered package and validate links

1. **Contract (`contract.json`):** Run `draft` with explicit `--project`, `--id`, `--goal`, and `--domain`, then populate host policy (`execution.allowedHosts`/`defaultHost`), inputs, ordinary-file/archive deliverables (unique single-producer ownership, separate from immutable inputs and runtime controls), acyclic `dependsOn`, typed acceptance (`requiredFiles` declared on every review criterion; `[]` allowed), and substantive research protocol text.
2. **Documents (`HARNESS.md`, phases, protocols, `RECOVERY.md`):** Keep `HARNESS.md` focused on objective, hard boundaries, major outputs/dependencies, overall acceptance, conditional reading, and unknowns. Write one substantive document per real phase (inputs, prerequisites, methods/assumptions, read/write scope, outputs, acceptance, failure rules, handoff), place shared rules once in mapped protocol files, and record identity/owners/handles/next action in `RECOVERY.md`.
3. **Per-document links & sealing:** Run `refs` (or `refs --next` during drafting) to obtain exact relative input/output links per containing document, preserving literal Windows drive letters (such as `E:/`) in absolute handoff links. Once complete, run `prepare-review` to render `HARNESS.md`, execute the mandatory full link/path scan (`scan-binding`), and seal the unified review digest.

## 4. Present for human approval and execute

Deliver `taskId/revision/digest` and complete navigation links across `HARNESS.md`, `contract.json`, all phases, protocols, and `RECOVERY.md` (or full text in chat for session-only work), highlighting key methodological choices, acceptance criteria, and open unknowns.

Await direct final-human approval of that exact version before formal work (for delegated read-only subtasks under valid approval, pass inherited provenance per [context and collaboration](context-hygiene.md)). After approval, execute via `context → begin → approved work → submit (after observed end) → verify` under [runtime](runtime.md), [execution judgment](execution-judgment.md), and [recovery](recovery-maintenance.md).
