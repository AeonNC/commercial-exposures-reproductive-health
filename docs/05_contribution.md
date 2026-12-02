# Phase 5: Contribution Definition (draft, 2026-12-02)

## Decision log
- 2026-12-02: Researcher chose **one paper, done to the highest standard**. The systematic-review paper (old RQ1) is dropped, since Phase 4 found it SATURATED. The literature from Phases 3–4 becomes the paper's Introduction and Discussion evidence base.
- **Consequence (stated candidly):** the "global + India" scope cannot be met by NHANES, which is a US sample. India enters only through the Discussion (A2, A3, C8, C9, G4) unless a separate NFHS strand is added later.

## Working title
*How much of the link between ultra-processed food and sex hormones runs through chemical exposure rather than body fat? A sex-stratified, two-pathway mediation analysis of NHANES 2011–2018*

## Revised research questions (replace docs/02)
- **RQ1 (total effect):** In US adults, is a higher share of energy from ultra-processed food (NOVA group 4) associated with sex-hormone levels (total testosterone, estradiol, SHBG, calculated free testosterone / free androgen index, TT/E2), separately in men and women?
- **RQ2 (decomposition):** What proportion of that association is mediated by (a) the urinary mixture of **food-contact chemicals** (phthalates/replacements, bisphenols), versus (b) **adiposity** (BMI, waist circumference)?
- **RQ3 (specificity check):** Does a mixture of **personal-care-product chemicals** (MEP, parabens, benzophenone-3) mediate the same association? It should not, because these are not mainly food-borne. This is a *negative-control mediator*: if it "mediates" as strongly as the food-contact mixture, the result points to confounding (general consumer lifestyle) rather than a food-packaging pathway.
- **RQ4 (effect modification):** Do the pathways differ by age group in men and by menopausal status in women?

## Contribution statement (what the paper adds)
| # | Contribution | Evidence label | Prior work it extends |
|---|---|---|---|
| C1 | First adult, both-sex decomposition of the UPF → sex-hormone association into a chemical pathway and an adiposity pathway | **Inference, pending database check** (Phase 4 G1) | Buckley 2019 (UPF → phthalates); Meeker 2014 / Woodward 2020 (phthalates → T); Zhao 2024 (UPF → hormones, youth only); Cell Metab 2025 RCT (men, trend-level) |
| C2 | Specificity test: a food-contact vs personal-care chemical mixture as a negative-control mediator | Inference (not seen in the map) | Separates the "food industry" pathway from the "cosmetics" pathway in your industry frame |
| C3 | Estimates for women, who are under-studied in this chain | Strong evidence that women are under-studied (C4, E9, E10) | JAMA Netw Open 2022 (phthalates → hormones in women) |
| C4 | Pre-specified robustness: E-values, mediation sensitivity analysis, multiple-testing control, multi-cycle replication | Standard practice; not a novelty claim | — |

**What we will NOT claim:** causation (cross-sectional data), relevance to India or global populations, or that the methods themselves are new (Phase 4 G9).

## Data feasibility (checked against CDC NHANES documentation)
| Component | Cycles | Note |
|---|---|---|
| Serum sex hormones (TT, E2, SHBG) | 2011–12 (TST_G), 2013–14 (TST_H), 2015–16 (TST_I), 2017–Mar 2020 pre-pandemic (P_TST) | Ages 6+, both sexes; LC-MS/MS for testosterone |
| Urinary phthalates | 2011–12 onward | **One-third subsample** at ages 6+, so subsample weights are required |
| 24-h dietary recall (NOVA coding) | All cycles | NOVA coding of NHANES foods is established (Buckley 2019) |
| Bisphenols, parabens, benzophenone-3 | Same subsample (to confirm per cycle) | Verify that the EPH files overlap the phthalate subsample |

**Estimated analytic sample (inference):** ~1,500–2,000 adults per cycle in the subsample × 3–4 cycles, minus exclusions → roughly 4,000–6,000 adults, split by sex. To be confirmed in Phase 6 by actually merging the files.

**Known limits:** a single spot urine sample for chemicals that leave the body within hours; 24-h recall error; hormone sampling time of day (morning vs afternoon sessions must be adjusted for); hormonal medication and pregnancy exclusions; the menstrual-cycle phase of women is unrecorded.

## Candidate target journals (SCIE; impact factors not verified here)
Environment International · Environmental Health Perspectives · Human Reproduction · Journal of Clinical Endocrinology & Metabolism · Environmental Research. Final choice is made in the manuscript phase, based on results.
