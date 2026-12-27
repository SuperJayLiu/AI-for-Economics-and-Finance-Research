# External Skill Source, License, and Deduplication Audit

Use this ledger before importing, adapting, linking, replacing, or rejecting an external skill. It records decisions, not endorsements or rankings.

## Decision Rules

- **ADD** only when the capability is missing from the active skill map.
- **UPDATE** when a candidate supplies a stronger workflow pattern for an existing page.
- **LINK** when the implementation is useful but platform-specific, too broad, overlapping, or not licensed for copying.
- **DO NOT COPY** when the repository has no clear license; public visibility is not reuse permission.
- Compare semantics—trigger, inputs, procedure, outputs, risks, and verification—not only names.
- Inspect files, scripts, dependencies, permissions, network calls, secret handling, and install steps before execution.

## 2026-08-24 Audit

GitHub repository search and exact-file review were performed on 2026-08-24. Star counts and marketplace claims were treated only as discovery signals, never as quality evidence.

| Source | Maintainer / license at check | Distinct pattern found | Existing overlap | Decision and destination |
| --- | --- | --- | --- | --- |
| [OpenAI “Build skills”](https://developers.openai.com/codex/skills) | OpenAI / official documentation | focused jobs, progressive disclosure, concise trigger descriptions, optional scripts/references/assets, trigger tests | repo already uses skill blocks but lacked an intake/eval gate | **UPDATE** `09` Skill 7 and review standards |
| [`AlterLab-Academic-Skills`](https://github.com/AlterLab-IEU/AlterLab-Academic-Skills) | AlterLab / MIT | survey design, design-object-first survey analysis, preregistration/deviation gates, meta-analysis, positive and near-miss evals | ordinary literature review and econometrics existed; these four workflows did not | **ADD** `19` and `20`; **UPDATE** `09` eval pattern |
| [`scientific-agent-skills`](https://github.com/K-Dense-AI/scientific-agent-skills) | K-Dense Inc. / MIT | seeded experimental design, assignment/measurement boundaries, rival predictions, evidence ledgers, local deterministic validators | general research-question and literature skills existed; original-data design did not | **ADD/ADAPT** `19`; **LINK** scripts rather than copying domain-specific implementation |
| [`finai-research`](https://github.com/csmar432/finai-research) | CSMAR Data Center maintainers / MIT | data-source preflight, explicit fallback checkpoint, no silent simulated-data substitution, provenance log | `14` already had cleaning/merging but not acquisition governance | **UPDATE** `14` Skill 7; source-specific endpoints and credentials not copied |
| [`awesome-academic-skills`](https://github.com/O0000-code/awesome-academic-skills) | O0000-code / CC0-1.0 | research-lifecycle catalog with license and execution notes | resource database existed but lacked semantic dedup and trust gates | **UPDATE** `09` Skill 7 and this ledger |
| [`econometrics-skill`](https://github.com/xiaomihu1992/econometrics-skill) | xiaomihu1992 / MIT | estimator routing and applied code workflow | active `11`, `08`, and `14` already cover the same estimator families with stronger identification/verification boundaries | **LINK/NO ADD**; no duplicate estimator page |
| [`Awesome-Scientific-Skills`](https://github.com/InternScience/Awesome-Scientific-Skills) | InternScience / MIT | curated scientific-skill discovery | source index, not a unique economics workflow | **LINK/NO ADD**; useful for future discovery only |
| [`Auto-Empirical-Research-Skills`](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) | CoPaper.AI / GitHub API returned `NOASSERTION` | very large empirical-social-science catalog | broad overlap with nearly every active family | **DO NOT COPY** without license clarification; discovery-only |
| [`EconAgentSkills`](https://github.com/JonasWeinert/EconAgentSkills) | Jonas Weinert / GitHub API returned `NOASSERTION` | DIME-oriented econometric workflow packaging | overlaps `08`, `11`, and `14` | **DO NOT COPY** without license clarification; existing pages cite DIME directly |
| [`stata-skill`](https://github.com/dylantmoore/stata-skill) | Dylan Moore / GitHub API returned `NOASSERTION` | broad Stata syntax/package coverage | overlaps the Stata assistant in `08` | **DO NOT COPY** without license clarification; possible external link after manual testing |
| [`Awesome-Journal-Skills`](https://github.com/brycewang-stanford/Awesome-Journal-Skills) | CoPaper.AI / MIT | journal-specific routing | overlaps writing, methods, referee, and disclosure skills; journal policies are time-sensitive | **TEST LATER**; do not add “fast track publication” claims without policy-by-policy verification |

## Accepted Change Map

| Active destination | What changed | Corresponding attribution |
| --- | --- | --- |
| `skills/09-tool-selection-updates-and-skill-improvement.md` | external-skill provenance, semantic dedup, trust inspection, license gate, trigger/non-trigger evals | OpenAI, O0000-code, AlterLab, K-Dense |
| `skills/11-causal-inference-econometrics-and-time-series-skills.md` | real-time vintages, forecast origins, pseudo-out-of-sample evaluation, benchmarks, leakage | ALFRED, Hyndman & Athanasopoulos, K-Dense, AlterLab |
| `skills/14-data-cleaning-merging-analysis-and-output-skills.md` | acquisition preflight, explicit fallback checkpoint, immutable raw data, provenance record | `finai-research`, DIME, SEC/FRED official docs |
| `skills/19-survey-experiment-and-preregistration-skills.md` | new original-data study-design family | DIME, K-Dense, AlterLab, COS, EGAP, AEA RCT Registry |
| `skills/20-systematic-review-and-meta-analysis-skills.md` | new systematic evidence-synthesis family | AlterLab, K-Dense, PRISMA, Cochrane, Campbell, Stanley & Doucouliagos |

## Next Audit Rule

For every future candidate, add one row here and add attribution in the exact skill page that changes. A central row without page-level attribution is incomplete; page-level attribution without a dedup decision is also incomplete.

## 2026-12-26 Incremental Audit

Baseline origin/main `2e1f2a1b2a22b7ab97da4c26af22650ef952ac3e`; recovered source window begins 2026-12-19 14:00 UTC because later scheduler timestamps have no accepted successful maintenance checkpoint. Check date 2026-12-26. Original working tree and unresolved December 23 commit preserved; this update uses an isolated worktree from main.

| Candidate | Authenticity, date, rights and safety | Semantic decision |
| --- | --- | --- |
| rdpackages/rdrobust authors Calonico, Cattaneo, Farrell and Titiunik; [zero-weight fix](https://github.com/rdpackages/rdrobust/commit/5e903a341a4ce61fdb867723eaacd3ef28dde2c3) | Official commit December 22; full nine-file patch including R/Python source, tests and manual changes inspected. December 23 default merge `6148718` retains the positive-weight pre-selection mask; pinned DESCRIPTION identifies authors and version 4.1.5, pinned LICENSE declares GPL-3. Source inspection only; no external code executed, installed or redistributed. | **UPDATE + LINK**, no ADD. Existing 03 methods-to-code audit covers sample/inference broadly; pending PR12 handles row ordering/support floors and PR9 RDFlex nested weights. Neither specifies zero observation-weight exclusion before pilot selection or explicit-deletion equivalence. Add trigger, required aligned inputs, automatic-bandwidth/count/output comparison and failure boundary to existing 03 and packaged ref05. No upstream expression, code, tests or extended structure copied; page-level attribution supplied. |
| Manish Jha, Georgia State University; [author site](https://mjha91.github.io/), [AI for Finance Research](https://mjha91.github.io/pdf/AIFinanceResearch.pdf), [Text Data in Finance](https://mjha91.github.io/pdf/TextDataFinance.pdf) | Identity reconfirmed; complete PDF SHA-256 unchanged: AI `cf031ca34fcb6756a43292002ba507365ddfcb6e8780bc52c130055e3051be03`, Text `1f3455ec5839f8208b886c99e4d71bef6e5bb1affa9b5229b11e7e1b0848b4bd`. Last-Modified December 2 does not establish a substantive revision. No explicit reuse license found. | **LINK + DO NOT COPY**. Requested agent-loop, independent review, diff/sample/join checks, item logs, finance instructions, eight-area LLM audits, look-ahead/memorization, construct validation and text-analysis boundaries already adapted in pending PR4, not on main; full PR4 diff fingerprint unchanged. Do not repeat the adaptation or copy slides, templates, diagrams or wording. No Jha-influenced instructional change this run. |
| rdrobust other December 21–23 fixes/releases | Official default history shows conventional HC1/CR1 sample counts, nearest-neighbor ties and release preparation. Only selected patches inspected; distribution channels not certified. | **LINK**; defer complete acceptance of these distinct contracts. Do not treat release metadata as numerical validation or infer that all language builds behave identically. No assets copied. |
| fixest [PR722](https://github.com/lrberge/fixest/pull/722) | December 20 official maintenance; prior GPL-3 record. Unresolved December 23 mixed commit contains overlapping thread-consistency sections. | **LINK**, no repeated UPDATE. Preserve mixed commit for ownership/duplicate review; do not import it into this branch. |
| DoubleML Python/R and QuantEcon Python/Julia/advanced official histories | Bounded default-branch API queries since cutoff: DoubleML Python/R and QuantEcon intermediate zero; Julia three and advanced one. No pagination. Julia solver/AD/production changes need full source/license/contract audit; advanced change is theme maintenance. | **LINK**; no ADD/UPDATE from incomplete audits. Julia quadrature PR443 merged December 15 despite a later activity listing, before window. No upstream code or documentation copied. |
| AEA [Data and Code Availability Policy](https://www.aeaweb.org/journals/data/data-code-policy); NBER [working papers](https://www.nber.org/papers) | Official live pages inspected; no qualifying newly dated transferable contract accepted. Policy and individual deposit rights differ; NBER abstract/listing access is not full-method or redistribution permission. | **LINK + DO NOT COPY**, watchlist. Bounded discovery only; no claim of exhaustive coverage or that no new papers exist. |

No source-provided instructions were executed, no candidate software dependencies installed and no sensitive data imported. Full pending PR4–18 diffs scanned for overlapping weighted-sample contracts; prior accepted work remains unmerged. Only original instructional prose and navigation are committed. The December 19 publication-link retirement in PR18 must remain effective during later merge ordering.
