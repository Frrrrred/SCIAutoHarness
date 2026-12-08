# Research: study types, phase methods and evidence boundaries

Use this reference to plan and review scientific tasks alongside applicable host skills (research design, computing, statistics, literature, figures, writing). Invoking a check matters; merely naming a skill provides no validity guarantee.

## Identify the research type and question first

| Type | Main evidence and planning | Conditional requirements |
|---|---|---|
| Empirical, interventional or observational research | Population, units, design, measurements, sources, estimand and uncertainty | State actual controls, confounding, replication, nesting, randomization and blinding without inventing absent design features |
| Prediction or machine learning | Prediction target, intended evaluation use, sample dependence, splitting and tuning, baselines and generalization | Isolate independent units (patients, batches, time windows); fit preprocessing, imputation, feature selection and tuning strictly inside training folds |
| Theory or proofs | Definitions, assumptions, propositions, proof dependencies, counterexamples and applicability | Focus acceptance on logical derivations and boundary assumptions without fabricating sample sizes or training splits |
| Qualitative, synthesis or literature research | Question, material scope, source and selection rules, coding or synthesis methods, counterevidence and interpretive limits | Omit statistical power or model-training templates when outside the method |
| Numerical or computational reproduction | Fixed versions and protocols, reference values, algorithm and arithmetic checks, clean reruns and deviations | Distinguish unnormalized one-step local error from fixed-interval global error: for smooth solutions under stability, global order `p` typically implies one-step local error `O(h^(p+1))` (state explicitly if divided by `h`). Reproduction is not a new discovery claim |

Select constraints from the actual scientific question (types may overlap). Unresolved protocol unknowns block dependent phases; if a standard item is genuinely inapplicable, state `"Not applicable"`, the concrete reason, and the alternative acceptance evidence.

## Material integrity and parameter provenance

- **Source & data lineage:** Before dependent analysis, verify source provenance, subject/sample identifiers, physical units, licenses, and field mappings. Record data versions or checksums and preserve raw originals untouched. Never fabricate observations or silently alter values, labels, or linkage keys.
- **Explicit derived versions:** Implement exclusions, corrections, and justified imputations as distinct versioned outputs with explicit methods, affected scope, and preserved source mappings under approved rules.
- **Parameter & seed rationale:** Record source locations or selection rationale for conclusion- and reproducibility-relevant parameters, random seeds, and thresholds before execution (openly state heuristic or exploratory choices rather than inventing literature support). Content hashes track file versions, not source authenticity or scientific correctness.

## Whole-task and phase planning

1. **Consistent estimand & horizon binding:** Align population, independent unit (`n` — never conflate cells, reads, fields of view, or repeated measures from one subject with independent `n`), outcome, scale, time origin, information-availability cutoff, and prediction horizon across the contract, phase docs, protocols, and acceptance. Keep exploratory horizons labeled as extensions rather than pooling or replacing the primary objective.
2. **Domain-faithful estimates & Monte Carlo uncertainty:** Allow finite negative or near-zero effect estimates where mathematically valid while checking positivity/finiteness of variances and standard errors. For Monte Carlo replicate quantity `Z` across `m` independent valid replicates with sample variance `s_Z²`, compute `MCSE = sqrt(s_Z² / m)` (distinguishing variance of the mean `s_Z² / m` from standard error; for MSE set `Z` to squared error, and propagate transformations explicitly for RMSE). Verify uncertainty formulas dimensionally and numerically before sealing.
3. **Mechanism-specific missingness (when simulated):** Calibrate each mechanism with its own equation. For target marginal missingness `p` (`M=1`), `MCAR` uses constant probability `p` (logit intercept `a = log(p/(1-p))` with no covariate term); `MAR`/`MNAR` with `logit Pr(M=1|V) = a + bV` solve `E[expit(a + bV)] = p` over the generating distribution of observed (`MAR`) or unobserved (`MNAR`) `V`, distinguishing target `p` from realized finite-sample rates.
4. **Formal proof obligations (when theoretical):** Assign every mandatory proposition a producing task, declared proof file, and substantive verification checking definitions, quantifiers, assumptions, full derivations, and boundary counterexamples before downstream claims or manuscript sections consume it.

### Computational artifact chain in the contract

In `format="sciautoharness"`, `schemaVersion=1`, every `deliverables[].path` binds an **ordinary file** (directories organize files and are rejected as output targets; a `README`, manifest, or figure index binds only itself, not the underlying data, code, or images). Declare required loose files individually with a single producing task, or bundle them into a **real archive** (`.zip`/`.tar.gz`) produced and verified before first downstream consumption (see [Artifact files and archives](artifact-examples.md)).

Declare planned paths, producer tasks, and acceptance upfront even for data or code not yet acquired/generated, and count implementation checks, pilots, and main runs together in the computational budget:

| Producer and verified prerequisites | Illustrative planned artifacts | Acceptance and consumers |
|---|---|---|
| Source acquisition and preparation, after source and design checks | `raw-data`: `data/raw.csv`; `metadata`: `data/metadata.json`; `clean-data`: `data/analysis.csv`; `prep-code`: `code/prepare.R` | Lawful source, fields, physical and independent units, exclusion trail and executable preparation agree; analysis depends on this task |
| Analysis or prediction, after accepted prepared data | `analysis-code`: `code/analyze.R`; `config`: `config/analysis.json`; `estimates`: `results/estimates.csv`; `predictions`: `results/predictions.csv` | Runnable code and configuration, estimates, intervals and diagnostics, fold-specific prediction processing and traceable saved predictions; figures and text depend on this task |
| Simulation implementation checks, after frozen design | `sim-code`: `code/simulate.R`; `scenarios`: `config/scenarios.json`; `checks`: `results/implementation-checks.json` | Check truth, data-generating process, missingness rate, pooling formulas and random streams; pilot depends on this task |
| Pilot, after implementation checks | `pilot-results`: `results/pilot.csv`; `pilot-gate`: `results/pilot-gate.json` | Correctness, failures, runtime and total budget determine whether main simulation may proceed; main simulation `dependsOn` pilot |
| Main simulation, after a verified pilot | `replicates`: `results/replicates.csv`; `summary`: `results/summary.csv` | Fixed scenarios and replicates, failure records, metrics and MCSE; figures and text depend on this task |
| Figures, writing and reproduction, after verified results | `figures`: `figures/main.png`; `manuscript`: `paper/manuscript.md`; `rerun`: `code/reproduce.R`; `environment`: `repro/environment.json` | Actual images agree with tables, units, `n`, intervals and code; claims match evidence and clean reruns pass |

## Changes, release checks and negative results

- **Approved iteration vs re-review:** Supplementing source locations, parameter rationale, or run evidence without altering reviewed specs, inputs, methods, permissions, budgets, or acceptance continues under existing approval. Changing immutable inputs, endpoints, exclusions, splits, models, or reviewed protocols invalidates downstream digests and requires a revised complete review. Freeze accepted phase outputs rather than writing run state back into spec files.
- **Scientific release gates:** At producer-consumer boundaries, check domain and data failure modes even when numerical/exit gates pass, recording checked objects, evidence locations, anomalies, uncertainty, and release/block reasons. Invalidate and re-accept downstream results after any upstream correction.
- **Honest scientific outcomes:** Distinguish primary vs exploratory endpoints, effect sizes/intervals, multiplicity, and reviewer independence (same-context AI check vs independent calculation vs external reproduction). Preserve null, negative, opposite, or unstable findings—nonsignificance does not prove zero effect, significance does not prove causation, and models/thresholds/data must never be tuned post hoc to chase positive results. Classify failures into code/numerical bugs, data defects, invalid assumptions, or genuine counterevidence, and report the next discriminating check.
