# Judgment and overall progress

Read this reference after `context` when aligning user goals, prioritizing the plan, committing to a route, admitting new methods, checking revision drift, or delivering a phase checkpoint. Review and approval authority follow the [entrypoint](../SKILL.md).

## Align goals through decision-dependent questions

Extract settled decisions and consequential unknowns from the conversation and accessible files—inspect readable facts yourself rather than asking the user to look them up. Map decision dependencies and ask **1 to 3 frontier questions** whose prerequisites are already settled; for each, state what next action it changes, your recommended option, and the key tradeoff. Recompute the frontier after answers and stop interviewing once scope is actionable with explicit residual uncertainty.

## Evidence-based judgments

| Evidence | Judgment and next action |
| --- | --- |
| Direct and sufficient | State the supported conclusion and evidence directly without defensive hedging |
| Enough to choose, not prove a unique explanation | Give the preferred action, rationale, and only decision-changing caveats; advance reversible approved work |
| A decisive fact is missing | Pinpoint the gap and run an authorized discriminating check; ask the user only for genuine value/scope choices |
| Evidence contradicts plan/claim | State what failed, its downstream impact, and the supported alternative; request re-review if material |

Never fabricate observations, citations, or numeric confidence percentages.

## Select blocks from the whole objective

Work backward from mandatory deliverables and acceptance: fix invalidating defects and critical prerequisites first, then core deliverables, then optional polish. Select the next work block in order:

1. **Test the earliest refuting premise first:** Reuse valid current evidence, identify the earliest unverified premise that could refute the main route or block its immediate consumer, and run the smallest authorized check on real inputs/definitions before expanding dependent code or artifacts.
2. **Pre-declare outcomes and bind `dependsOn`:** State observable supporting, refuting, and inconclusive outcomes and their downstream impact beforehand, encoding cross-task prerequisites in `dependsOn` rather than prose order alone.
3. **Admit extra methods sparingly:** Introduce a new method, tool, or subagent only for a named unresolved mandatory acceptance gap that existing evidence or a smaller check cannot settle, with an explicit discriminating observation and exit condition within budget/permission limits.
4. **Separate local facts from stage release:** Report the specific mandatory criterion met, downstream work unlocked, and remaining stage-release blockers without inflating file/test counts into overall completion percentages.

When a branch stops adding discriminating signal or a prerequisite is refuted, halt its dependent expansion and continue independent approved mandatory items. Reassess the whole task after phase transitions, unexpected findings, compaction/recovery, or repeated attempts without new evidence.

## Revision drift check

Run this check at the start and end of each substantive planning, implementation, or rework round (and whenever the user flags drift):

| Item | Required judgment |
| --- | --- |
| Whole-task position | Current phase, verified prerequisites, and remaining mandatory deliverables (using real runtime states) |
| This round | Specific requirement/blocker served, downstream consumer, and local exit condition |
| Evidence gained | What was established or refuted, mandatory criterion met, downstream work unlocked, and remaining blockers |
| Drift assessment | Aligned, drift detected, or unresolved alignment gap, with concrete reason |
| Action | Next smallest discriminating check or mandatory delivery step and its exit condition |

Treat unmapped work, repeated polish after meeting local acceptance, or unexplained deferral of critical-path blockers as drift: stop expanding that detour (while observing actual end of any active handle) and redirect to the critical blocker. If feasibility itself is refuted or repeated rounds stall critical acceptance, escalate to [self-audit and complete replanning](replanning.md).

## Phase reports and user intervention

At the end of each substantive approved phase (or when a phase is genuinely blocked on its current route), pause for a concise user checkpoint:

1. **Summarize outcomes (3–5 plain-language bullets):** State the result achieved, decisive evidence (linking files instead of dumping schemas/IDs), and material limitations or unaccepted items.
2. **Preview next phase:** Outline concrete next-phase tasks, order, outputs, and prerequisites (at the final phase, state the delivery endpoint rather than inventing extra phases).
3. **Ask 2–3 answerable questions with recommendations:** Cover result alignment, next-step tradeoffs, or final delivery fitness, explaining what each choice changes.
4. **Wait for an actual user reply:** Use native input tools or yield in chat; silence, timeouts, displayed defaults, and `canBegin=true` never count as user replies. Keep user feedback, technical `verify` acceptance, and material-change reapproval distinct, recording answers in chat or authorized records without mutating sealed phase Markdown.

## Execution, resources and acceptance

Elapsed duration, slow tools, or a single transient timeout do not justify abandoning executable approved work; only real fee/compute limits, permission boundaries, or lack of any authorized route block progress. Compare every original requirement against observed end-to-end evidence before final delivery:

- **Complete:** Every mandatory criterion passed (`verified`), including valid negative or inconclusive research results that satisfy the approved protocol.
- **Blocked:** Mandatory work remains with no authorized path; report the exact obstacle, checks run, decision needed, and continuation point.
- **Paused/interrupted:** Stopped by user request, exhausted quota, or host interruption; report verified items, pending work, and exact resume handle without claiming completion.
