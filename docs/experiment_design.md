# Research Roadmap & Experimental Design Plan

**Project**: *Genetic mechanisms of childhood growth and their causal links to cardiometabolic disease*  
**Host Lab**: Evans Group, Centre for Population and Disease Genomics, Institute for Molecular Bioscience (IMB), The University of Queensland  
**Supervisor**: Dr. Geng Wang (`geng.wang@uq.edu.au`)  
**Duration**: 6 Weeks Full-Time (~36 hours/week; aligned to UQ Summer Research Program cycle, e.g., 11 January – 19 February 2027)  
**Document Type**: Research Plan Only (no runnable code, package scaffolding, or implementation scripts)

---

## 1. Research Questions & Study Objectives

> **Primary Research Question**: Do genetic variants influencing childhood growth (body size, BMI, and height trajectories from birth to adulthood) segregate into distinct developmental-timing or biological-mechanism clusters, and do these specific childhood growth mechanisms exert distinct **causal effects** on adult cardiometabolic disease risk?

### Core Objectives
1. **Data Curation & QC**: Assemble, standardize, and quality-control publicly available large-scale GWAS summary statistics for childhood/adult anthropometric traits and adult cardiometabolic outcomes without collecting new individual-level samples.
2. **Mechanistic & Developmental Variant Grouping**: Partition growth-associated genetic variants into coherent, reproducible clusters reflecting time-varying effects across developmental stages and/or shared biological pathways.
3. **Causal Inference via Two-Sample MR**: Estimate overall and cluster-specific causal effects of childhood growth on adult cardiometabolic outcomes using Two-Sample Mendelian Randomization (MR), evaluate pleiotropy and heterogeneity, and—where feasible—disentangle direct early-life effects from adult-mediated effects via Lifecourse Multivariable MR (MVMR).
4. **Scientific Synthesis & Communication**: Deliver reproducible documentation, publication-grade visualizations, and a clear final report/presentation for IMB Evans Group review.

---

## 2. Master Timeline & Mentor Check-in Schedule (6 Weeks Full-Time)

| Week | Working Days | Active Phase | Primary Focus | Mentor Communication & Milestone Nodes |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Days 1–5 | Phase 1 (Part A) | Onboarding, GWAS catalog curation, bulk retrieval, format/build standardization | **Day 2 (Kick-off Meeting)**: Confirm exposure/outcome panel, ancestry scope, HPC workspace, and reporting cadence with Dr. Geng Wang |
| **Week 2** | Days 6–10 | Phase 1 (Part B) → Phase 2 (Start) | Variant-level QC, harmonization, LD clumping, cohort overlap audit; start effect-matrix construction | **Day 8 / End of Week 2 (Check-in #1 — Data Freeze)**: Sign off on QC pass rates, cohort overlap table, and locked instrument set |
| **Week 3** | Days 11–15 | Phase 2 (Core) | Trajectory & mechanistic clustering, stability validation, biological/pathway annotation | **Day 15 / End of Week 3 (Mid-Project Review)**: Present cluster profiles & stability checks; lock final variant clusters for MR |
| **Week 4** | Days 16–20 | Phase 3 (Part A) | Primary overall & cluster-specific Two-Sample MR (IVW + core sensitivity suite) | **Day 20 / End of Week 4 (Check-in #2)**: Review primary causal estimates, heterogeneity ($Q$), and outlier/proxy decisions; prioritize MVMR pairs |
| **Week 5** | Days 21–25 | Phase 3 (Part B) | Pleiotropy deep-dive, Steiger directionality, Lifecourse MVMR, multiple-testing & cross-cluster comparison | **Day 25 / End of Week 5 (Check-in #3 — Results Lock)**: Confirm final tables, key findings narrative, and figure list |
| **Week 6** | Days 26–30 | Phase 4 | Biological synthesis, reproducibility & provenance audit, report writing, final slides | **Day 28**: Draft report & slide rehearsal feedback<br>**Day 30**: Final IMB Evans Group / UQ Summer Research presentation |

---

## 3. Phased Research Plan

---

### Phase 1: Scope Alignment, GWAS Data Acquisition & Quality Control

* **Estimated Duration**: ~1.5 Weeks (Week 1 Days 1–5 & Week 2 Days 6–8)
* **Dependencies**: None (entry phase; dataset lock depends on Day 2 Kick-off alignment with supervisor).
* **Primary Goal**: Build a clean, harmonized, provenance-tracked collection of public GWAS summary statistics for childhood/adult growth exposures and adult cardiometabolic outcomes, together with validated independent genetic instruments.

#### Key Steps
1. **Trait Panel & Source Registry**
   * Define **Core Exposures** (e.g., birth weight, childhood BMI / comparative body size at age 10, childhood height / longitudinal growth timepoints from EGG Consortium, UK Biobank, and GIANT; plus adult BMI and adult height for lifecourse comparison/MVMR).
   * Define **Core Outcomes** (adult cardiometabolic traits/diseases: type 2 diabetes [DIAGRAM/DIAMANTE], coronary artery disease [CARDIoGRAMplusC4D], systolic/diastolic blood pressure & hypertension [ICBP], lipids [GLGC], plus optional stretch outcomes such as stroke, heart failure, or glycemic traits).
   * Record complete study metadata: consortium, PubMed/DOI, ancestry, sample size ($N$, cases/controls), phenotype measurement units/scale, genome build (GRCh37 vs. GRCh38), and constituent cohorts.
2. **Bulk Acquisition & Format Standardization**
   * Retrieve summary statistics from public repositories (consortium portals, IEU OpenGWAS, GWAS Catalog) and verify file integrity (checksums, record counts).
   * Map heterogeneous column schemas to a unified canonical representation (`CHR`, `POS`, `SNP/rsID`, `EA`, `NEA`, `EAF`, `BETA`, `SE`, `P`, `N`).
   * Harmonize genome coordinates to a single reference build (applying coordinate liftover where needed).
3. **Variant-Level Quality Control**
   * Retain autosomal biallelic SNPs with valid finite `BETA`, `SE > 0`, and `P` values; verify consistency between reported `P` and `Z = BETA / SE`.
   * Filter by minor allele frequency (e.g., $\text{MAF} \ge 0.01$), imputation quality (e.g., $\text{INFO} \ge 0.8$ when available), and sample-size outliers across variants.
   * Flag complex LD regions (e.g., extended MHC on chr6) and strand-ambiguous palindromic SNPs (A/T or C/G with intermediate allele frequency, e.g., $0.42 < \text{EAF} < 0.58$).
   * Cross-check allele frequencies against an ancestry-matched reference panel (e.g., 1000 Genomes EUR) to catch strand flips or allele-label swaps.
4. **Instrument Selection, Harmonization & Overlap Audit**
   * Select genome-wide significant SNPs ($P < 5 \times 10^{-8}$, with predefined fallback threshold only if flagged as exploratory) and perform LD clumping ($r^2$ and kb window criteria) using an ancestry-matched LD reference panel.
   * Harmonize exposure and outcome alleles (aligning effect alleles and resolving strand orientation; identify LD proxies where top instruments are absent in outcomes).
   * Compute per-SNP and aggregate instrument strength ($F$-statistics, variance explained $R^2$) and construct an exposure-vs.-outcome **cohort overlap matrix**.

#### Conceptual Pseudocode (Workflow Logic Only)
```text
FOR each study IN trait_registry:
    FETCH summary_stats AND VERIFY checksum
    STANDARDIZE schema TO canonical_columns AND ALIGN genome_build
    FILTER SNPs BY: autosomal, biallelic, valid(BETA, SE, P), MAF >= threshold, INFO >= threshold
    CHECK allele_frequency_concordance AGAINST reference_panel -> LOG outliers
    SAVE qc_cleaned_sumstats AND qc_audit_metrics

FOR each exposure IN growth_exposures:
    SELECT significant_SNPs (P < 5e-8)
    CLUMP independent_loci USING ancestry_matched_LD_panel
    COMPUTE F_stat AND R2_explained
    AUDIT cohort_overlap(exposure, all_outcomes)
```

#### Compute Environment & Tooling Nodes
* **Linux / HPC**: Bulk downloads (`wget`/`curl`-style transfers managed on HPC storage), checksum verification, fast stream inspection of multi-GB compressed GWAS files, batch-queued LD clumping against reference panels, structured logging of raw vs. cleaned paths.
* **R (primary) & Python (optional)**: Automated QC summary tables, `P`-vs.-`Z` consistency checks, EAF concordance diagnostic plots, exposure–outcome allele harmonization audits, and cohort-overlap matrix generation (Python optional for batch metadata scraping or API catalog queries).

#### Deliverables
* `gwas_metadata_catalog`: Structured registry of all exposure and outcome datasets with provenance and cohort composition.
* `qc_harmonization_report`: Per-study SNP retention funnel, allele-frequency diagnostics, and harmonization edge-case log.
* `cohort_overlap_matrix`: Pairwise overlap assessment between childhood/adult growth GWAS and cardiometabolic outcome GWAS.
* `instrument_inventory`: Finalized independent growth-associated SNP lists with $F$-statistics and proxy mapping log.

---

### Phase 2: Variant Grouping & Developmental / Mechanistic Clustering

* **Estimated Duration**: ~1.5 Weeks (Week 2 Days 9–10 & Week 3 Days 11–15)
* **Dependencies**: Phase 1 locked QC-passed datasets and independent instrument lists; Check-in #1 (Data Freeze) sign-off.
* **Primary Goal**: Group growth-associated genetic variants into distinct, statistically robust, and biologically meaningful clusters representing either time-varying developmental trajectories or underlying biological mechanisms.

#### Key Steps
1. **Effect-Matrix Construction & Alignment**
   * Compile the union (or trait-anchored set) of independent growth-associated SNPs across childhood/adult developmental traits.
   * Align all SNP effects to the trait-increasing allele of the anchor childhood growth trait and extract standardized effect estimates ($\hat{\beta}$, $\text{SE}$, $Z$-scores) across:
     * **Developmental timepoints** (e.g., birth weight, infancy/early childhood BMI/height, late childhood body size, adult BMI/height); and/or
     * **Mechanistic auxiliary traits** (e.g., waist-to-hip ratio, body fat percentage, pubertal timing, insulin/lipid traits, bone/linear growth markers) without leaking primary disease outcome labels into cluster formation when testing outcome causality.
2. **Dual Clustering Strategy**
   * **Trajectory / Developmental-Timing Clustering**: Cluster standardized effect profiles across age/developmental stages (e.g., Gaussian mixture models, hierarchical clustering, or k-means/PAM on scaled longitudinal vectors) to separate early-only, persistent life-course, and adult-predominant variants.
   * **Uncertainty-Aware Mechanistic Clustering**: Apply statistical mixture models that incorporate GWAS estimation error and explicitly allow a null/unassigned ("junk") component (e.g., MR-Clust / NAvMix-style or error-aware mixture clustering) to avoid forcing noisy/heterogeneous variants into artificial groups.
3. **Cluster Validation & Stability Assessment**
   * Select cluster count $K$ using formal model-selection criteria (BIC/ICL, elbow/silhouette, log-likelihood profiles) paired with biological parsimony.
   * Run robustness checks: multi-seed initialization, bootstrap resampling of variants, leave-one-trait-out sensitivity, and comparison of cluster membership concordance (e.g., Adjusted Rand Index) across methods.
   * Record posterior assignment probabilities for every SNP to support high-confidence threshold sensitivity analyses in Phase 3 (e.g., posterior probability $> 0.8$).
4. **Biological & Functional Annotation of Clusters**
   * Map representative variants in each cluster to nearest/eQTL-linked genes and summarize enriched biological pathways, tissue expression profiles (e.g., brain/CNS vs. adipose vs. skeletal/endocrine), and phenome-wide trait associations.
   * Assign clear, hypothesis-grounded labels to each cluster (distinguishing statistically supported trajectory labels from exploratory mechanistic hypotheses).

#### Conceptual Pseudocode (Workflow Logic Only)
```text
CONSTRUCT effect_matrix M[variants x developmental_or_mechanistic_traits] (aligned to anchor allele)
EXTRACT se_matrix S[variants x traits]

RUN trajectory_clustering(M, K in K_grid) -> clusters_traj, fit_metrics
RUN uncertainty_aware_mixture_clustering(M, S, include_null_cluster = TRUE) -> clusters_mix, posterior_probs

FOR b IN 1..B_bootstrap:
    RESAMPLE variants_or_perturb_by_SE(M, S)
    REFIT clustering AND RECORD assignment_stability (ARI, co-clustering_matrix)

COMPARE clusters_traj VS clusters_mix -> SELECT primary_clusters AND sensitivity_clusters
ANNOTATE each cluster WITH gene_sets, tissue_enrichment, AND trait_signatures
```

#### Compute Environment & Tooling Nodes
* **Linux / HPC**: Batch execution of multi-seed clustering grids, bootstrap stability resamples ($B$ replicates), and large-scale functional/PheWAS annotation lookups.
* **R (primary) & Python (optional)**: Effect-matrix assembly, statistical clustering & mixture modeling, model-selection/ARI diagnostics, trajectory line plots & effect heatmaps, pathway enrichment summaries (Python optional for large-scale API annotation queries or cross-checking alternative clustering libraries).

#### Deliverables
* `variant_cluster_assignments`: Master table listing each SNP, assigned cluster, posterior membership probability, and alternative-method concordance.
* `clustering_stability_report`: Model selection metrics, bootstrap co-clustering stability, and cross-method ARI comparison.
* `cluster_profile_visuals`: Developmental trajectory plots and multi-trait standardized effect heatmaps per cluster.
* `cluster_biological_annotations`: Summary of gene/pathway/tissue signatures and working mechanistic labels for supervisor review at Mid-Project Review.

---

### Phase 3: Two-Sample & Lifecourse Mendelian Randomization Causal Inference

* **Estimated Duration**: ~2.0 Weeks (Week 4 Days 16–20 & Week 5 Days 21–25)
* **Dependencies**: Locked Phase 2 cluster definitions and Phase 1 harmonized exposure–outcome datasets; Mid-Project Review sign-off.
* **Primary Goal**: Test whether overall childhood growth and specific developmental/mechanistic variant clusters causally influence adult cardiometabolic disease risk, verify robustness against pleiotropy and reverse causation, and separate direct childhood effects from adult-mediated pathways.

#### Key Steps
1. **Primary Two-Sample MR (Overall & Cluster-Specific)**
   * Run Two-Sample MR for (a) all childhood growth instruments combined and (b) each individual variant cluster against every adult cardiometabolic outcome.
   * Primary estimator: **Multiplicative random-effects Inverse-Variance Weighted (IVW)** (falling back to Wald ratio only if a cluster contains a single instrument, explicitly flagged as exploratory).
2. **Pleiotropy, Heterogeneity & Directionality Sensitivity Suite**
   * Estimate causal effects using pleiotropy-robust methods: **MR-Egger** (slope and intercept test for directional pleiotropy), **Weighted Median**, and **Weighted Mode**.
   * Quantify between-SNP heterogeneity (**Cochran's $Q$**, $I^2$) and screen for influential outliers (leave-one-out analysis, single-SNP forest plots, radial MR / MR-PRESSO outlier-corrected estimates).
   * Apply **Steiger directionality testing** (and optional reverse MR where outcomes have strong instruments) to verify the hypothesized exposure → outcome direction.
   * Repeat cluster-level MR restricting to **high-posterior-probability cluster SNPs** (e.g., $P_{\text{cluster}} > 0.8$) and excluding MHC/palindromic edge cases.
3. **Lifecourse Multivariable MR (MVMR)**
   * For childhood and adult anthropometric exposures (e.g., childhood BMI + adult BMI; childhood height + adult height), perform **MVMR** to estimate the *direct* effect of childhood growth conditional on adult body size vs. the *indirect* effect operating via continuity into adult body size.
   * Evaluate **conditional $F$-statistics** and multivariable $Q$-statistics to verify adequate conditional instrument strength; apply weak-instrument-robust MVMR estimators where conditional $F$ is borderline.
4. **Cross-Cluster Comparison & Multiple-Testing Control**
   * Apply false discovery rate (Benjamini–Hochberg FDR) and conservative family-wise (Bonferroni) thresholds across the cluster × outcome matrix.
   * Test for **between-cluster causal effect heterogeneity** to highlight mechanisms with divergent or opposing cardiometabolic consequences (e.g., adverse adiposity-driven growth vs. benign or protective linear/early-life growth).

#### Conceptual Pseudocode (Workflow Logic Only)
```text
FOR each exposure_set IN [overall_childhood_growth, cluster_1, ..., cluster_K]:
    FOR each outcome IN cardiometabolic_outcomes:
        HARMONIZE(exposure_set, outcome) -> H
        CHECK instrument_count AND F_stat(H)
        RUN Steiger_directionality_filter(H)
        ESTIMATE primary_IVW(H)
        ESTIMATE sensitivity_suite(H): [MR_Egger, Weighted_Median, Weighted_Mode, Outlier_Corrected]
        COMPUTE diagnostics(H): [Cochran_Q, Egger_intercept, Leave_One_Out]
        RECORD results AND diagnostic_flags

FOR each lifecourse_pair IN [(childhood_BMI, adult_BMI), (childhood_height, adult_height)]:
    FOR each outcome IN cardiometabolic_outcomes:
        BUILD joint_instrument_panel(lifecourse_pair)
        COMPUTE conditional_F_stats AND multivariable_Q
        ESTIMATE MVMR_direct_effects(lifecourse_pair -> outcome)

APPLY FDR_and_Bonferroni_adjustment ACROSS all_cluster_outcome_tests
COMPARE causal_estimates ACROSS clusters FOR each outcome
```

#### Compute Environment & Tooling Nodes
* **Linux / HPC**: Parallelized batch execution of the full `(overall + clusters) × outcomes × sensitivity methods` grid, outlier resampling procedures, and MVMR conditional-strength computations.
* **R (primary)**: Core Two-Sample MR and MVMR estimation, instrument-strength and heterogeneity diagnostics, FDR adjustments, and generation of forest, scatter, funnel, radial, and leave-one-out diagnostic plots.

#### Deliverables
* `mr_primary_and_cluster_results`: Comprehensive causal estimate tables (effect sizes/ORs, 95% CIs, $P$-values, FDR, SNP counts, mean $F$) for overall and cluster-specific analyses.
* `mr_sensitivity_diagnostics`: Consolidated matrix of MR-Egger intercepts, Weighted Median/Mode concordance, Cochran's $Q$, outlier checks, and Steiger test outcomes.
* `mvmr_lifecourse_results`: Direct vs. total effect comparison tables with conditional $F$-statistics.
* `mr_diagnostic_figures`: Multi-outcome forest plots comparing clusters, plus per-pair scatter/funnel/leave-one-out appendices.
* `phase3_findings_memo`: Concise interpretation memo for Week 5 Check-in #3 sign-off.

---

### Phase 4: Results Synthesis, Reproducibility Audit & Final Reporting

* **Estimated Duration**: ~1.0 Week (Week 6 Days 26–30)
* **Dependencies**: Completed Phase 3 MR/MVMR outputs and Week 5 Check-in #3 sign-off.
* **Primary Goal**: Translate quantitative findings into a clear, nuanced scientific story grounded in DOHaD/genetic epidemiology, audit full analytical provenance, and deliver the final written report and presentation.

#### Key Steps
1. **Scientific Interpretation & Limitation Framing**
   * Synthesize which childhood growth clusters show robust causal links to specific adult cardiometabolic diseases, which effects are mediated through adult body size vs. direct early-life mechanisms, and how results compare to prior lifecourse MR literature.
   * Explicitly document methodological assumptions (MR core assumptions, linear-effect approximations, ancestry generalizability, cohort overlap, and clustering uncertainty).
2. **Publication-Ready Visual & Tabular Package**
   * Finalize core figures: (1) study design & workflow schematic, (2) developmental/mechanistic cluster profile heatmap & trajectory plot, (3) cluster-stratified cardiometabolic MR forest plot, and (4) total vs. direct (MVMR) lifecourse comparison chart.
   * Organize clean supplementary tables covering all GWAS metadata, QC logs, cluster memberships, and sensitivity checks.
3. **Provenance & Reproducibility Audit**
   * Verify that every reported number, table, and figure traces back to specific archived dataset versions, QC filter thresholds, clustering parameters, and MR sensitivity outputs.
   * Document exact software/package versions and HPC environment specifications in a Methods Appendix (ready to support future conference presentations or co-authored manuscript preparation).
4. **Final Written Report & Presentation Delivery**
   * Draft and revise the final summer research report and presentation slides incorporating supervisor feedback from Day 28 review.
   * Deliver final presentation to IMB Evans Group / UQ Summer Research showcase on Day 30.

#### Compute Environment & Tooling Nodes
* **R (primary) & Python (optional)**: Final figure layout/styling, formatted summary tables, and cross-checks between text numbers and archived result tables.
* **Linux / HPC**: Final archival of immutable result summaries, checksum verification, and clean handoff of workspace logs to lab storage conventions.

#### Deliverables
* `final_summer_report`: Structured technical report / manuscript-style summary (Introduction, Methods, Results, Discussion, Limitations).
* `final_presentation_deck`: Slide deck for IMB Evans Group / UQ Summer Research showcase.
* `publication_figure_table_bundle`: Curated main figures and supplementary tables.
* `methods_and_provenance_appendix`: Complete record of datasets, thresholds, software versions, and sensitivity decisions.

---

## 4. Risks, Boundary Conditions & Contingency Plans

| Risk Category | Specific Boundary Condition / Failure Mode | Early Detection Signal | Mitigation & Contingency Plan |
| :--- | :--- | :--- | :--- |
| **1. GWAS Summary Data Availability & Heterogeneity** | Target longitudinal childhood GWAS unavailable publicly, underpowered, missing EAF/$N$, mismatched genome build (hg19 vs. hg38), or inconsistent phenotype scale (recalled childhood body size vs. measured BMI). | Phase 1 metadata audit (Week 1) reveals missing columns, low SNP count, or $< 10$ genome-wide significant loci. | Maintain tiered backup sources (EGG Consortium, UK Biobank lifecourse GWAS, GIANT, IEU OpenGWAS, GWAS Catalog); recover missing EAF from ancestry-matched reference panels and align builds via standardized liftover; if granular longitudinal timepoints are unavailable, pivot cleanly to a well-powered **two-stage lifecourse core** (childhood body size/height vs. adult body size/height) and mark finer age-window traits as secondary. |
| **2. Sample Overlap Between Exposure & Outcome GWAS** | Both childhood growth exposures and adult cardiometabolic outcomes include large UK Biobank fractions, biasing Two-Sample MR estimates toward observational confounding and inflating false-positive rates under weaker instruments. | Phase 1 `cohort_overlap_matrix` shows substantial shared cohorts (e.g., UKB in both exposure and outcome) or non-zero LDSC cross-trait genetic covariance intercept. | Prioritize **non-overlapping** consortium GWAS (e.g., pre-UKB / UKB-excluded releases for CAD, T2D, lipids, BP) as primary outcomes; where partial overlap is unavoidable, enforce strict instrument strength ($F > 10$, sensitivity at $F > 20$), quantify bias bounds, and cross-check with overlap-aware diagnostics (e.g., LDSC intercept / MRlap-style checks) while transparently reporting overlap extent. |
| **3. Instrument Validity, Weak Instruments & Horizontal Pleiotropy** | Splitting SNPs into clusters reduces SNP count per cluster (lowering power or yielding $F < 10$); strong genetic correlation between childhood and adult BMI yields low conditional $F$ in MVMR; directional pleiotropy or reverse causation distorts IVW estimates. | Cluster has $< 5$ instruments, mean $F < 10$, conditional $F < 10$, significant MR-Egger intercept ($P < 0.05$), high Cochran's $Q$ heterogeneity, or failed Steiger directionality test. | Enforce minimum SNP/strength rules per cluster (flag small clusters as exploratory rather than over-interpreting); require directional consistency across IVW, Weighted Median, Weighted Mode, and outlier-corrected estimators; apply Steiger filtering and reverse-MR checks; if MVMR conditional $F < 10$, use weak-instrument-robust MVMR (e.g., $Q$-minimization) or explicitly conclude that direct vs. mediated effects cannot be reliably separated for that cluster. |
| **4. Clustering Robustness & Over-Interpretation** | Variant clusters shift substantially across random seeds, choice of $K$, trait scaling, or clustering method; noisy variants blur cluster boundaries; biological annotations do not map cleanly onto distinct pathways. | Low bootstrap co-clustering stability, low cross-method Adjusted Rand Index (ARI), flat BIC curve across $K$, or ambiguous pathway enrichment. | Use uncertainty-aware mixture clustering incorporating GWAS SEs and an explicit null/noise cluster; require concordance across at least two clustering paradigms; run MR sensitivity analyses restricted to high-posterior-probability variants ($P_{\text{cluster}} > 0.8$); anchor primary interpretation on observable **developmental effect patterns** (early-only, persistent, adult-onset) rather than over-claiming unverified mechanistic labels. |
| **5. Ancestry & Generalizability Constraints** | Public childhood growth GWAS are predominantly European-ancestry (EUR), limiting cross-ancestry transferability and introducing LD mismatch if mixed-ancestry outcome GWAS are combined naively. | Metadata audit identifies mixed-ancestry meta-analyses paired with EUR-only exposure panels. | Match exposure, outcome, and LD reference ancestries strictly (primary analysis in EUR); document ancestry limitations explicitly in the final report and note cross-ancestry replication as a priority next step if non-EUR summary statistics become available. |
| **6. 6-Week Full-Time Schedule Compression** | Unexpected delays in data cleaning, HPC queue wait times, or iterative clustering tuning compress Phase 3 MR and Phase 4 writing. | Unresolved Phase 1 QC past Day 8 or unlocked clusters past Day 15. | Enforce strict **Week 2 Data Freeze** and **Week 3 Cluster Lock**; scope analyses into **Tier 1 Core** (childhood BMI & height + adult BMI & height → T2D, CAD, BP/hypertension, lipids) vs. **Tier 2 Stretch** (birth weight sub-analyses, sex-stratified checks, additional metabolic outcomes), ensuring Tier 1 completes end-to-end by Week 5. |

---

## 5. Scope & Non-Goals (Summer Project Boundary)

* **In Scope**: Summary-statistics-based QC, variant clustering, Two-Sample MR, sensitivity analyses, Lifecourse MVMR (where instrument strength supports it), biological annotation, and scientific reporting.
* **Out of Scope**: Collection or genotyping of new samples, individual-level biobank data access/GWAS computation from raw genotypes, and wet-lab functional validation.
