# Phase 4: Gap and Novelty Audit (2026-12-02)

**Method:** targeted web searches (standard + extended mode) for each candidate gap. **Limitation:** no direct PubMed/Scopus/Embase query access from this workspace. Every "not found" below means *not found in web search*, not *does not exist*. Before Phase 5, the researcher must run exact-string searches in PubMed and Scopus (queries listed at the end).

**Verdict scale:** OPEN (no prior work found) · PARTIAL (adjacent work exists; a defined slice is open) · SATURATED (already done; drop or reframe) · INFEASIBLE (open but our data cannot answer it).

---

## Candidate gaps

### G1. Ultra-processed food → chemical exposure → sex hormones, as one mediation chain in adults, both sexes (NHANES)
**Verdict: PARTIAL → most promising. Confidence: moderate (inference).**

What exists:
- UPF → urinary phthalates in NHANES (Buckley 2019; *PLoS One* 2020) and in pregnancy, with mediation of socioeconomic gaps (PMC10834835).
- Phthalates → testosterone in NHANES (Meeker & Ferguson 2014; Woodward 2020, *JCEM* 105(4):e1225, n=1,420 men, null overall, age-specific).
- UPF → sex hormones in NHANES **youth only** (Zhao 2024, *Front Nutr*): free androgen index up in adolescent girls; no total testosterone or estradiol association.
- **Causal precedent in men:** Cell Metab 2025 crossover RCT. UPF diet lowered FSH; sperm motility and testosterone trended worse; serum cxMINP (a phthalate metabolite) trended higher.
- A 2026 mini-review (*Front Nutr*, doi:10.3389/fnut.2026.1852283) states that non-nutritional pathways (chemical exposure) linking UPF to male reproductive outcomes **remain limited**.

What was *not* found: an adult study (either sex) that formally decomposes the UPF → hormone association into (a) a chemical pathway via the urinary EDC mixture and (b) an adiposity pathway via BMI/waist.

**Open slice:** a two-mediator (parallel) decomposition, run separately by sex, with menopausal status and age as modifiers. This quantifies the "industry" question: how much of UPF's hormonal effect travels through packaging/additive chemicals versus through weight gain.

**Data feasibility (to verify in Phase 5):** NHANES 2013–2016 has 24-h dietary recall (NOVA-codable), urinary phthalates/phenols, and serum TT/E2/SHBG measured in both sexes (used by Zhao 2024 and Woodward 2020). Inference: n ≈ 3,000–4,000 adults with complete data.

**Risks:** cross-sectional design (no temporal order); a single urine spot sample for short-half-life chemicals; 24-h recall measurement error; NOVA misclassification. Mediation assumptions (no unmeasured mediator–outcome confounding) must be stated and sensitivity-tested (E-values / ρ sensitivity).

### G2. General systematic review / meta-analysis: chemicals → reproductive outcomes, both sexes
**Verdict: SATURATED. Drop.**
- Umbrella review of EDC meta-analyses and health outcomes exists (Chen et al., "Endocrine disrupting chemicals exposure and health: An umbrella review").
- "A decade of human evidence" SR, both sexes (*Life* 2025, doi:10.3390/life15070993).
- Male MA reporting a *lack* of association (*Environ Res* 2023, doi:10.1016/j.envres.2022.114942).
- Plus chemical-specific MAs already in the map (B5, B6, B8, C1, D1–D3).

### G3. Systematic review: UPF → infertility
**Verdict: SATURATED (narrowly).** Feng et al. 2026, *Front Public Health* (doi:10.3389/fpubh.2026.1906808): **4 studies** in the meta-analysis.

### G3b. Systematic review: UPF → *continuous* reproductive-hormonal markers, both sexes
**Verdict: PARTIAL. Confidence: low–moderate.**
Outcomes: semen parameters, TT/E2/SHBG/FAI, PCOS, menstrual symptoms, puberty timing. No such SR was found. The male side is covered narratively by the 2026 mini-review.
**Major risk:** the primary-study base is small (male: Led-Fertyl, Italy, Mediterranean-diet study, Cell Metab RCT, NHANES youth; female: a few PMS/PCOS case-control studies). Meta-analysis would be feasible for 1–2 outcomes at most. A reviewer may call it premature.

### G4. India: age at first period, national trend
**Verdict: SATURATED for the plain trend.**
- Meher & Sahoo 2024, *Sci Rep* (doi:10.1038/s41598-024-55657-7): NFHS-1/4/5 birth-cohort trend.
- *PLOS Glob Public Health* 2025 (doi:10.1371/journal.pgph.0005133): environmental and demographic influences over 25 years.

**Possible open slice (UNVERIFIED):** NFHS-5 may include food-frequency items (e.g. fried foods, aerated drinks). If so, a diet → early-menarche analysis could be the India strand. Must check the NFHS-5 women's questionnaire before planning.

### G5. NHANES chemicals → age at first period
**Verdict: SATURATED.** Buttke et al. 2012, *EHP* (doi:10.1289/ehp.1104748); exposure-profile study 2005–2008 (PMC8673778); mixture study 2013–2016, *Food Chem Toxicol* (doi:10.1016/j.fct.2022.113463).

### G6. Textiles (clothing) → hormonal or reproductive outcomes in humans
**Verdict: OPEN but INFEASIBLE.** Only exposure studies exist: BPA in worn clothes (*ES&T* 2019, doi:10.1021/acs.est.9b02090); dermal phthalate uptake through clothing (*ES&T* 2016, doi:10.1021/acs.est.6b00113); infant textiles (*ES&T* 2017); recycled textiles (2024). NHANES has no textile exposure variable. → Discussion-section point / future work.

### G7. Chemicals → period pain (dysmenorrhea)
**Verdict: OPEN but INFEASIBLE for Paper 2.** Evidence is sparse: one fertility-clinic study, largely null for dysmenorrhea (*Environ Int* 2024, doi:10.1016/j.envint.2023.108362); one small single-group diet-intervention trial (*BMC Womens Health* 2021). NHANES does not record dysmenorrhea (inference; verify). → Future-work point.

### G8. Mendelian randomization: obesity → PCOS
**Verdict: SATURATED.** Brower et al. 2019, *Hum Reprod* (doi:10.1093/humrep/dey343): BMI is causal for PCOS, not the reverse. Reviewed in Zhu & Goodarzi 2022, *JCEM*. → Use as justification for BMI as a mediator in G1. Do not run new MR.

### G9. Methods novelty (WQS / BKMR / XGBoost + SHAP on NHANES hormones)
**Verdict: SATURATED.** Zhao, Dong, Luo 2024 (*Sci Rep*); Wei et al. 2023 (*Front Endocrinol*). Methods are tools, not the contribution.

---

## Summary table
| Gap | Verdict | Use |
|---|---|---|
| G1 UPF → EDC → hormones, two-mediator, both sexes | **PARTIAL (best)** | **Paper 2 core** |
| G2 General EDC SR/MA | SATURATED | Drop |
| G3 UPF → infertility SR | SATURATED | Cite |
| G3b UPF → continuous reproductive markers SR | PARTIAL (thin base) | Paper 1 option |
| G4 India menarche trend | SATURATED | Cite; check NFHS diet items |
| G5 NHANES EDC → menarche | SATURATED | Cite |
| G6 Textiles | OPEN / INFEASIBLE | Discussion |
| G7 Dysmenorrhea | OPEN / INFEASIBLE | Discussion |
| G8 MR obesity → PCOS | SATURATED | Justifies mediator |
| G9 Mixture/ML methods | SATURATED | Tooling only |

## Implication for the approved design
The original Paper 1 (broad EDC + UPF meta-analysis) **is not publishable as novel** (G2, G3). Options are in the Phase 4 summary to the researcher; decision pending.

## Required database checks (researcher to run in PubMed + Scopus before Phase 5)
1. `("ultra-processed" OR "ultraprocessed" OR NOVA) AND (phthalate* OR bisphenol* OR "endocrine disrupt*") AND (testosterone OR estradiol OR SHBG OR "sex hormone*") AND (mediat*)`
2. `("ultra-processed" OR NOVA) AND (testosterone OR "sex hormone*") AND NHANES AND adult*`
3. `("ultra-processed" OR NOVA) AND (semen OR sperm OR PCOS OR menstrua* OR menarche OR puberty) AND (systematic review OR meta-analysis)`
4. PROSPERO search: "ultra-processed" + reproductive
5. NFHS-5 Woman's Questionnaire: confirm food-frequency items.
