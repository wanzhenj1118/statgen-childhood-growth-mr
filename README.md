# statgen-bayes-ld-benchmark

**Research Roadmap — IMB Evans Group Summer Research Project: *Genetic Mechanisms of Childhood Growth and Their Causal Links to Cardiometabolic Disease***

[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)
[![Program: UQ IMB Summer Research](https://img.shields.io/badge/Program-UQ%20IMB%20Summer%20Research-51247A.svg)](https://imb.uq.edu.au/2027-summer-research-program-projects)
[![Status: Planning Only](https://img.shields.io/badge/Status-Roadmap%20%26%20Plan-blue.svg)](docs/experiment_design.md)

> **Scope Note**: The research plan in this repository has been replaced with the 6-week full-time study roadmap for the **Institute for Molecular Bioscience (IMB), Evans Group** (The University of Queensland) summer research project supervised by **Dr. Geng Wang**. Per repository conventions, only the project planning documents (`README.md` and `docs/experiment_design.md`) have been updated; no new runnable code, analysis pipelines, or program scaffolding have been added, and pre-existing files remain untouched.

---

## Overview & Motivation

Childhood growth trajectories—captured by anthropometric measures such as birth weight, body mass index (BMI), and height from infancy through adolescence into adulthood—serve as early indicators of lifelong health and are strongly associated with later-life cardiometabolic outcomes, including obesity, type 2 diabetes (T2D), coronary artery disease (CAD), dyslipidaemia, and hypertension.

However, genetic influences on body size and linear growth are **not static across the life course**: some genetic variants act predominantly during early development, others exert persistent effects across childhood and adulthood, and still others operate via distinct biological pathways (e.g., central appetite regulation, adipose tissue biology, or skeletal growth). Standard observational studies cannot cleanly separate causal developmental effects from confounding or mediation by adult body size.

Aligned with the **IMB Evans Group (Centre for Population and Disease Genomics, UQ)** research program on statistical genetics, genetic epidemiology, and the Developmental Origins of Health and Disease (DOHaD), this 6-week summer research roadmap outlines a purely summary-statistics-based investigation with three core pillars:

1. **Public GWAS Data Acquisition & Quality Control**: Curate, standardize, harmonize, and quality-control large-scale public GWAS summary statistics for childhood/adult growth traits and adult cardiometabolic outcomes.
2. **Variant Clustering by Developmental Timing & Biological Mechanism**: Partition growth-associated genetic variants into interpretable clusters based on time-varying effects across developmental stages and/or shared mechanistic and multi-trait signatures.
3. **Two-Sample & Lifecourse Mendelian Randomization (MR)**: Use Two-Sample MR (and Multivariable MR where instrument strength permits) to test whether distinct childhood growth mechanisms exert causal effects on adult cardiometabolic disease risk, independently of or mediated through adult anthropometric traits.

---

## Repository Structure

This repository retains its original directory conventions. Only the project planning documents (`README.md` and `docs/experiment_design.md`) have been updated to reflect the IMB Evans Group summer project roadmap; legacy files from the earlier unstarted benchmark scaffold remain untouched.

```text
statgen-bayes-ld-benchmark/
├── README.md                          # [Updated] Project overview, 6-week roadmap summary, and references
├── LICENSE                            # [Unchanged] MIT License
├── docs/
│   ├── experiment_design.md           # [Updated] Full 6-week research roadmap, stage plan, tooling, and risk matrix
│   └── math_derivation.md             # [Legacy / Unchanged] Prior SBayesR derivation notes
├── Makefile                           # [Legacy / Unchanged]
├── src/                               # [Legacy / Unchanged]
├── R/                                 # [Legacy / Unchanged]
├── scripts/                           # [Legacy / Unchanged]
├── tests/                             # [Legacy / Unchanged]
└── results/                           # [Legacy / Unchanged] Reserved for future analysis tables and figures
```

---

## Study Workflow (Conceptual Summary)

No executable code or pipeline scaffolding is defined at this planning stage. Conceptually, the analysis flows linearly with explicit quality gates and supervisor checkpoints:

```text
[Public GWAS Summary Statistics]
  (Childhood & adult BMI/height/birth weight; adult T2D, CAD, BP, lipids)
        │
        ▼  Phase 1 (Linux/HPC + R)
[Standardization, QC, Build/Allele Harmonization, LD Clumping & Overlap Audit]
        │
        ▼  Phase 2 (Linux/HPC + R / optional Python)
[Variant Effect Matrix -> Trajectory & Mechanism Clustering -> Stability & Pathway Annotation]
        │
        ▼  Phase 3 (Linux/HPC + R)
[Overall & Cluster-Specific Two-Sample MR + Pleiotropy Sensitivity + Lifecourse MVMR]
        │
        ▼  Phase 4 (R + Linux/HPC archival)
[Synthesis, Reproducibility Audit, Publication-Ready Figures & Final IMB Presentation]
```

---

## 6-Week Summer Research Roadmap

Full-time schedule (~36 hours/week across 6 weeks; e.g., UQ Summer Research window **11 January – 19 February 2027**), incorporating explicit mentor check-ins and milestone reporting with **Dr. Geng Wang** (IMB Evans Group). See [`docs/experiment_design.md`](docs/experiment_design.md) for detailed goals, step-by-step pseudocode, dependencies, environment/tooling nodes, and contingency plans.

| Phase | Timeline & Est. Effort | Core Objective | Key Compute / Tooling Nodes | Main Deliverables | Mentor & Reporting Milestones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Data Acquisition & QC** | Weeks 1–2 (Days 1–8, ~1.5 wks) | Acquire, standardize, harmonize, and QC public childhood/adult growth and cardiometabolic GWAS summary statistics; audit sample overlap and LD-clump instruments | **Linux/HPC** (bulk retrieval, storage, batch LD clumping); **R** (QC diagnostics, harmonization checks, optional Python for metadata parsing) | Curated GWAS metadata catalog, QC & harmonization audit log, cohort-overlap matrix, finalized independent instrument list | **Day 2**: Project Kick-off & Scope Alignment<br>**End of Week 2**: Check-in #1 (Data Freeze Sign-off) |
| **Phase 2: Variant Grouping & Clustering** | Weeks 2–3 (Days 9–15, ~1.5 wks) | Group growth-associated variants by developmental-stage dynamic effects and/or biological mechanisms; assess cluster stability and annotate pathways | **Linux/HPC** (multi-seed / bootstrap stability batches); **R** (trajectory & uncertainty-aware mixture clustering, enrichment, plots; optional Python for annotation queries) | Variant-to-cluster assignment table, developmental profile plots, stability & sensitivity report, biological annotation summary | **End of Week 3**: Mid-Project Review (Cluster Lock Sign-off) |
| **Phase 3: Two-Sample & Lifecourse MR** | Weeks 4–5 (Days 16–25, ~2.0 wks) | Estimate causal effects of overall and cluster-specific childhood growth on adult cardiometabolic outcomes; run pleiotropy sensitivity checks and lifecourse MVMR | **Linux/HPC** (parallelized cluster × outcome × method grids); **R** (Two-Sample MR, MVMR, $F$/conditional-$F$, heterogeneity & pleiotropy diagnostics) | Overall & cluster-specific MR/MVMR tables, sensitivity & pleiotropy diagnostics matrix, forest/scatter/funnel plots, findings memo | **End of Week 4**: Check-in #2 (Primary MR & Outlier Review)<br>**End of Week 5**: Check-in #3 (Final Results & Storyline Lock) |
| **Phase 4: Synthesis & Final Reporting** | Week 6 (Days 26–30, ~1.0 wk) | Integrate epidemiological & biological interpretation, audit provenance/reproducibility, and deliver final report and presentation | **R** (final figure polishing & summary tables); **Linux/HPC** (result/log archival & checksum verification) | Final written report / manuscript outline, presentation slide deck, figure & table bundle, reproducible methods appendix | **Day 28**: Draft Report & Slides Review<br>**Day 30**: Final IMB Evans Group / UQ Summer Presentation |

---

## Key Risks & Contingency Highlights

Detailed boundary conditions and fallback triggers are documented in [`docs/experiment_design.md`](docs/experiment_design.md#4-risks-boundary-conditions--contingency-plans):

* **GWAS availability & heterogeneity**: Pre-specify backup public sources (EGG, GIANT, IEU OpenGWAS, GWAS Catalog), liftover/EAF recovery rules, and a two-stage childhood-vs.-adult core fallback if longitudinal timepoint GWAS are incomplete.
* **Sample overlap & instrument validity**: Audit consortium overlap (especially UK Biobank), prioritize non-overlapping outcome GWAS, enforce $F$-statistic and Steiger directionality thresholds, apply overlap-aware diagnostics, and run pleiotropy-robust estimators plus weak-instrument-aware MVMR.
* **Clustering robustness**: Cross-check trajectory clustering against uncertainty-aware mixture models (with a null/noise cluster), validate via bootstrap stability, and re-run MR restricted to high-posterior-probability cluster members.
* **6-week schedule compression**: Enforce a Week 2 Data Freeze and prioritize a Core Exposure × Core Outcome matrix before optional stretch outcomes.

---

## Key References

1. Warrington, N. M., Beaumont, R. N., Horikoshi, M., et al. (2019). Maternal and fetal genetic effects on birth weight and their relevance to cardio-metabolic risk factors. *Nature Genetics*, 51, 804–814.
2. Vogelezang, S., Bradfield, J. P., Ahluwalia, T. S., et al. (2020). Novel loci for childhood body mass index and shared heritability with adult cardiometabolic traits. *PLOS Genetics*, 16(10), e1008718.
3. Richardson, T. G., Sanderson, E., Elsworth, B., Tilling, K., & Davey Smith, G. (2020). Use of genetic variation to separate the effects of early and later life adiposity on disease risk: Mendelian randomisation study. *BMJ*, 369, m1203.
4. Foley, C. N., Mason, A. M., Kirk, P. D. W., & Burgess, S. (2021). MR-Clust: clustering of genetic variants in Mendelian randomization with similar causal estimates. *Bioinformatics*, 37(4), 531–541.
5. Hemani, G., Zheng, J., Elsworth, B., et al. (2018). The MR-Base platform supports systematic causal inference across the human phenome. *eLife*, 7, e34408.
6. Sanderson, E., Glymour, M. M., Holmes, M. V., et al. (2022). Mendelian randomization. *Nature Reviews Methods Primers*, 2, 6.
7. Burgess, S., Davey Smith, G., Davies, N. M., et al. (2023). Guidelines for performing Mendelian randomization investigations: update for summer 2023. *Wellcome Open Research*, 4, 186.

---

## Author & Supervision Context

* **Student**: Zhenjie Wang — MSc (Statistics) Candidate, The University of Queensland (St Lucia)
* **Host Group**: Evans Group, Centre for Population and Disease Genomics, Institute for Molecular Bioscience (IMB), The University of Queensland
* **Project Supervisor**: Dr. Geng Wang (`geng.wang@uq.edu.au`)
