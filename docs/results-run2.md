# Results of run 2: 1,000 papers (December 2026)

> Every finding of this run is automated. No human checked any of them. A count of findings is not an error rate.

Run 2 used the same swarm as run 1, with the v2 judge and the blind second gate switched on for every tier-A
finding. It ran from 2026-11-30 to 2026-12-01 over 1,000 new open-access papers in ten applied fields.

## What is new in this run, and what is not

- **The method is not new.** It is Casey Handmer's design ("Physics, audited"): a cheap read for breadth, a strong
  model that recomputes with tools, and a blind re-check. Two companies already sell this kind of check to
  publishers and authors: Octym (from Proofig) and ReviewerZero. For p values, statcheck does the same job for free.
- **The paper set is new.** We found no other automated consistency scan of these ten fields. The list has no
  paper in common with BARS (`veg/BARS` `catalog.json`) or with our own run 1. "Not found" is the result of a search,
  not a proof.
- **What is still missing is an accuracy number.** Nobody has published the precision and recall of an LLM statistics
  checker against human labels on applied biomedical papers. We have not either. That number is the next step
  (see "What comes next").

## Selection

The rule is in `selection/run2-rule.md` and the list is `selection/run2-papers.tsv` (1,000 rows: PMCID, DOI,
journal, year, field and our test counts). In short: PMC Open Access, CC BY / BY-NC / BY-NC-ND licence, published on
or after 2025-03-01, a research article that is not a randomised trial, in one of 39 journals, not in BARS or run 1,
not in the Retraction Watch data, and at least 5 statistical tests in the text. Then 100 papers per field, in a fixed
hash order. We saved the list and its sha256 before the first model call.

## Pipeline settings

| stage | model | notes |
|---|---|---|
| explorers | Claude Sonnet 5.5 | the swarm of run 1, 50 papers per batch |
| judge | Claude Sonnet 5.5, v2 prompt | one model for every paper (`swarm/pool.py judge --judge-version v2 --judge-model ...`). On the 40 findings of the strict pass, it kept 15 of 29 good findings at tier A (Opus 5.5 and Fable 5.2: 14), at 35% of their cost. That test was in-sample and ran once. |
| blind second gate | Claude Opus 5.5, matcher Claude Sonnet 5.5 | on every tier-A finding (`swarm/gate.py`), then `swarm/register_v2.py` |

## Counts

| item | value |
|---|---|
| papers explored, judged and gated | 1,000 of 1,000 |
| findings in the register | **1,309 in 526 papers**: tier A 268, tier B 1,041 |
| papers with no finding | 474 |
| tier A after the blind gate | 268 kept (the verifier reproduced each one in code) |
| of those, the verifier's own words say the paper's conclusion still holds | 26 (the number is off, but the judge and the verifier disagree on whether it matters) |
| judge said A, blind gate could not settle it (moved to tier B, "human queue") | 49 |
| judge said A, blind gate rejected it (not counted) | 3 |
| judge said A or B but logged no code check (not counted) | 630 |
| tier-A findings per paper | 0.27 (per batch of 50: 7 to 22, no trend over the run) |

## Cost

All model calls ran through the Claude Code CLI on a Claude subscription. The list price is what the same tokens
would cost on the API.

| stage | calls | input tokens | output tokens | list price |
|---|---|---|---|---|
| explore | 1,454 | 80.3 M | 5.29 M | $190 |
| judge | 636 | 35.3 M | 1.90 M | $71 |
| blind gate | 642 | 15.2 M | 1.10 M | $70 |
| **total** | **2,732** | **130.8 M** | **8.29 M** | **$330** ($0.33 per paper, $0.25 per finding) |

Wall clock: 29.3 hours, with 7 pauses for the subscription's usage limits.

## By field

"Tables not read" counts papers whose tables the tool never saw (see the next section). The last column leaves
those papers out.

| field | papers | findings | tier A | papers with ≥1 tier A | tables not read | papers with ≥1 tier A, tables read |
|---|---|---|---|---|---|---|
| agriculture, food, veterinary | 100 | 115 | 19 | 13 | 38 | 11 of 62 (18%) |
| dentistry, oral health | 100 | 130 | 30 | 21 | 29 | 20 of 71 (28%) |
| ecology, environment | 100 | 74 | 9 | 7 | 29 | 4 of 71 (6%) |
| geriatrics, orthopaedics | 100 | 166 | 35 | 28 | 0 | 28 of 100 (28%) |
| maternal and child health | 100 | 164 | 37 | 27 | 0 | 27 of 100 (27%) |
| medical education | 100 | 141 | 31 | 22 | 0 | 22 of 100 (22%) |
| nursing, public health | 100 | 175 | 38 | 25 | 0 | 25 of 100 (25%) |
| nutrition | 100 | 145 | 26 | 18 | 46 | 15 of 54 (28%) |
| sports, exercise | 100 | 104 | 23 | 20 | 29 | 14 of 71 (20%) |
| wet-lab biology | 100 | 95 | 20 | 14 | 13 | 13 of 87 (15%) |

## A defect in our tool: some tables were never read

**`pipeline/fetch_epmc.py` reads the abstract, the body and the back matter of the JATS XML. It does not read
`<floats-group>`.** MDPI journals put their tables in `<floats-group>`. So for those papers the models saw the text
but no table.

| run | papers | papers with tables in the XML but none in our text | of those, MDPI | some tables lost |
|---|---|---|---|---|
| run 1 (500 papers) | 500 | 135 | 133 | 9 |
| run 2 (1,000 papers) | 1,000 | 184 | 179 | 14 |

The effect is large. In run 2, 16 of the 184 papers without tables (9%) have a tier-A finding, against 179 of the
816 papers whose tables were read (22%). Findings per paper are 0.78 against 1.43.

What this means:
- **The publisher and journal differences in our raw counts are mostly this defect.** In the raw counts, MDPI
  papers have about one third of the odds of a tier-A finding of BMC and Frontiers papers in the same field. That is
  our tool, not the papers. We do not publish a per-publisher rate.
- Run 1's numbers in `docs/results.md` have the same gap. We leave them unchanged and note the defect here.
- The fix is to read `<floats-group>` too. We have not made it yet, because a fix should come with a re-run of the
  affected papers, so that the published code and the published numbers stay in step.

## Patterns in the aggregate

These are counts of model flags, not of errors. Read each one as "where the tool flags more", until human labels
give a precision for each group.

1. **"Claim against result" is the strongest class.** The text (often the abstract or the conclusion) says
   something that the paper's own table or test does not show. 192 findings had this type, and the judge put 127
   of them (66%) in tier A. That is almost half of all 268 tier-A findings. "Text against table" was the most
   common type (701 findings, 54% of all), but only 63 (9%) reached tier A. Most of those are small mismatches
   that change no result.

   | type | findings | tier A | share in tier A |
   |---|---|---|---|
   | text against table | 701 | 63 | 9% |
   | claim against result | 192 | 127 | 66% |
   | p value | 173 | 39 | 23% |
   | effect size or interval | 135 | 30 | 22% |
   | df or sample size | 55 | 3 | 5% |
   | GRIM | 33 | 3 | 9% |
   | other | 20 | 3 | 15% |

2. **Ecology has the fewest flags.** Among papers whose tables were read, 6% of ecology papers have a tier-A
   finding, against 15-28% in the other fields (chi-square over the ten fields, p = 0.012). This is a statement about
   the tool's flags. One possible reason, which we did not test, is that ecology papers report models whose
   numbers the tool cannot recompute from the text.
3. **No journal stands out once the defect is removed.** Among papers whose tables were read, the share with a
   tier-A finding does not differ between the 18 journals with 20 or more papers (chi-square p = 0.32).
4. **2025 papers have somewhat more flags than 2026 papers** (29% against 21% with a tier-A finding, among papers
   whose tables were read; p = 0.018 before any correction for the several comparisons that we made). We do not
   read this as a real difference yet.
5. **The tests behind tier-A flags** are mostly percentages, odds ratios, correlations and chi-square tests. This
   matches the kind of paper in these fields: surveys and cross-sectional studies with many small tables.

## What this does not prove

- **No human checked any finding.** Every tier is a model verdict. This run gives no precision and no recall.
- The tier-A rate is not an error rate for any field, journal or publisher.
- About a fifth of the papers were audited without their tables (see above). Their counts are too low.
- 630 judge A/B claims had no logged code check and are not counted. Some of them may be real.
- The judge-model test was in-sample and ran once. Models of one family can share a blind spot, so the blind gate
  measures agreement between models, not truth.

## What is published, and what is held back

- **Published:** the method, the selection rule and the paper list, the counts, the cost, the rates by field and
  type, and a random sample of 10 tier-A findings with their evidence (`FINDINGS.md`, section C).
- **Held back:** the other 1,299 findings of this run. They name real papers and real authors, and no human has
  checked any of them. We will publish them in batches after a person has checked a sample and we can state a
  measured precision next to them. Nothing is deleted: the full register is kept, unpublished.

## What comes next

1. A person labels a random sample of the findings (right / wrong / unsure), starting with the 40 published
   findings of run 1. That gives the first measured precision.
2. Fix the `<floats-group>` defect and re-run the affected papers.
3. Run the checker on a set with known answers (van Aert et al. 2023, https://osf.io/tdfgq/) to measure recall.
