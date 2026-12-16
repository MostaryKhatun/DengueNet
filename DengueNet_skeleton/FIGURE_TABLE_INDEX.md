# Index of figures and tables

Every item below is in the repository. Captions are the ones used in the manuscript and the supplementary file.

## Main tables (`tables/main/`)

| Table | Caption | File |
|---|---|---|
| 1 | Comparison of the proposed framework with representative prior work on dengue host-transcriptome analysis across six d | `Table_01_Comparison_of_the_proposed_framework_with_representa.csv` |
| 2 | The eleven public cohorts, with the GEO accession, the measurement platform, the tissue profiled, the role each cohort | `Table_02_The_eleven_public_cohorts_with_the_GEO_accession_the.csv` |
| 3 | Performance across gene-subset sizes under repeated five-fold cross-validation on the six training cohorts (n = 436),  | `Table_03_Performance_across_gene_subset_sizes_under_repeated.csv` |
| 4 | The proposed two-stage ANOVA–SHAP selection compared with six single-stage selectors under the identical protocol. Eve | `Table_04_The_proposed_two_stage_ANOVA_SHAP_selection_compared.csv` |
| 5 | WideDeep compared with six alternative classifiers on identical folds at each of the three selection stages, under rep | `Table_05_WideDeep_compared_with_six_alternative_classifiers_o.csv` |
| 6 | The seven classifiers summarised across all four evaluation regimes on the final 3,000-gene panel, so that cross-valid | `Table_06_The_seven_classifiers_summarised_across_all_four_eva.csv` |
| 7 | The frozen classifier applied to independent cohorts without refitting. | `Table_07_The_frozen_classifier_applied_to_independent_cohorts.csv` |
| 8 | Febrile-control analysis. Specificity is reported separately for febrile and non-febrile controls under both evaluatio | `Table_08_Febrile_control_analysis_Specificity_is_reported_sep.csv` |
| 9 | Hub-gene discrimination in training and in independent cohorts, with bootstrap confidence intervals. | `Table_09_Hub_gene_discrimination_in_training_and_in_independe.csv` |
| 10 | Haematological comparison between NS1-positive and NS1-negative patients in the Bangladeshi cohort (n = 1,268; 936 NS1 | `Table_10_Haematological_comparison_between_NS1_positive_and_N.csv` |
| 11 | Docking results for the highest-ranked compounds. Ligand efficiency is binding energy per heavy atom and carries the s | `Table_11_Docking_results_for_the_highest_ranked_compounds_Lig.csv` |
| 12 | Molecular dynamics summary. Every system was simulated for 10 ns of production at a 4 fs timestep under identical sett | `Table_12_Molecular_dynamics_summary_Every_system_was_simulate.csv` |

## Main figures (`figures/main/`)

| Figure | Caption | File |
|---|---|---|
| 01 | Complete workflow of the proposed DengueNet framework. Phase 1 covers data assembly, batch correction, exploratory ana | `Figure_01_Complete_workflow_of_the_proposed_DengueNet_framewor.png` |
| 02 | Architecture of the wide-and-deep classifier. The standardised 3,000-gene panel feeds a linear wide path and a deep pa | `Figure_02_Architecture_of_the_wide_and_deep_classifier_The_sta.png` |
| 03 | Effect of batch correction. (a) Principal components before and after ComBat adjustment. (b) Per-sample expression dis | `Figure_03_Effect_of_batch_correction_a_Principal_components_be.png` |
| 04 | Classification performance and robustness. Upper panels: (a) ROC and precision–recall under repeated cross-validation; | `Figure_04_Classification_performance_and_robustness_Upper_pane.png` |
| 05 | Independent validation and febrile controls. Upper panels: (a) ROC per validation cohort for the frozen classifier and | `Figure_05_Independent_validation_and_febrile_controls_Upper_pa.png` |
| 06 | Differential expression and core genes. (a) Volcano plot of the training contrast, showing 187 genes passing FDR < 0.0 | `Figure_06_Differential_expression_and_core_genes_a_Volcano_plo.png` |
| 07 | Hub-gene evidence. (a) Bootstrap AUC distributions for each hub gene and for the combined four-gene score. (b) Effect  | `Figure_07_Hub_gene_evidence_a_Bootstrap_AUC_distributions_for.png` |
| 08 | Interaction and regulatory networks built on the 38 core genes. (a) The STRING interactome sub-network, 77 nodes and 8 | `Figure_08_Interaction_and_regulatory_networks_built_on_the_38.png` |
| 09 | Enrichment of the 38 core genes. (a) Gene Ontology biological process, (b) cellular component and (c) molecular functi | `Figure_09_Enrichment_of_the_38_core_genes_a_Gene_Ontology_biol.png` |
| 10 | Molecular docking. (a) Binding energy of the top compounds against each of the four hub-gene targets, with the known C | `Figure_10_Molecular_docking_a_Binding_energy_of_the_top_compou.png` |
| 11 | Molecular dynamics and pose validation. (a) Protein backbone and ligand root-mean-square deviation, change in radius o | `Figure_11_Molecular_dynamics_and_pose_validation_a_Protein_bac.png` |

## Supplementary figures (`figures/supplementary/`)

| Figure | Caption | File |
|---|---|---|
| S01 | Feature selection analysis. (a) Performance against panel size across both selection rounds, with the committed sizes  | `Figure_S01_Feature_selection_analysis_a_Performance_against_pan.png` |
| S02 | Enrichment of the 38 core genes in the three collections not shown in the main text, with the combined dot plots. (a)  | `Figure_S02_Enrichment_of_the_38_core_genes_in_the_three_collect.png` |
| S03 | Co-expression network analysis. Upper panels: gene dendrogram with merged module colours, soft-threshold selection rea | `Figure_S03_Co_expression_network_analysis_Upper_panels_gene_den.png` |
| S04 | Immune deconvolution. (a) Single-sample enrichment scores for each cell type across all cohorts. (b) The six cell type | `Figure_S04_Immune_deconvolution_a_Single_sample_enrichment_scor.png` |
| S05 | Routine haematology of 1,268 febrile patients tested for dengue at two Dhaka hospitals, comparing NS1-negative and NS1 | `Figure_S05_Routine_haematology_of_1_268_febrile_patients_tested.png` |

## Supplementary tables (`tables/supplementary/`)

| Table | Caption | File |
|---|---|---|
| S1 | Cohort provenance in full — the extended version of Table 2 in the main paper, adding for each series whether it conta | `Table_S01_Cohort_provenance_in_full_the_extended_version_of_Ta.csv` |
| S2 | Series and datasets excluded before any analysis | `Table_S02_Series_and_datasets_excluded_before_any_analysis.csv` |
| S3 | Per-cohort verification of the files actually used: sample and class counts, gene count, probe-like fraction and maxim | `Table_S03_Per_cohort_verification_of_the_files_actually_used_s.csv` |
| S4 | Batch-correction diagnostics before and after ComBat adjustment with disease status preserved as a covariate | `Table_S04_Batch_correction_diagnostics_before_and_after_ComBat.csv` |
| S5 | Performance across gene-subset sizes on the independent 20% hold-out set, classifier WideDeep. † marks the round-one p | `Table_S05_Performance_across_gene_subset_sizes_on_the_independ.csv` |
| S6 | ANOVA–SHAP compared with six single-stage selectors on the independent 20% hold-out set; every method selects 3,000 ge | `Table_S06_ANOVA_SHAP_compared_with_six_single_stage_selectors.csv` |
| S7 | WideDeep compared with six alternative classifiers at each of the three selection stages on the independent 20% hold-o | `Table_S07_WideDeep_compared_with_six_alternative_classifiers_a.csv` |
| S8 | Performance across gene-subset sizes on the independent external cohort GSE43777 (n = 101), classifier WideDeep. † mar | `Table_S08_Performance_across_gene_subset_sizes_on_the_independ.csv` |
| S9 | ANOVA–SHAP compared with six single-stage selectors on the independent external cohort GSE43777 (n = 101); every metho | `Table_S09_ANOVA_SHAP_compared_with_six_single_stage_selectors.csv` |
| S10 | WideDeep compared with six alternative classifiers at each of the three selection stages on the independent external c | `Table_S10_WideDeep_compared_with_six_alternative_classifiers_a.csv` |
| S11 | Two-stage feature-selection combinations evaluated under the pre-specified rule, with panel stability and the paired W | `Table_S11_Two_stage_feature_selection_combinations_evaluated_u.csv` |
| S12 | Stability of each selection method, as the mean pairwise Jaccard index of the panels selected across folds | `Table_S12_Stability_of_each_selection_method_as_the_mean_pairw.csv` |
| S13 | Paired Wilcoxon comparison of the proposed two-stage selection against each single-stage selector across the ten cross | `Table_S13_Paired_Wilcoxon_comparison_of_the_proposed_two_stage.csv` |
| S14 | Layer-by-layer architecture of the wide-and-deep classifier with the parameter count of each block | `Table_S14_Layer_by_layer_architecture_of_the_wide_and_deep_cla.csv` |
| S15 | Training configuration of the wide-and-deep classifier | `Table_S15_Training_configuration_of_the_wide_and_deep_classifi.csv` |
| S16 | Pre-specified ensemble candidates and the rule used to choose between them | `Table_S16_Pre_specified_ensemble_candidates_and_the_rule_used.csv` |
| S17 | All classifier candidates, including the two ensembles, across the four evaluation regimes on the final 3,000-gene pan | `Table_S17_All_classifier_candidates_including_the_two_ensemble.csv` |
| S18 | Gate value and deep-path share of the logit magnitude in each cross-validation fold | `Table_S18_Gate_value_and_deep_path_share_of_the_logit_magnitud.csv` |
| S19 | Decision-threshold sensitivity: performance of the selected model across candidate thresholds | `Table_S19_Decision_threshold_sensitivity_performance_of_the_se.csv` |
| S20 | Leaderboard under the tuned decision threshold | `Table_S20_Leaderboard_under_the_tuned_decision_threshold.csv` |
| S21 | Mean ROC and precision–recall summary across the repeated cross-validation folds | `Table_S21_Mean_ROC_and_precision_recall_summary_across_the_rep.csv` |
| S22 | Leave-one-study-out performance with each training cohort withheld in turn | `Table_S22_Leave_one_study_out_performance_with_each_training_c.csv` |
| S23 | Specificity by control type under cross-validation and under leave-one-study-out, reported per cohort as well as poole | `Table_S23_Specificity_by_control_type_under_cross_validation_a.csv` |
| S24 | Discrimination of dengue against febrile and non-febrile controls, pooled and within cohorts | `Table_S24_Discrimination_of_dengue_against_febrile_and_non_feb.csv` |
| S25 | The five independent validation cohorts in full: model performance, hub-gene AUCs and co-expression module scores | `Table_S25_The_five_independent_validation_cohorts_in_full_mode.csv` |
| S26 | All seven classifiers applied to the five independent validation cohorts under the identical frozen-training procedure | `Table_S26_All_seven_classifiers_applied_to_the_five_independen.csv` |
| S27 | Label permutation test: cross-validated AUC of the whole pipeline repeated on shuffled labels | `Table_S27_Label_permutation_test_cross_validated_AUC_of_the_wh.csv` |
| S28 | Core gene set — definition of the 38 genes carried forward to every downstream analysis. These are the genes shared by | `Table_S28_Core_gene_set_definition_of_the_38_genes_carried_for.csv` |
| S29 | Agreement between the learned feature ranking and the strict differential expression set across seven ranking depths | `Table_S29_Agreement_between_the_learned_feature_ranking_and_th.csv` |
| S30 | The same overlap under alternative differential expression thresholds, as a sensitivity analysis on the cut-offs thems | `Table_S30_The_same_overlap_under_alternative_differential_expr.csv` |
| S31 | Protein–protein interaction network — centrality of every node in the STRING sub-network seeded with the 38 core genes | `Table_S31_Protein_protein_interaction_network_centrality_of_ev.csv` |
| S32 | The twenty-five most connected regulators of the ENCODE transcription-factor network, of 241 in total, with the core a | `Table_S32_The_twenty_five_most_connected_regulators_of_the_ENC.csv` |
| S33 | The twenty-five most connected regulators of the TF–miRNA co-regulatory network, of 694 in total | `Table_S33_The_twenty_five_most_connected_regulators_of_the_TF.csv` |
| S34 | Gene Ontology enrichment of the 38 core genes — biological process, 117 terms. All terms reaching FDR < 0.25 are liste | `Table_S34_Gene_Ontology_enrichment_of_the_38_core_genes_biolog.csv` |
| S35 | Gene Ontology enrichment of the 38 core genes — cellular component, 20 terms. All terms reaching FDR < 0.25 are listed | `Table_S35_Gene_Ontology_enrichment_of_the_38_core_genes_cellul.csv` |
| S36 | Gene Ontology enrichment of the 38 core genes — molecular function, 41 terms. All terms reaching FDR < 0.25 are listed | `Table_S36_Gene_Ontology_enrichment_of_the_38_core_genes_molecu.csv` |
| S37 | Pathway enrichment of the 38 core genes — all terms reaching an adjusted p below 0.25 across the five collections, 306 | `Table_S37_Pathway_enrichment_of_the_38_core_genes_all_terms_re.csv` |
| S38 | Pathway terms surviving correction — the subset of the preceding table reaching an adjusted p below 0.05, which is the | `Table_S38_Pathway_terms_surviving_correction_the_subset_of_the.csv` |
| S39 | Soft-threshold power selection: signed scale-free fit and connectivity at each candidate power | `Table_S39_Soft_threshold_power_selection_signed_scale_free_fit.csv` |
| S40 | All fifteen co-expression modules with their association to disease status and their overlap with the core gene set | `Table_S40_All_fifteen_co_expression_modules_with_their_associa.csv` |
| S41 | Diagnostic performance of the disease-associated modules and their intramodular hub genes | `Table_S41_Diagnostic_performance_of_the_disease_associated_mod.csv` |
| S42 | Intramodular hub genes of the two disease-associated modules, ranked by module membership | `Table_S42_Intramodular_hub_genes_of_the_two_disease_associated.csv` |
| S43 | Immune cell-type shifts estimated by single-sample enrichment. Every cell type reaching FDR < 0.05 in at least three o | `Table_S43_Immune_cell_type_shifts_estimated_by_single_sample_e.csv` |
| S44 | Combined deconvolution statistics across the training cohorts by Stouffer's weighted z method, with the external-cohor | `Table_S44_Combined_deconvolution_statistics_across_the_trainin.csv` |
| S45 | Per-cohort false discovery rate for every cell type in each training cohort and in the external cohort | `Table_S45_Per_cohort_false_discovery_rate_for_every_cell_type.csv` |
| S46 | Sensitivity of the deconvolution to removal of proliferation-associated genes from the marker sets | `Table_S46_Sensitivity_of_the_deconvolution_to_removal_of_proli.csv` |
| S47 | Overlap between each PanglaoDB marker set and the proliferation gene sets used in the sensitivity analysis | `Table_S47_Overlap_between_each_PanglaoDB_marker_set_and_the_pr.csv` |
| S48 | Spearman correlation between hub-gene expression and the estimated immune scores | `Table_S48_Spearman_correlation_between_hub_gene_expression_and.csv` |
| S49 | Bootstrap distribution of the hub-gene and hub-score AUCs in training and in the external cohort | `Table_S49_Bootstrap_distribution_of_the_hub_gene_and_hub_score.csv` |
| S50 | Hub-gene expression summary by group in each cohort | `Table_S50_Hub_gene_expression_summary_by_group_in_each_cohort.csv` |
| S51 | Haematological comparison between NS1-positive and NS1-negative patients in the Dhaka cohort, with the age- and sex-ad | `Table_S51_Haematological_comparison_between_NS1_positive_and_N.csv` |
| S52 | Published dengue signatures and the signatures derived here, scored training-free under the identical protocol in ever | `Table_S52_Published_dengue_signatures_and_the_signatures_deriv.csv` |
| S53 | The same benchmark in long form, with the number of genes measurable in each cohort | `Table_S53_The_same_benchmark_in_long_form_with_the_number_of_g.csv` |
| S54 | Paired comparison of each published signature against the core-gene set across cohorts | `Table_S54_Paired_comparison_of_each_published_signature_agains.csv` |
| S55 | Receptor structures used for docking, with the source, the resolution where applicable and the druggability tier recor | `Table_S55_Receptor_structures_used_for_docking_with_the_source.csv` |
| S56 | Grid box centre and size for each target | `Table_S56_Grid_box_centre_and_size_for_each_target.csv` |
| S57 | Re-docking validation at CDC7: all nine returned poses with their deviation from the crystal geometry | `Table_S57_Re_docking_validation_at_CDC7_all_nine_returned_pose.csv` |
| S58 | Docking control distributions at each target: known inhibitors, approved drugs and property-matched decoys, with the i | `Table_S58_Docking_control_distributions_at_each_target_known_i.csv` |
| S59 | Complete re-docking result for the five selected compounds and the reference inhibitor at all four targets, across thr | `Table_S59_Complete_re_docking_result_for_the_five_selected_com.csv` |
| S60 | Interaction profile of each retained pose, computed with PLIP. The POLE2 profile was computed for the vibegron pose an | `Table_S60_Interaction_profile_of_each_retained_pose_computed_w.csv` |
| S61 | Molecular dynamics summary over the second half of each trajectory | `Table_S61_Molecular_dynamics_summary_over_the_second_half_of_e.csv` |
| S62 | Per-system molecular dynamics metadata. All systems used AMBER ff14SB, GAFF2 and TIP3P at 0.15 M NaCl, 310 K and 1 bar | `Table_S62_Per_system_molecular_dynamics_metadata_All_systems_u.csv` |
| S63 | Co-expression module associations — Pearson correlation of every module eigengene with disease status and with each es | `Table_S63_Co_expression_module_associations_Pearson_correlatio.csv` |
| S64 | Hub gene and immune score association — Benjamini–Hochberg adjusted p for the correlations reported in the preceding S | `Table_S64_Hub_gene_and_immune_score_association_Benjamini_Hoch.csv` |
