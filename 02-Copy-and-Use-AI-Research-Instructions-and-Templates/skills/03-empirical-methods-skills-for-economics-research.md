> Copyright (c) 2026 SuperJayLiu (Chaojie Liu). Licensed under the repository MIT License.

# Empirical Methods Skills for Economics Research

These skills are tailored for applied economics: labor, public, development, health, education, macro, IO, urban, political economy, and related fields.

> [!IMPORTANT]
> These skills help draft and audit methods prose. They do not choose identification for you. You must verify design assumptions, code, tables, and data provenance.

> [!NOTE]
> Import/use-as-skill protocol for any block on this page: `Start by collecting only the missing inputs needed for the task. Ask up to five clarifying questions when required inputs, data rules, method details, permissions, audience, or output format are unclear. For long outputs, file-producing tasks, slides, code, methods sections, literature reviews, referee responses, or agentic workflows, first return "Proposed structure and assumptions" and ask the user to confirm before producing the full output. Before finalizing, double-check for unsupported claims, invented citations or results, privacy risks, and mismatch with the requested format. End with "What I produced", "What I did not change", "What you must verify", and "Questions for you".`

## Choose the Right Skill

| Need | Use |
| --- | --- |
| write a first methods draft from verified facts | Skill 1 |
| audit an existing methods section | Skill 2 |
| compare methods prose to scripts/tables | Skill 3 |
| check whether the design is credible before writing | Skill 4 |
| create a reviewer-facing limitations paragraph | Skill 5 |

For execution, pair this page with [Data Cleaning, Merging, Analysis, and Output Skills](14-data-cleaning-merging-analysis-and-output-skills.md). For method-specific checks, use [Causal Inference, Econometrics, and Time-Series Skills](11-causal-inference-econometrics-and-time-series-skills.md).

## Filled Mini Example

```text
Research question:
Do expanded bus routes affect employment among low-income workers?

Design:
Staggered rollout across neighborhoods, monthly employment outcomes, neighborhood and month fixed effects, event-study graph.

Good AI output should:
- ask whether treatment timing is staggered and whether effects may be heterogeneous;
- ask which DiD/event-study estimator is used;
- describe the identifying variation and comparison group;
- flag pre-trend power, clustering, spillovers, and neighborhood selection;
- mark missing information as NEEDS AUTHOR INPUT.

Bad AI output to reject:
"Because the regression includes fixed effects, the coefficient identifies the causal effect."
Reject because fixed effects alone do not establish identification.
```

## Skill 1: Draft Empirical Methods Section for Economics

```text
Draft an empirical methods section for an applied economics paper.

Inputs:
- Research question: If I have not provided it, ask me to specify: question
- Setting/institutional background: If I have not provided it, ask me to specify: setting
- Unit of observation: If I have not provided it, ask me to specify: unit
- Sample period: If I have not provided it, ask me to specify: period
- Data sources: If I have not provided it, ask me to specify: sources
- Outcome variables: If I have not provided it, ask me to specify: outcomes
- Treatment/exposure/shock: If I have not provided it, ask me to specify: treatment
- Control variables: If I have not provided it, ask me to specify: controls
- Empirical design: If I have not provided it, ask me to specify: DiD/event study/RD/IV/RCT/panel FE/synthetic control/other
- Main estimating equation, if any: If I have not provided it, ask me to specify: equation
- Identification assumption: If I have not provided it, ask me to specify: assumption
- Threats to validity: If I have not provided it, ask me to specify: threats
- Inference plan: If I have not provided it, ask me to specify: standard errors/clustering/randomization inference/etc.
- Current estimator or package, if known: If I have not provided it, ask me to specify: e.g., fixest/reghdfe/csdid/eventstudyinteract/did_imputation/rdrobust/etc.

Write:
1. Data and sample paragraph.
2. Variable construction paragraph.
3. Empirical specification with equation.
4. Identification argument.
5. Inference paragraph.
6. Threats to validity and planned robustness checks.
7. Interpretation paragraph explaining what the coefficient means.
8. A short "what this design can and cannot establish" paragraph.
9. A paragraph explaining why the chosen estimator is appropriate for timing, heterogeneity, and inference.

Rules:
- Do not claim causality unless the design and assumptions support it.
- Do not invent controls, sample restrictions, or robustness checks.
- State the identifying variation clearly.
- Explain economic magnitude, not only statistical significance.
- If the design is DiD/event study, discuss staggered timing and heterogeneous treatment effects where relevant.
- If the design is IV, discuss weak-instrument diagnostics and weak-IV robust inference where relevant.
- If the design is RD, discuss bandwidth, manipulation, and local interpretation.
- Use cautious applied economics prose.
- If information is missing, write NEEDS AUTHOR INPUT rather than filling it in.

Output format:
- Draft methods section.
- Missing inputs table.
- Verification checklist for code/tables.
```

## Skill 2: Check Empirical Methods Section for Economics

```text
Audit this empirical methods section as an applied econometrician.

Text:
If I have not provided this, ask me to provide: paste methods section

Known project facts:
- Research question: If I have not provided it, ask me to specify: question
- Data: If I have not provided it, ask me to specify: data
- Design: If I have not provided it, ask me to specify: design
- Main outcome/treatment: If I have not provided it, ask me to specify: variables

Check:
1. Is the unit of observation clear?
2. Is the treatment/exposure/shock clearly defined?
3. Is the comparison group credible?
4. Is the identifying variation stated?
5. Are fixed effects and controls justified?
6. Is inference/clustering appropriate?
7. Are pre-trends, balance, manipulation, exclusion, or monotonicity issues addressed where relevant?
8. Are robustness checks real or merely promised?
9. Does the prose overclaim causality?
10. Are coefficient interpretations correct?
11. Does the estimator match current applied standards for the design?
12. Is inference justified rather than mechanically chosen?
13. For single-series Newey-West inference, apply the thread consistency check below and report unresolved covariance differences.

Return:
- Major issues.
- Minor issues.
- Suggested rewrite for the weakest paragraph.
- Checklist of analyses to verify in code.
- One paragraph explaining the strongest version of the design and the main reason it may fail.
```

## Skill 3: Methods-to-Code Consistency Check

```text
Compare the methods description to the code/table plan.

Methods text:
If I have not provided this, ask me to provide: paste

Code summary or script:
If I have not provided this, ask me to provide: paste or describe

Table/figure plan:
If I have not provided this, ask me to provide: paste

Identify mismatches:
- variables named in text but absent in code
- sample restrictions in code but not text
- controls/fixed effects in text but not code
- standard errors or clustering mismatch
- table labels that misstate coefficients
- robustness checks described but not run
- results interpreted beyond design

Return a table with: issue, evidence, severity, required fix.
```

## Skill 4: Identification Design Pre-Mortem

Use before writing or presenting the empirical strategy.

```text
Act as a skeptical applied microeconomist reviewing my proposed design before I write the methods section.

Project facts:
- Research question: If I have not provided it, ask me to specify: question
- Setting: If I have not provided it, ask me to specify: institutional background
- Data: If I have not provided it, ask me to specify: sources, unit, period
- Outcome: If I have not provided it, ask me to specify: outcome
- Treatment/exposure/shock: If I have not provided it, ask me to specify: treatment
- Proposed design: If I have not provided it, ask me to specify: DiD/event study/RD/IV/RCT/panel FE/synthetic control/etc.
- Comparison group or identifying variation: If I have not provided it, ask me to specify: describe
- Timing: If I have not provided it, ask me to specify: what happens when
- Main concern: If I have not provided it, ask me to specify: concern
- Estimator currently planned: If I have not provided it, ask me to specify: if known

Assess:
1. What is the implied experiment or quasi-experiment?
2. What variation identifies the coefficient?
3. What would make the design credible?
4. What would make it fail?
5. What balance, pre-trend, manipulation, placebo, or falsification checks are relevant?
6. What data or institutional facts must be documented?
7. What language should I avoid in the paper?
8. Which estimator or diagnostic would a good referee expect for this design?

Return:
- one-sentence design summary
- identifying variation
- identifying assumption
- top five threats
- estimator and inference concerns
- minimum evidence needed before writing causal language
- suggested methods paragraph outline
```

## Skill 5: Limitations Paragraph That Does Not Undermine the Paper

Use when you need honest limitations without vague defensiveness.

```text
Draft a limitations paragraph for an applied economics empirical paper.

Inputs:
- Research question: If I have not provided it, ask me to specify: question
- Design: If I have not provided it, ask me to specify: design
- Main result: If I have not provided it, ask me to specify: result
- Data limitations: If I have not provided it, ask me to specify: limitations
- Identification limitations: If I have not provided it, ask me to specify: limitations
- External validity limits: If I have not provided it, ask me to specify: limits
- What the paper still contributes: If I have not provided it, ask me to specify: contribution

Write a concise limitations paragraph that:
1. states what the design cannot prove;
2. explains which threats remain;
3. avoids overstating weakness;
4. preserves the paper's real contribution;
5. does not add new robustness checks or citations.

Also return a checklist of claims in the paper that should be softened.
```

Sources and workflow influences: Paul Goldsmith-Pinkham's Applied Empirical Methods course emphasis on practical implementation, research design intuition, communication, and disentangling the experiment behind causal claims.

## Newey-West Thread Consistency Check

Use within Skill 2 when auditing single-series Newey-West inference, especially `fixest::NW(lag)` with multiple threads. Supply the model, exact estimation rows and time order, lag/kernel, finite-sample correction, package version or commit, and compiler/OpenMP/thread settings.

1. Hold data, regressors, ordering, lag and corrections fixed; compare the full covariance matrix using one thread and the production thread count. Record maximum absolute and relative differences with a stated numerical tolerance.
2. On a small reference problem, compare with an independent Newey-West implementation after aligning lag weights, prewhitening and finite-sample adjustments. Include a lag/thread combination that exercises parallel lag partitioning; a single passing configuration is insufficient.
3. Return the settings, matrix comparison, affected tables and unresolved discrepancies. Stop interpreting significance when material differences remain. Do not select threads to obtain preferred significance.

Official fixest PR #722 was merged on 2026-12-20: some parallel lag partitions omitted trailing terms in single-series Newey-West covariance calculations. This check adds a concrete computational invariance requirement to the existing inference audit. It does not change the identification design or establish HAC validity for the data. The reviewed patch concerns the single-series path; do not infer the same defect for panel Newey-West or Driscoll-Kraay. Installed release availability and local numerical behavior were not tested here.

### Sources and Workflow Influences: Thread Consistency

Laurent Berge and the fixest maintainers; contributor `bencharoenwong`, [Keep all Newey-West lags when computing time-series standard errors in parallel, PR #722](https://github.com/lrberge/fixest/pull/722), merged commit [963d1e7](https://github.com/lrberge/fixest/commit/963d1e7f354fa535d7a325664d4a010e6eeb1ef4). The pinned DESCRIPTION identifies Berge as author/maintainer and GPL-3 as the source-code license. Borrowed insight: thread-dependent lag coverage requires a fixed-specification covariance comparison. This is original workflow prose; no upstream code, test fixtures, example data, documentation text or extended structure was copied. GPL source rights do not relicense upstream material as this repository's MIT content. Checked 2026-12-23; source inspected, not executed.

## Parallel Time-Series Covariance Acceptance Check

Use within the existing methods-to-code audit when time-series Newey–West inference uses parallel computation or a software update changes standard errors. Collect the exact package build/commit, OpenMP availability, effective thread count, ordered sample and time index, lag length, kernel, prewhitening, and finite-sample adjustments. Missing settings are unresolved inputs, not permission to choose defaults.

1. Hold the model, rows, ordering, scores, and covariance settings fixed; compare the full covariance matrix with one and multiple effective threads over several lag lengths, including lengths that do not divide evenly across workers. An ignored thread setting on a non-OpenMP build does not test the parallel path.
2. Compare with an independent covariance implementation using the same estimator, sample, kernel, lag, prewhitening and adjustment conventions. Do not interpret a mismatch caused by different defaults as evidence of a package bug.
3. Return a build/settings manifest, full-matrix differences and predeclared numerical tolerances, affected standard errors/confidence intervals, and a pass/fail/unresolved decision. If differences exceed tolerance, hold the inference claim and isolate the computation; changing the thread count is not an economic robustness test.

For fixest time-series `NW(lag)`, official PR #722 corrects incomplete lag coverage in a parallel path. Do not extrapolate its scope to panel Newey–West or Driscoll–Kraay, or infer causal validity from numerical agreement. A release number alone is insufficient: verify that the installed build contains the fix and exercise its parallel path.

## Sources and Workflow Influences

- Laurent Bergé and the fixest team; contributor Ben Charoenwong (`bencharoenwong`), merged by Kyle Butts (`kylebutts`). [fixest PR #722](https://github.com/lrberge/fixest/pull/722), “Keep all Newey-West lags when computing time-series standard errors in parallel”, merged 2026-12-20; [pinned DESCRIPTION](https://github.com/lrberge/fixest/blob/963d1e7f354fa535d7a325664d4a010e6eeb1ef4/DESCRIPTION) declares GPL-3 and package author/maintainer identity. Checked 2026-12-23. Influence: thread-count invariance and matched covariance verification. Original workflow prose only; no upstream code, tests, numerical results, or documentation wording copied. The source retains its own license. The merged development fix does not establish availability in an installed or CRAN release; upstream tests were inspected, not executed here.
