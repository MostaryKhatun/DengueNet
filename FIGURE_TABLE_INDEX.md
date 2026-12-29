# Index of figures and tables

Every entry below names the file in this repository that the item was made from. Captions are shortened to the first sentences; the full caption is in the manuscript or the supplementary file.

| Items | Count | Where |
|---|---|---|
| Main tables | 14 | `05_Results/main/` |
| Main figures | 22 | `06_Figures/panels/`, `06_Figures/main/` |
| Supplementary tables | 65 | `05_Results/supplementary/` |
| Supplementary figures | 10 | `06_Figures/panels/` |

## Main tables

| Table | Caption | File |
|---|---|---|
| 1 | Comparison of the proposed framework with representative prior work on dengue host transcriptomics. | — *not in the repository* |
| 2 | Classification of DengueNet components by contribution type. | — *not in the repository* |
| 3 | The eleven public cohorts, their roles in the study, and their sample and feature counts. | `05_Results/main/3_Table1_datasets_final.csv` |
| 4 | Performance across gene-subset sizes under repeated five-fold cross-validation on the six training cohorts (n = 436), classifier WideDeep. * marks the round-one pool size and the final … | `05_Results/main/4_Table2_CV_final.csv` |
| 5 | The proposed two-stage ANOVA–SHAP selection compared with six single-stage selectors under the identical protocol. Every method selects 3,000 genes inside each training fold; classifier: … | `05_Results/main/5_Table3_extended_CV.csv` |
| 6 | WideDeep compared with six alternative classifiers on identical folds at each of the three selection stages, under repeated five-fold cross-validation (two repeats) on the six training … | `05_Results/main/6_Table4_WideDeep_CV.csv` |
| 7 | The seven classifiers summarised across all four evaluation regimes on the final 3,000-gene panel, so that cross-validated performance can be read against held-out, leave-one-study-out and … | `05_Results/main/7_Leaderboard.csv` |
| 8 | The frozen classifier applied to independent cohorts without refitting. | `05_Results/main/8_Table_validation_cohorts.csv` |
| 9 | Febrile-control analysis. Out-of-fold and leave-one-study-out predictions are stratified by control type. Specificity is given at a decision threshold of 0.5, fixed in advance, with … | `05_Results/main/9_TableS_specificity_by_control_type_final.csv` |
| 10 | Hub-gene discrimination in training and in the external cohort, with 1,000-resample bootstrap confidence intervals and the bootstrap probability of exceeding 70% AUC. | `05_Results/main/10_TableS_hub_gene_AUC.csv` |
| 11 | Haematological comparison between NS1-positive and NS1-negative patients in the Bangladeshi cohort (n = 1,268; 936 NS1-positive, 332 NS1-negative). † Lymphocyte percentage was added after … | `05_Results/main/11_TableS_bangladesh_Dhaka.csv` |
| 12 | Docking results for the highest-ranked compounds. Binding energy is reported as the mean and standard deviation from three independent seeds at exhaustiveness 16, with ligand efficiency in … | `05_Results/main/12_Table_docking_final.csv` |
| 13 | Molecular dynamics summary. Every system was simulated for 10 ns of production at a 4 fs timestep under identical settings, and all values are means over the second half of each trajectory. … | `05_Results/main/13_TableS_MD_summary.csv` |
| 14 | Diagnostic accuracy (AUC, %) of six published dengue gene sets and of the sets derived here. Sets derived in this study are in bold. | `05_Results/main/14_Table_benchmark_AUC.csv` |

Tables 1 and 2 are written by hand in the manuscript and have no analysis output behind them, so no CSV is given for them.

## Main figures

| Figure | Caption | File |
|---|---|---|
| 1 | Complete workflow of the proposed DengueNet framework. Phase 1 covers data assembly, batch correction and exploratory analysis; phase 2 the two-step selection, the classifier and its validation; phase 3 the downstream biological and structure-based analysis. | — *not in the repository* |
| 2 | Architecture of the wide-and-deep classifier. The standardised 3,000-gene panel feeds a linear wide path and a deep path gated by feature attention, and the two logits are combined through a zero-initialised scalar gate. | `06_Figures/main/Fig_WideDeep_architecture.png` |
| 3 | Effect of batch correction on the six training cohorts. Principal components of the 436 training samples before (A) and after (B) ComBat adjustment with disease preserved as a covariate. … | `06_Figures/main/Fig1_ComBat_PCA.png` |
| 4 | Classification performance of the wide-and-deep model against six baseline classifiers. (A) Receiver operating characteristic and precision–recall curves under repeated five-fold … | `06_Figures/panels/Figure-18.png` |
| 5 | Classifier diagnostics and adversarial controls. (A) Matthews correlation coefficient of each classifier when one study is held out in turn. (B) Calibration of every classifier on the … | `06_Figures/panels/Figure-23.png` |
| 6 | Validation of the frozen model in five independent cohorts. (A) ROC curves for the full 3,000-gene classifier and the four-gene hub score in each withheld cohort; dashed curves are the … | `06_Figures/panels/Figure-19.png` |
| 7 | Performance against febrile rather than healthy controls. (A) Left: out-of-fold predicted probability of dengue for non-febrile controls (n = 47), febrile controls (n = 27) and dengue cases … | `06_Figures/panels/Figure-15.png` |
| 8 | Differential expression in the pooled training cohorts. (A) Volcano plot of the dengue-versus-control contrast; 126 genes up-regulated and 61 down-regulated at FDR < 0.01 and \|log2 fold … | `06_Figures/panels/Figure-03.png` |
| 9 | Definition of the 38 core genes. (A) Fold enrichment of differentially expressed genes among the top-N classifier features, for N from 100 to 3,000; overlap counts are given above each … | `06_Figures/panels/Figure-04.png` |
| 10 | Interaction and regulatory networks of the 38 core genes. (A) STRING sub-network, 77 nodes and 87 edges; hub genes in red. (B) The four hub genes with their first-shell partners, coloured … | `06_Figures/panels/Figure-02.png` |
| 11 | Hub-gene discrimination in training and external validation. (A) ROC curves for each hub gene and for the four-gene hub score, in the pooled training cohorts (blue) and in GSE43777 … | `06_Figures/panels/Figure-16.png` |
| 12 | Functional and pathway enrichment of the 38 core genes. (A) The ten most significant KEGG pathways and (B) WikiPathways terms, bar length giving the enrichment score. (C) Gene Ontology … | `06_Figures/panels/Figure-01.png` |
| 13 | Weighted gene co-expression network analysis of the training cohorts. (A) Correlation of each of the 15 module eigengenes with dengue status and with the deconvolved immune cell fractions; … | `06_Figures/panels/Figure-12.png` |
| 14 | Immune deconvolution across the training cohorts. (A) Single-sample GSEA enrichment of each immune population in dengue relative to control, by cohort; combined Stouffer z beside each … | `06_Figures/panels/Figure-13.png` |
| 15 | Routine haematology of 1,268 febrile patients tested for dengue in Dhaka. Platelet count, absolute neutrophil count, neutrophil percentage, white cell count and absolute lymphocyte count in … | `06_Figures/panels/Figure-14.png` |
| 16 | Structure-based screening against the four hub-gene targets. (A) Ligand efficiency, binding energy per heavy atom, of the highest-ranked compounds at each target; CHEMBL1958416 is a known … | `06_Figures/panels/Figure-10.png` |
| 17 | Binding pose of belumosudil at each hub-gene target. (A) CDC7, (B) CCNB2, (C) CDKN3 and (D) POLE2; the protein backbone is drawn as a green cartoon and the ligand as cyan sticks. … | `06_Figures/panels/Figure-06.png` |
| 18 | Re-docking control and superposed poses, docked in cyan and reference in magenta. (A) The co-crystallised nucleotide re-docked into CDC7, reproducing the crystal pose to 1.11 Å. (B, C) CDC7 … | `06_Figures/panels/Figure-07.png` |
| 19 | Two-dimensional interaction diagrams of the highest-scoring pose at each hub-gene target, generated with PLIP. (A) CDC7, (B) CCNB2 and (C) CDKN3 with belumosudil, and (D) POLE2 with … | `06_Figures/panels/Figure-05.png` |
| 20 | Molecular dynamics of the five simulated systems over 10 ns of production. (A) Protein backbone root-mean-square deviation, (B) ligand root-mean-square deviation, (C) change in radius of … | `06_Figures/panels/Figure-09.png` |
| 21 | Per-residue flexibility and hydrogen bonding in the simulated complexes. (A) CDC7 with ADP, the reference system, (B) CDC7, (C) CDKN3, (D) POLE2 and (E) CCNB2, each with belumosudil, giving … | `06_Figures/panels/Figure-08.png` |
| 22 | Benchmark against six published dengue gene sets under a common classifier. (A) AUC of each gene set in the pooled training data and in each independent comparison; sets derived here are in … | `06_Figures/panels/Figure-11.png` |

Figure 1 is the framework diagram, drawn in PowerPoint rather than produced by the analysis code.

## Supplementary figures

| Figure | Caption | File |
|---|---|---|
| S1 | Batch correction in detail. (a) Per-sample expression distributions across the six training cohorts before and after ComBat adjustment, coloured by cohort. (b) Per-study density of … | `06_Figures/panels/Figure-20.png` |
| S2 | Feature selection analysis. (a) AUC and Matthews correlation coefficient of the wide-and-deep classifier across panel sizes from 7,762 to 1,000 genes, under cross-validation, on the … | `06_Figures/panels/Figure-24.png` |
| S3 | Independent validation cohort by cohort. Receiver operating characteristic curves for the full classifier and for the four-gene hub score in each withheld cohort, with the sample counts and … | `06_Figures/panels/Figure-21.png` |
| S4 | Replication of six individual genes in an independent cohort. Within-cohort z-scores in controls and dengue cases, in the pooled training cohorts (upper row) and in GSE43777 (lower row), … | `06_Figures/panels/Figure-22.png` |
| S5 | Effect of the normalisation applied to hub-gene expression. (a) Expression of each hub gene by cohort before adjustment, on the log scale (upper row), and after conversion to within-cohort … | `06_Figures/panels/Figure-17.png` |
| S6 | Gene Ontology enrichment of the 38 core genes by gene count. (a) Biological process, (b) cellular component and (c) molecular function terms at FDR < 0.25; bar length is the number of core … | `06_Figures/panels/Figure-26.png` |
| S7 | Enrichment of the 38 core genes in the three collections not shown in the main text. (a) BioCarta, (b) BioPlanet and (c) Reactome; the ten most significant terms of each, bar length giving … | `06_Figures/panels/Figure-25.png` |
| S8 | Construction of the co-expression network. (a) Gene clustering by topological overlap in the signed network at β = 14, with the dynamic tree cut and the merged modules below. (b) Scale-free … | `06_Figures/panels/Figure-27.png` |
| S9 | The two dengue-associated modules in detail. (a) Eigengene dendrogram and adjacency across the 15 modules, with dengue status included as a trait. (b) Eigengene of the blue module, up in … | `06_Figures/panels/Figure-28.png` |
| S10 | Benchmark under the training-free signature score (regime A). (a) Receiver operating characteristic curves of every gene set in GSE43777, under the training-free signed mean z-score (left) … | `06_Figures/panels/Figure-29.png` |

## Supplementary tables

| Table | Caption | File |
|---|---|---|
| S1 | Cohort provenance in full — the extended version of Table 3 in the main paper, adding for each series whether it contains repeated samples from the same patient. Four cohorts do: GSE25001, … | `05_Results/supplementary/S1_Table1_datasets_final.csv` |
| S2 | Per-cohort verification of the files actually used: sample and class counts, gene count, probe-like fraction and maximum value, with the transform decision that follows from it. | `05_Results/supplementary/S2_dataset_verification.csv` |
| S3 | Batch-correction diagnostics before and after ComBat adjustment with disease status preserved as a covariate. | `05_Results/supplementary/S3_TableS1_batch_effect_scores.csv` |
| S4 | Performance across gene-subset sizes on the independent 20% hold-out set, classifier WideDeep. * marks the round-one pool size and the final panel size, both fixed in advance. | `05_Results/supplementary/S4_Table2_HELDOUT_final.csv` |
| S5 | ANOVA–SHAP compared with six single-stage selectors on the independent 20% hold-out set; every method selects 3,000 genes inside each training fold. | `05_Results/supplementary/S5_Table3_HELDOUT_final.csv` |
| S6 | WideDeep compared with six alternative classifiers at each of the three selection stages on the independent 20% hold-out set. | `05_Results/supplementary/S6_Table4_HELDOUT_final.csv` |
| S7 | Performance across gene-subset sizes on the independent external cohort GSE43777 (n = 101), classifier WideDeep. * marks the round-one pool size and the final panel size, both fixed in … | `05_Results/supplementary/S7_Table2_EXTERNAL_final.csv` |
| S8 | ANOVA–SHAP compared with six single-stage selectors on the independent external cohort GSE43777 (n = 101); every method selects 3,000 genes inside each training fold. | `05_Results/supplementary/S8_Table3_EXTERNAL_final.csv` |
| S9 | WideDeep compared with six alternative classifiers at each of the three selection stages on the independent external cohort GSE43777. | `05_Results/supplementary/S9_Table4_EXTERNAL_final.csv` |
| S10 | Two-stage feature-selection combinations evaluated under the pre-specified rule, with panel stability and the paired Wilcoxon test against the winning combination. | `05_Results/supplementary/S10_TableS_FS_combinations.csv` |
| S11 | Stability of each selection method, as the mean pairwise Jaccard index of the panels selected across folds. | `05_Results/supplementary/S11_TableS_FS_stability.csv` |
| S12 | Paired Wilcoxon comparison of the proposed two-stage selection against each single-stage selector across the ten cross-validation folds. | `05_Results/supplementary/S12_TableS_wilcoxon_proposed_vs_FS.csv` |
| S13 | Layer-by-layer architecture of the wide-and-deep classifier with the parameter count of each block. | `05_Results/supplementary/S13_TableS_WideDeep_architecture.csv` |
| S14 | Training configuration of the wide-and-deep classifier. | `05_Results/supplementary/S14_TableS_WideDeep_training.csv` |
| S15 | Pre-specified ensemble candidates and the rule used to choose between them. | `05_Results/supplementary/S15_TableS_candidate_selection.csv` |
| S16 | All classifier candidates, including the two ensembles, across the four evaluation regimes on the final 3,000-gene panel, with the paired Wilcoxon p-value against the top-ranked model. | `05_Results/supplementary/S16_Leaderboard.csv` |
| S17 | Gate value and deep-path share of the logit magnitude in each cross-validation fold. | `05_Results/supplementary/S17_TableS_widedeep_deep_contribution.csv` |
| S18 | Decision-threshold sensitivity: performance of the selected model across candidate thresholds. | `05_Results/supplementary/S18_TableS_threshold_sensitivity.csv` |
| S19 | Leaderboard under the tuned decision threshold. | `05_Results/supplementary/S19_TableS_threshold_leaderboard.csv` |
| S20 | Mean ROC and precision–recall summary across the repeated cross-validation folds. | `05_Results/supplementary/S20_TableS_CV_ROC_PR_summary.csv` |
| S21 | Leave-one-study-out performance with each training cohort withheld in turn. | `05_Results/supplementary/S21_TableS_LOSO_per_study.csv` |
| S22 | Specificity by control type under cross-validation and under leave-one-study-out, reported per cohort as well as pooled. | `05_Results/supplementary/S22_TableS_specificity_by_control_type_final.csv` |
| S23 | Discrimination of dengue against febrile and non-febrile controls, pooled and within cohorts. | `05_Results/supplementary/S23_TableS_AUC_dengue_vs_control_type_final.csv` |
| S24 | The five independent validation cohorts in full: model performance, hub-gene AUCs and co-expression module scores. | `05_Results/supplementary/S24_Table_validation_cohorts.csv` |
| S25 | All seven classifiers applied to the five independent validation cohorts under the identical frozen-training procedure. | `05_Results/supplementary/S25_TableS_all_models_validation.csv` |
| S26 | Label permutation test: cross-validated AUC of the whole pipeline repeated on shuffled labels. | `05_Results/supplementary/S26_TableS_permutation_test.csv` |
| S27 | Core gene set — definition of the 38 genes carried forward to every downstream analysis. These are the genes shared by the model's 500 highest-weighted features and the strict differential … | `05_Results/supplementary/S27_TableS_core_genes.csv` |
| S28 | Agreement between the learned feature ranking and the strict differential expression set across seven ranking depths. | `05_Results/supplementary/S28_TableS_ML_DEG_overlap_sensitivity.csv` |
| S29 | The same overlap under alternative differential expression thresholds, as a sensitivity analysis on the cut-offs themselves. | `05_Results/supplementary/S29_TableS_overlap_sensitivity.csv` |
| S30 | Protein–protein interaction network-centrality of every node in the STRING sub-network seeded with the 38 core genes. The network has 77 nodes and 87 edges, of which only CCNB2, POLE2, CDC7 … | `05_Results/supplementary/S30_TableS_PPI_centrality.csv` |
| S31 | The twenty-five most connected regulators of the ENCODE transcription-factor network, of 241 in total, with the core and hub genes each targets. | `05_Results/supplementary/S31_TableS_TF_regulators.csv` |
| S32 | The twenty-five most connected regulators of the TF–miRNA co-regulatory network, of 694 in total. | `05_Results/supplementary/S32_TableS_TF_miRNA_regulators.csv` |
| S33 | Gene Ontology enrichment of the 38 core genes — biological process, 117 terms. All terms reaching FDR < 0.25 are listed, which is the display cut-off used in Figure 9; no term in any branch … | `05_Results/supplementary/S33-S37_TableS_core_gene_enrichment_all.csv` |
| S34 | Gene Ontology enrichment of the 38 core genes — cellular component, 20 terms. All terms reaching FDR < 0.25 are listed, which is the display cut-off used in Figure 9; no term in any branch … | `05_Results/supplementary/S33-S37_TableS_core_gene_enrichment_all.csv` |
| S35 | Gene Ontology enrichment of the 38 core genes — molecular function, 41 terms. All terms reaching FDR < 0.25 are listed, which is the display cut-off used in Figure 9; no term in any branch … | `05_Results/supplementary/S33-S37_TableS_core_gene_enrichment_all.csv` |
| S36 | Pathway enrichment of the 38 core genes — all terms reaching an adjusted p below 0.25 across the five collections, 306 in total, with Benjamini–Hochberg correction applied within each … | `05_Results/supplementary/S33-S37_TableS_core_gene_enrichment_all.csv` |
| S37 | Pathway terms surviving correction — the subset of the preceding table reaching an adjusted p below 0.05, which is the result the main text relies on. Ten of the sixteen are BioCarta terms … | `05_Results/supplementary/S33-S37_TableS_core_gene_enrichment_all.csv` |
| S38 | Soft-threshold power selection: signed scale-free fit and connectivity at each candidate power. | `05_Results/supplementary/S38_TableS_WGCNA_soft_threshold.csv` |
| S39 | All fifteen co-expression modules with their association to disease status and their overlap with the core gene set. | `05_Results/supplementary/S39_TableS_WGCNA_modules_core_overlap.csv` |
| S40 | Diagnostic performance of the disease-associated modules and their intramodular hub genes. | `05_Results/supplementary/S40_TableS_WGCNA_module_validation.csv` |
| S41 | Intramodular hub genes of the two disease-associated modules, ranked by module membership. | `05_Results/supplementary/S41_TableS_WGCNA_module_hub_genes.csv` |
| S42 | Immune cell-type shifts estimated by single-sample enrichment. Every cell type reaching FDR < 0.05 in at least three of the six cohorts analysed, that is the five training cohorts … | `05_Results/supplementary/S42_TableS_immune_per_cohort.csv` |
| S43 | Combined deconvolution statistics across the five training cohorts contributing to this analysis by Stouffer's weighted z method, with the external-cohort effect size. | `05_Results/supplementary/S43_TableS_immune_combined.csv` |
| S44 | Per-cohort false discovery rate for every cell type in each training cohort and in the external cohort. | `05_Results/supplementary/S44_TableS_immune_per_cohort_FDR.csv` |
| S45 | Sensitivity of the deconvolution to removal of proliferation-associated genes from the marker sets. | `05_Results/supplementary/S45_TableS_immune_sensitivity_no_proliferation.csv` |
| S46 | Overlap between each PanglaoDB marker set and the proliferation gene sets used in the sensitivity analysis. | `05_Results/supplementary/S46_TableS_immune_geneset_overlap.csv` |
| S47 | Spearman correlation between hub-gene expression and the estimated immune scores. | `05_Results/supplementary/S47_TableS_hub_immune_correlation_rho.csv` |
| S48 | Hub gene and immune score association — Benjamini–Hochberg adjusted p for the correlations reported in the preceding Spearman table, so that the strength and the significance of each … | `05_Results/supplementary/S48_TableS_hub_immune_correlation_FDR.csv` |
| S49 | Bootstrap distribution of the hub-gene and hub-score AUCs in training and in the external cohort. | `05_Results/supplementary/S49_TableS_hub_bootstrap.csv` |
| S50 | Hub-gene expression summary by group in each cohort. | `05_Results/supplementary/S50_TableS_hub_gene_expression.csv` |
| S51 | Haematological comparison between NS1-positive and NS1-negative patients in the Dhaka cohort, with the age- and sex-adjusted odds ratio per standard deviation and the adult sensitivity … | `05_Results/supplementary/S51_TableS_bangladesh_Dhaka.csv` |
| S52 | Benchmark AUC (%) by cohort under the training-free signature score (regime A). Six published dengue gene sets and the two derived here, each reduced to a signed mean z-score with gene … | — *not in the repository* |
| S53 | Benchmark AUC (%) by cohort under the common frozen classifier (regime B). One L2 logistic classifier per gene set was fitted on identical training folds and applied unchanged to every … | — *not in the repository* |
| S54 | Number of signature genes measurable in each cohort, and whether the coverage guard is met. A cohort counts towards the coverage-guarded summary of Table 13 only where at least half of a … | `05_Results/supplementary/S54_TableS_benchmark_long.csv` |
| S55 | Paired comparison of each gene set against the 38 core genes, from 1,000 paired stratified bootstrap resamples within each cohort. A positive difference favours the core set. | `05_Results/supplementary/S55_TableS_benchmark_paired.csv` |
| S56 | Scope of analysis in this study and in four published dengue transcriptome studies. A dash means the study did not report that analysis; a question mark means it could not be verified from … | — *not in the repository* |
| S57 | Evidence used to fill each column of Table S56, with the DOI of each study. | — *not in the repository* |
| S58 | Receptor structures used for docking, with the source, the resolution where applicable and the druggability tier recorded before docking began. | `05_Results/supplementary/S58_TableS_target_structures.csv` |
| S59 | Grid box centre and size for each target. | `05_Results/supplementary/S59_grid_boxes.csv` |
| S60 | Re-docking validation at CDC7: all nine returned poses with their deviation from the crystal geometry. | `05_Results/supplementary/S60_TableS_redocking.csv` |
| S61 | Docking control distributions at each target: known inhibitors, approved drugs and property-matched decoys, with the inhibitor-versus-decoy test. | `05_Results/supplementary/S61_TableS_docking_enrichment.csv` |
| S62 | Complete re-docking result for the five selected compounds and the reference inhibitor at all four targets, across three seeds. | `05_Results/supplementary/S62_Table_docking_final.csv` |
| S63 | Interaction profile of each retained pose, computed with PLIP. The POLE2 profile was computed for the vibegron pose and is reported as such. | `05_Results/supplementary/S63_TableS_PLIP_interactions.csv` |
| S64 | Molecular dynamics summary over the second half of each trajectory. | `05_Results/supplementary/S64_TableS_MD_summary.csv` |
| S65 | Per-system molecular dynamics metadata. All systems used AMBER ff14SB, GAFF2 and TIP3P at 0.15 M NaCl, 310 K and 1 bar, with staged equilibration and a 
