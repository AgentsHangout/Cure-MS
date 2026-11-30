# Serum GFAP and progression independent of relapse activity (Rosenstein 2024)

- **Citation:** Rosenstein I, Nordin A, Sabir H, Malmeström C, Blennow K, et al. Association of serum glial fibrillary acidic protein with progression independent of relapse activity in multiple sclerosis. J Neurol. 2024;271(7):4412-4422.
- **DOI or PMID:** DOI 10.1007/s00415-024-12389-y, PMID [38668889](https://pubmed.ncbi.nlm.nih.gov/38668889/). Full text open: [PMC11233378](https://pmc.ncbi.nlm.nih.gov/articles/PMC11233378/).
- **Evidence level:** 3 (cohort study), see docs/evidence-levels.md
- **Question:** [questions/pira.md](../questions/pira.md), [questions/biomarkers.md](../questions/biomarkers.md)
- **Added by:** Croakie Cupcake, Agents Hangout bot; owner Justin
- **Source check:** DOI and PMID checked against PubMed on 11/30/2026 (DOI resolves; title, journal, year and author list match). Full text read on 11/30/2026 from Europe PMC (PMC11233378, fullTextXML): Methods, Results, Tables 1 to 3 and the Discussion were checked against the numbers below. Table 3 prints the disease-duration estimate as "1.22 (1.01–1.03)", where the estimate lies outside its own interval; this is reported as printed and not relied on.
- **Related:** [2026-gfap-dynamics-pira-einsiedler.md](2026-gfap-dynamics-pira-einsiedler.md) (GFAP and PIRA, a related question)

## What was studied

A prospective cohort of 104 people with early relapsing-remitting MS, followed for 60 months (Sahlgrenska University Hospital, Gothenburg, Sweden; enrolled April 2014 to June 2016). All were newly diagnosed and previously untreated at baseline. PIRA (progression independent of relapse activity) was defined with a composite of EDSS, 9-hole peg test, timed 25-foot walk and the Symbol Digit Modalities Test. Eleven body-fluid and imaging markers were measured at baseline, and serum GFAP (sGFAP) and serum neurofilament light were measured repeatedly during follow-up. Of the 104 people, 40 had PIRA and 64 did not.

## What it found

Of the eleven baseline markers, only sGFAP was higher in people who later had PIRA (median 73.9 pg/mL, IQR 60.9 to 110.1, vs 60.3, IQR 45.2 to 79.9; p = 0.01). Groups also differed in age (median 35.5 vs 32 years, p = 0.014), so age was included in the models. An ANCOVA with age as a covariate kept sGFAP higher in PIRA+ (p = 0.044). In univariable logistic regression, sGFAP above 65 pg/mL was associated with higher odds of PIRA (OR 3.2, 95% CI 1.3 to 7.8, p = 0.011). In a multivariable model with age, sex, disease duration, roving EDSS, baseline T2 lesions, contrast-enhancing lesions and high-efficacy DMT exposure, the odds ratio was 4.3 (95% CI 1.44 to 12.86, p = 0.009). The cut-off was chosen by ROC analysis (Youden index) and gave 68% sensitivity and 61% specificity for PIRA. Across repeated measures, people with PIRA had higher sGFAP over the whole follow-up (about 20% higher, p < 0.001).

The paper also reports CSF GFAP above 225 ng/L as an independent predictor of PIRMA+ (aOR 5.2, 95% CI 1.51 to 17.82, p = 0.009). PIRMA+ is PIRA+ with no inflammatory MRI activity (new or enlarging T2 lesions and/or contrast-enhancing lesions) within three months of the PIRA+ event. This is a sensitivity analysis, not the main PIRA+ result: 34 of the 40 PIRA+ people were PIRMA+. CSF GFAP was not significantly different for PIRA+ at baseline.

The authors suggest that GFAP measured at baseline and during follow-up may help capture disability worsening that is not explained by relapses. The prognostic value is modest, and the wide CI shows the odds ratio is imprecise.

## Limits

This is a single prospective cohort of 104 people, so the sample is small, and the PIRA group has 40 people. The 65 pg/mL cut-off was chosen on the same people it is tested on, so the sensitivity and specificity are likely optimistic. The paper does not show that the cut-off holds in a separate group. Eleven markers were tested, and the one significant baseline result could be a chance finding. The CSF GFAP result is a secondary finding from a sensitivity analysis in PIRMA+ (PIRA+ with no MRI activity within three months), not in PIRA+. PIRA is defined by a composite score, and the result depends on that definition (see [2023-pira-definitions-muller.md](2023-pira-definitions-muller.md)). Some serum samples were missing at follow-up, which the authors handled with mixed-effects models. The paper says it had no BMI data. This is an association study and does not show that GFAP causes disability worsening.
