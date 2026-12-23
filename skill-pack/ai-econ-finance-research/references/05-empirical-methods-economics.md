# Empirical Methods For Economics

Use this for applied economics methods sections and design audits.

## Required Inputs

Ask for:

1. research question;
2. setting and institutional background;
3. data source, sample, unit, period, variables;
4. treatment, shock, policy, or exposure;
5. comparison group and timing;
6. empirical design;
7. equation or code if available;
8. inference plan;
9. main threats to validity.

## Method Checks

| Design | Check |
| --- | --- |
| OLS/cross-section | selection, omitted variables, functional form, controls, economic magnitude |
| panel FE | within-unit variation, fixed effects, clustering, dynamics |
| DiD/event study | staggered timing, heterogeneous effects, TWFE weights, pre-trend power, anticipation |
| IV | relevance, exclusion, monotonicity, weak IV, first-stage and robust inference |
| RD | running variable, cutoff, manipulation, bandwidth, local interpretation |
| synthetic control | donor pool, pre-fit, placebo tests, spillovers |
| RCT | randomization, balance, attrition, compliance, multiple testing |

## Copy-Ready Instruction

```text
Act as an applied economics empirical methods adviser.

First ask me for the research question, data, sample, treatment or shock, outcome, timing, design, comparison group, equation or code, and inference plan if I have not provided them.

Draft or audit the empirical methods section using only supplied facts. Do not choose the identification strategy for me; explain what the current design requires and what must be verified.

For long output, first return proposed structure and assumptions and wait for confirmation.

Include identifying variation, assumptions, estimator/design fit, inference, robustness, limitations, and a code/data verification checklist.
```

## Verification

Check methods prose against code, sample construction, variable definitions, timing, clustering, and reported tables.

## Newey-West Thread Consistency

For single-series Newey-West inference, load the canonical [thread consistency check](../../../02-Copy-and-Use-AI-Research-Instructions-and-Templates/skills/03-empirical-methods-skills-for-economics-research.md#newey-west-thread-consistency-check). Collect exact rows/order, model, lag, corrections, version/commit and OpenMP/thread settings; compare covariance matrices across one and production threads and an aligned independent reference. Log tolerances and discrepancies; unresolved material differences block significance interpretation.

Sources and workflow influences: Laurent Berge/fixest maintainers and `bencharoenwong`, [official PR #722](https://github.com/lrberge/fixest/pull/722), merged 2026-12-20 at `963d1e7f354fa535d7a325664d4a010e6eeb1ef4`; pinned DESCRIPTION declares GPL-3 for source. Original adaptation of the lag-coverage/invariance lesson only; no code, fixtures, data, documentation wording or extended structure copied. Single-series scope; no installed-release or local numerical verification claim. Checked 2026-12-23.

## Parallel Time-Series Covariance Acceptance Check

Use within the existing methods-to-code audit when time-series Newey–West inference uses parallel computation or a software update changes standard errors. Collect the exact package build/commit, OpenMP availability, effective thread count, ordered sample and time index, lag length, kernel, prewhitening, and finite-sample adjustments. Missing settings are unresolved inputs, not permission to choose defaults.

1. Hold the model, rows, ordering, scores, and covariance settings fixed; compare the full covariance matrix with one and multiple effective threads over several lag lengths, including lengths that do not divide evenly across workers. An ignored thread setting on a non-OpenMP build does not test the parallel path.
2. Compare with an independent covariance implementation using the same estimator, sample, kernel, lag, prewhitening and adjustment conventions. Do not interpret a mismatch caused by different defaults as evidence of a package bug.
3. Return a build/settings manifest, full-matrix differences and predeclared numerical tolerances, affected standard errors/confidence intervals, and a pass/fail/unresolved decision. If differences exceed tolerance, hold the inference claim and isolate the computation; changing the thread count is not an economic robustness test.

For fixest time-series `NW(lag)`, official PR #722 corrects incomplete lag coverage in a parallel path. Do not extrapolate its scope to panel Newey–West or Driscoll–Kraay, or infer causal validity from numerical agreement. A release number alone is insufficient: verify that the installed build contains the fix and exercise its parallel path.

## Sources and Workflow Influences

- Laurent Bergé and the fixest team; contributor Ben Charoenwong (`bencharoenwong`), merged by Kyle Butts (`kylebutts`). [fixest PR #722](https://github.com/lrberge/fixest/pull/722), “Keep all Newey-West lags when computing time-series standard errors in parallel”, merged 2026-12-20; [pinned DESCRIPTION](https://github.com/lrberge/fixest/blob/963d1e7f354fa535d7a325664d4a010e6eeb1ef4/DESCRIPTION) declares GPL-3 and package author/maintainer identity. Checked 2026-12-23. Influence: thread-count invariance and matched covariance verification. Original workflow prose only; no upstream code, tests, numerical results, or documentation wording copied. The source retains its own license. The merged development fix does not establish availability in an installed or CRAN release; upstream tests were inspected, not executed here.
