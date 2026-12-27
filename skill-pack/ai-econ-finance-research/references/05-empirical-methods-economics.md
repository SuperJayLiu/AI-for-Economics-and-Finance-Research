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

## RD Zero-Weight Sample Audit

Use within the existing methods-to-code audit when an RD fit uses observation weights with zeros, especially after a package update or when automatic bandwidths differ between implementations. This check concerns software/sample consistency; it does not validate the causal design.

Collect the exact package build/commit, raw row identifiers, missing-value and subset rules, cutoff, observation weights, covariates, fuzzy treatment and clusters if used, polynomial orders, kernel, bandwidth selector, mass-point handling and support-floor settings. Preserve all aligned arrays; do not replace nonconstant positive weights with ones.

1. Record the eligible rows and the positive observation-weight subset before pilot bandwidths, support counts and nearest-neighbor tie handling. Distinguish observation weights from kernel weights: a zero kernel weight outside a chosen window is a different object. Negative or nonfinite weights require the documented validation rule; do not silently repair them. If no eligible positive weights remain, stop with an input failure.
2. Compare the original weighted call with a second call that explicitly removes zero observation-weight rows, retaining the same remaining weights and aligned variables. For binary weights only, the retained weights may be omitted because they are all one. Hold every other option fixed and exercise automatic bandwidth selection, not only a fixed-bandwidth fit.
3. Check left/right sample counts, distinct support, selected estimation and bias bandwidths, coefficients and standard errors for both the selector and estimator where available. Include tied running-variable values, a subset and nonconstant positive weights in a small controlled case. Match covariance conventions across languages before attributing differences to a bug.
4. Return the version/settings and row manifest, comparison table, declared tolerances, and pass/fail/unresolved status. Material discrepancies block inference claims until traced. Agreement does not establish RD identification, nor does it imply equality between conventional and robust bias-corrected inference.

### Sources and Workflow Influences: RD Weighted Samples

Sebastian Calonico, Matias D. Cattaneo, Max H. Farrell and Rocio Titiunik; rdpackages/rdrobust, [“Exclude zero weights before bandwidth selection in R and Python”](https://github.com/rdpackages/rdrobust/commit/5e903a341a4ce61fdb867723eaacd3ef28dde2c3), committed 2026-12-22. [Pinned LICENSE](https://github.com/rdpackages/rdrobust/blob/614871821c1001b2e21271e5331f24be3fd7fc9a/LICENSE.md) and [DESCRIPTION](https://github.com/rdpackages/rdrobust/blob/614871821c1001b2e21271e5331f24be3fd7fc9a/R/rdrobust/DESCRIPTION) identify GPL-3 and the authors. Checked 2026-12-26. Influence: audit the effective weighted sample before automatic bandwidth selection, then compare with explicit deletion. This is original workflow prose; no upstream code, tests, fixtures, manual wording, figures or extended structure copied. Source assets retain GPL-3; no package installation, upstream test execution or distribution-channel availability is certified.
