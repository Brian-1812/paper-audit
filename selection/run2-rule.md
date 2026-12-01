# Run 2 paper selection rule (1,000 papers, 10 fields x 100)

The list was saved before any model call on it (2026-11-30): `selection/run2-papers.tsv`, sha256
`037c6e85401e70f460cd4f135040fba8027b15e940555cb3d7a02580427e555b` (of the same file with the same bytes).

## Source

A candidate pool of 2,000 papers (10 fields x 200, 39 journals), drawn with the run-1 rule (`selection/rule.md`:
a Europe PMC search per journal for open-access research articles from 2025-26), extended from five fields to ten.
The script that drew this pool and applied the rules below is not in this repository yet; the rules are exact enough
to apply again. Full text is JATS XML from NCBI efetch (`db=pmc`).

| field | journals |
|---|---|
| ecology, environment | Ecol Evol; BMC Ecol Evol; Glob Chang Biol; Insects |
| agriculture, food, veterinary | Animals (Basel); Front Vet Sci; Poult Sci; Foods |
| sports, exercise | Front Sports Act Living; Sports (Basel); BMC Sports Sci Med Rehabil; J Funct Morphol Kinesiol |
| nursing, public health | BMC Nurs; Nurs Open; BMC Public Health; Front Public Health |
| wet-lab biology | Front Pharmacol; Front Microbiol; Microbiol Spectr; Cells |
| dentistry, oral health | BMC Oral Health; Clin Oral Investig; Dent J (Basel) |
| nutrition | Nutrients; Front Nutr; Nutr J; BMC Nutr |
| medical education | BMC Med Educ; Med Educ Online; Adv Med Educ Pract; JMIR Med Educ |
| geriatrics, orthopaedics | BMC Geriatr; Clin Interv Aging; BMC Musculoskelet Disord; J Orthop Surg Res |
| maternal and child health | BMC Pediatr; BMC Pregnancy Childbirth; Front Pediatr; BMC Womens Health |

## Rules, applied in this order

| rule | check | papers removed |
|---|---|---|
| 1 licence | JATS licence is CC BY, CC BY-NC or CC BY-NC-ND | 0 |
| 2 date | epub date (ppub if no epub) on or after 2025-03-01. This leaves out the window of earlier LLM scans (YesNoError's newest date is 20 Feb 2025) | 80 |
| 3 journal | one of the 39 journals of the pool. This leaves out preprint servers, psychology journals (statcheck corpora), ML venues and physics or economics, which others have scanned | 0 |
| 4 type | JATS `research-article`, and no PubMed publication type "Randomized Controlled Trial" (trial-specific screening tools already exist) | 89 |
| 5 not audited before | PMCID and DOI not in BARS `catalog.json` (github.com/veg/BARS, commit 68f944ce, 1,700 PMCIDs) and not in run 1 (`selection/papers.tsv`) | 0 |
| 6 not already flagged | DOI not in the Crossref Retraction Watch dataset (113,800 DOIs, downloaded 2026-11-30) | 0 |
| 7 checkable | at least 5 statistical tests in the text (`n_tests`, counted as in run 1) | 0 |
| eligible | | 1,831 |

Rule 8, the draw: in each field, order the eligible papers by sha1("t604:" + PMCID) and take them in that order. The
plan was to cap one publisher at one third of a field. These fields have only 2-4 publishers each, so the cap left
743 papers. **Deviation:** each field was filled to 100 in the same order without the cap. Rules 1-7 stayed strict.

## Licences of the 1,000

CC BY 4.0: 667. CC BY-NC-ND 4.0: 291. CC BY-NC 4.0: 42.

## Not checked

- PubPeer comments (the API needs a key).
- YesNoError's OpenAlex set (we found no list to download).
- BARS can add papers later. The overlap is measured at commit 68f944ce.
