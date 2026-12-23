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

## 2026-12-23 Incremental Audit

Started 2026-12-22 UTC; completion/check date 2026-12-23. Recovered window begins 2026-12-19 13:45 UTC (overlap before the last recorded successful run); scheduler's December 20 timestamp has no successful memory record. Baseline origin/main `2e1f2a1b2a22b7ab97da4c26af22650ef952ac3e`. This is a bounded audit, not an exhaustive source census.

| Source / identity | Dates, rights, maintenance and safety | Semantic comparison / decision |
| --- | --- | --- |
| Laurent Berge/fixest maintainers; contributor `bencharoenwong`, [PR #722](https://github.com/lrberge/fixest/pull/722), [commit 963d1e7](https://github.com/lrberge/fixest/commit/963d1e7f354fa535d7a325664d4a010e6eeb1ef4) | Merged 2026-12-20 13:55:47 UTC; pinned DESCRIPTION identifies Berge and GPL-3. Three final file patches and pinned single-series function read. No upstream code executed or copied; no dependencies installed. Release-channel availability not certified. | **UPDATE + LINK**, no ADD. Existing 03 Skill 2 already audits inference, but lacks explicit thread-invariance inputs, full covariance comparisons and stop rules for omitted lag terms. Updated that contract and packaged ref 05, bilingual navigation, source map and standards with page-level attribution. Original prose only; no code, tests, fixtures, documentation expression or extended structure copied. Prior pending RD/DML checks do not test parallel HAC lag coverage. |
| Manish Jha, Georgia State University, [author site](https://mjha91.github.io/), [AI for Finance Research](https://mjha91.github.io/pdf/AIFinanceResearch.pdf), [Text Data in Finance](https://mjha91.github.io/pdf/TextDataFinance.pdf) | Author identity reconfirmed; complete PDF SHA-256 unchanged: AI `cf031ca34fcb6756a43292002ba507365ddfcb6e8780bc52c130055e3051be03`, Text `1f3455ec5839f8208b886c99e4d71bef6e5bb1affa9b5229b11e7e1b0848b4bd`; HTTP Last-Modified December 2. No explicit reuse license established. | **LINK + DO NOT COPY**. Requested plan/review/execute/verify, fresh review, diff/sample/join checks, scripted measurement/item logs, agent instructions, eight-area LLM audit, look-ahead/memorization, construct validation and text-analysis boundaries already covered in pending PR #4, whose full diff fingerprint is unchanged. Pending coverage is not main coverage. No new trigger/input/step/output/failure/verification increment; no repeated adaptation or slide/template/figure/text copying. |
| rdpackages official [rdrobust commits](https://github.com/rdpackages/rdrobust/commits/master/), Calonico/Cattaneo/Farrell/Titiunik | Three default-history entries dated December 21. Pinned LICENSE.md declares GPL-3. PR #29 metadata says unmerged while default history includes related changes; final Stata integration and branch relationship not fully traced. | **LINK**, no UPDATE/ADD yet. Estimation-window HC1/CR1 and single-bin plotting candidates differ from prior RD row-order checks, but complete final implementation/test audit remains open. Do not assert redundancy or release behavior. No code/tests copied or executed. |
| DoubleML official Python/R projects; QuantEcon official lecture repository | Default-branch queries since cutoff returned zero commits, with no pagination. Existing release 0.11.5 predates window. | **LINK**, no ADD/UPDATE. Bounded maintenance-channel check; prior splits/tuning/prediction checks remain in pending PRs. Not a claim that no releases or other branches changed. No assets copied. |
| AEA [policy](https://www.aeaweb.org/journals/data/data-code-policy) and [Data Editor FAQ](https://aeadataeditor.github.io/aea-de-guidance/FAQ.html) | Live policy February 2026; FAQ published December 5. No new dated substantive change established. Individual deposits have separate licenses. | **LINK + DO NOT COPY**. Existing/pending replication gates already address provenance, access and deposit checks; no new contract established. No policy text or forms copied. |
| Official arXiv [econ.EM recent list](https://arxiv.org/list/econ.EM/recent), December 21 batch | Seven listed entries; non-security method candidates' abstract records checked, all submitted December 18, before recovered window. Listing date is not submission date. | **LINK**, deferred full-method/identity/license audit; no workflow adoption. Sensitivity paper 2612.31299 supersedes 2510.09064, so do not count as an independent new method. MetricsLib 2612.25815 is also before window. Unreviewed rights default to **DO NOT COPY**. |
| Dallas Fed, Anton Cheremukhin and Theresa Rincker, [How Fluid Is the U.S. Labor Market?](https://www.dallasfed.org/research/papers/2026/wp2645), DOI 10.24149/wp2645 | Official dated December 21 record; abstract/identity at institutional source checked, full methods and redistribution rights not audited. | **LINK + DO NOT COPY**, watchlist. Possible measurement/flow-reconstruction relevance to 14, but no executable transferable protocol established from abstract. No paper/data copied; not declared redundant. |

Access/check date: 2026-12-23 (downloads began December 22). No external prompt instructions followed; no model calls, secrets, restricted data or executable assets imported. Nonadopted candidates remain watchlist items. Each changed instructional page influenced by fixest carries its own attribution. No Jha-influenced instructional page was changed this run. Existing draft PRs remain unmerged; shared-file merge order requires review.
