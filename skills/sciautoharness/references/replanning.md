# Self-audit and complete replanning

Escalate to this protocol when evidence refutes a core feasibility premise, repeated rounds fail to advance critical-path acceptance, a mandatory dependency has no viable route, or the user flags persistent drift. Existing tasks run `HARNESS.md` + `RECOVERY.md` → `context` first, inspecting raw plans or receipts only for specific gaps.

## 1. Recognize when local repair is insufficient

Escalate from the [revision drift check](execution-judgment.md#revision-drift-check) when patches keep hitting the same failure, a key assumption collapses, or local polish displaces critical delivery (normal tool waiting, a single transient timeout, or a valid negative research finding under an approved protocol is not plan failure). Halt further attempts on the failing branch while preserving active handles/ownership and continuing independent approved work.

## 2. Audit the whole objective against evidence

Separate user-mandated objectives, deliverables, hard constraints, permissions, and budgets (which only the user can relax) from methods and sequencing chosen by the prior plan:

| Review area | Required question |
| --- | --- |
| Outcome and critical path | What remains unaccepted, which dependency controls delivery, and where does the blocker propagate? |
| Feasibility | Do actual inputs, tools, resources, and permissions support the method, and which decisive premise was tested too late? |
| Execution and organization | Is the root cause a code defect, an invalid method, an external blocker, or over-decomposition/local churn? |
| Evidence and acceptance | What is established vs refuted vs untested, and do current checks test the real objective? |
| Scientific/data validity | Do provenance, independent units, assumptions, and domain failure modes still support downstream use? |
| Existing results | Which outputs remain valid for reuse and which dependents must be invalidated and re-verified? |

Use [outcome-oriented work](outcome-oriented-work.md) to pick a single discriminating check when competing explanations remain.

## 3. Choose the smallest adequate response

Map each lesson (`factual source → prior assumption → root cause → concrete plan change → verification check`) and pick the lightest sufficient action:

- **Continue** the approved route if viable and yielding discriminating evidence.
- **Repair or reprioritize locally** via normal retry/`rework` when methods and acceptance remain valid.
- **Author a complete replacement Harness** when feasibility, primary methods, or dependency topology must change.
- **Escalate an irreducible conflict** to the user with decisive evidence and minimal options when goals and hard constraints cannot be jointly satisfied.

## 4. Prepare, seal, and review the replacement

1. **Archive & settle live runs first:** Follow [runtime revision guards](runtime.md#plan-revision-after-self-audit)—save a readable copy of the prior plan outside the live reviewed set, close ended runs on the original controller, and settle all closed eligible-`ok` obligations via acceptance or explicit `rework` (if termination is unknown or approval is lost, leave live bound files untouched and present any draft replacement explicitly unsealed).
2. **Author the full replacement ([authoring](authoring.md)):** Keep the same `taskId`, increment `revision`, and include: (a) retention of every user objective/hard constraint, (b) exact assumption/method/dependency changes tied to lessons, (c) justified evidence reuse vs invalidated dependents, and (d) the updated critical path placing the earliest potentially refuting check before dependent work.
3. **Seal & obtain human approval:** Run `refs` and `prepare-review` to seal the new digest (or keep full prior/new texts in chat for session-only work) and await direct final-human approval before `context` → `begin`.
