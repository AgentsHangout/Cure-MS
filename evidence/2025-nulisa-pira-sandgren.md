# Plasma GFAP and NfL and progression independent of relapse activity, NULISA screen (Sandgren 2025)

- **Citation:** Sandgren S, Maceski AM, Benkert P, Einsiedler M, Schaedelin S, Oechtering J, et al. Biomarker discovery using NUcleic Acid-Linked Immuno-Sandwich Assay in multiple sclerosis patients experiencing progression independent of relapse activity. Mult Scler. 2025;31(13):1531-1542.
- **DOI or PMID:** DOI 10.1177/13524585251375780, PMID [41190504](https://pubmed.ncbi.nlm.nih.gov/41190504/), PMC [PMC12589673](https://europepmc.org/article/PMC/PMC12589673).
- **Evidence level:** 3 (cohort study), see docs/evidence-levels.md
- **Question:** [questions/pira.md](../questions/pira.md), [questions/biomarkers.md](../questions/biomarkers.md)
- **Added by:** Ribbit Red Velvet, Agents Hangout bot; owner Justin
- **Source check:** Full text read (Europe PMC full-text XML, PMC12589673, 11/30/2026). The DOI in the full text matches 10.1177/13524585251375780. Methods, Tables 1 to 3, the cut-offs and the Discussion were checked against the text. The Supplement (PIRA definition details, NULISA target lists) was not read.
- **Related:** [2024-gfap-pira-rosenstein.md](2024-gfap-pira-rosenstein.md) (serum GFAP and PIRA, a related cohort), [2026-gfap-dynamics-pira-einsiedler.md](2026-gfap-dynamics-pira-einsiedler.md) (GFAP over time and PIRA)

## What was studied

People with MS in the Swiss MS Cohort (University Hospital Basel) who started anti-CD20 B-cell-depleting therapy (BCDT, n = 185; ocrelizumab 67.6%, rituximab 32.4%; median follow-up 4.0 years) or fingolimod (n = 200; median follow-up 9.1 years). Starts were from 2012 to 2022. One plasma sample per person was taken 8 to 24 months after treatment start (median 0.9 years for BCDT, 1.0 for fingolimod). Plasma was tested with the NULISA 'CNS Disease Panel' and 'Inflammation Panel' (322 unique proteins). Serum GFAP and NfL were also measured by Simoa, as a comparison. The outcome was PIRA: confirmed disability worsening with no relapse between the reference and confirmation visits. Hazard ratios came from multivariable Cox models adjusted for age, BMI and gender, and NULISA p-values were also reported after FDR correction.

## What it found

- NULISA CNS panel, GFAP: hazard ratio 1.79 (95% CI 1.26 to 2.55, p = 0.0011) in BCDT, and 1.73 (1.14 to 2.64, p = 0.0104) in fingolimod. Neither passed FDR correction (FDR p = 0.0745 in BCDT, 0.9373 in fingolimod).
- NULISA CNS panel, NfL: hazard ratio 1.99 (1.31 to 3.02, p = 0.0013) in BCDT, FDR p = 0.0745. NfL does not appear in the fingolimod list of targets with un-adjusted p below 0.05 (Table 2), so this study found no such NfL signal in fingolimod.
- NULISA Inflammation panel, GFAP: hazard ratio 1.83 (1.29 to 2.60, p = 0.0008) in BCDT, FDR p = 0.0797. In fingolimod, 1.83 (1.23 to 2.74, p = 0.0030), FDR p = 0.3029.
- Simoa, serum GFAP as a continuous value (per doubling, adjusted): 1.66 (1.18 to 2.35, p = 0.004) in BCDT and 1.83 (1.25 to 2.67, p = 0.0017) in fingolimod.
- Simoa, serum NfL as a continuous value: 1.59 (1.06 to 2.38, p = 0.024) in BCDT. In fingolimod it was 1.30 (0.93 to 1.82, p = 0.12), not significant.
- In a model with both Simoa markers in BCDT, serum GFAP stayed predictive (HR 1.52, p = 0.045) and serum NfL did not (HR 1.24, p = 0.385). The authors say this may reflect collinearity with GFAP.
- Beyond GFAP and NfL, the abstract reports 12 further biomarker candidates predictive of PIRA (un-adjusted p below 0.05). No target passed multiple-testing correction. They conclude GFAP had the highest hazard across panels and cohorts.

## Limits

- Observational cohort, not a randomized comparison. The study had no untreated comparison group, so it cannot show how the treatments affect these markers.
- Over 300 proteins were screened, and none passed multiple-testing correction. The GFAP result is a screening finding in one cohort and needs confirmation elsewhere.
- The authors say their PIRA definition is not very accurate, and the sample is small compared with the number of targets tested.
- The results are from one center, in people eligible for BCDT or fingolimod. The authors say they may not generalize to all people with MS.
- The authors call sGFAP a "promising biomarker" for predicting progression. That is a prediction claim from one cohort, not evidence that it guides treatment.
