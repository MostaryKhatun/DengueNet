# DengueNet

**DengueNet: An Integrated Bioinformatics, Two-Step Feature Selection and
Wide-and-Deep Learning Framework for Host Biomarker Discovery and Drug Target
Identification in Dengue Infection**

Eleven public dengue blood transcriptome cohorts are integrated, a two-step
ANOVA--SHAP feature selection is coupled to a wide-and-deep neural classifier, and
the resulting core gene set is carried through differential expression, network,
enrichment, co-expression and immune-deconvolution analysis, an independent
Bangladeshi clinical cohort, virtual screening and molecular dynamics.

## At a glance

| | |
|---|---|
| Public cohorts | 11 (6 training, 5 withheld), 9 platforms, 858 distinct samples |
| Training set | 436 samples (93 control, 343 dengue), 7,762 genes shared across 5 platforms |
| Feature selection | ANOVA F to 6,200 genes, then SHAP to 3,000 |
| Classifier | wide-and-deep with feature attention and a zero-initialised gate, 778,675 parameters |
| Core gene set | 38 genes shared by the model panel and the limma DEGs |
| Hub genes | CCNB2, POLE2, CDC7, CDKN3 |
| Clinical cohort | 1,268 of 1,329 febrile patients (936 NS1-positive, 332 NS1-negative) |
| Structure-based work | AutoDock Vina screening of 2,229 drugs, 5 OpenMM systems, 10 ns each |
| Outputs | 14 main tables, 22 main figures, 65 supplementary tables, 10 supplementary figures |

## Repository structure

```
01_Data/
    raw/                      GEO series matrices and GEO2R tables as downloaded
    processed/                per-cohort training matrices and filtered expression
    validation/               withheld cohorts, kept apart from fitting
    clinical/                 Bangladeshi haematology cohort
    external/                 the 38 core gene symbols
02_Analysis-Scripts/
    Dengue_Analysis.ipynb     the transcriptomic stages end to end
    GSE_DataPreprocess.ipynb  GEO retrieval and per-cohort preprocessing
    Processing_Code.ipynb     matrix assembly and labelling
    molecular_dynamics.ipynb  OpenMM system preparation and production runs
    GO_Analysis.Rproj         R project for the limma, WGCNA and GSVA steps
03_Molecular-Docking/
    structures_raw/           PDB entries as downloaded, one folder per target,
                              with the re-docking run and the PLIP reports
    receptors/                cleaned receptors used for docking
    poses/                    docking output, one file per target and seed
    Molecular_Dynamics/       prepared systems, OpenMM inputs and run logs
05_Results/
    main/                     Tables 3 to 14 as CSV
    supplementary/            supplementary tables as CSV, named by table number
    analysis/                 every result file, by analysis stage
06_Figures/
    panels/                   the merged figures of the paper
    main/                     source panels and single-panel renders
    supplementary/            source panels of the supplementary figures
07_Supplementary/             the supplementary file
README.md
LICENSE
CITATION.cff
citation.txt
requirements.txt
session.txt                   compute sessions, hardware, wall clock, failures
sessionInfo.txt               R package versions
FIGURE_TABLE_INDEX.md         every figure and table with its caption and its file
```

`FIGURE_TABLE_INDEX.md` is the map from the paper to this repository. The files under
`06_Figures/panels/` are named in the order they were merged, not in the order the
paper numbers them, so that index is the way to find a particular figure.

## Data availability

All transcriptome data are public in NCBI GEO.

Training (436 samples): GSE18090, GSE25001, GSE28405, GSE28991, GSE51808, GSE84331.

Withheld, never seen during fitting: GSE43777 (principal external cohort), GSE96656,
GSE38246, GSE157240 and GSE279208. GSE157240 is used twice, once against healthy
controls and once against patients with other confirmed viral infections.

GSE25001, GSE28405, GSE28991 and GSE43777 contain repeated specimens from the same
patients. Folds could not be grouped by patient, so cross-validated and external
estimates are upper bounds.

The Bangladeshi clinical cohort is a public deposit on Mendeley Data by Thakur and
Nasrin, released under CC BY 4.0, holding 1,329 records collected at several medical
institutions in Bangladesh, among them Sir Salimullah Medical College and Dhaka
Medical College Hospital. The copy under `01_Data/clinical/` is the 1,268 records
that carry a recorded NS1 result, which is the set analysed here. The original
deposit should be cited alongside this work.

## What is not in the repository

| Item | Why |
|---|---|
| Table 1, Table 2 | written by hand in the manuscript; no analysis output behind them |
| Figure 1 | the framework diagram, drawn in PowerPoint |
| Tables S56, S57 | the scope comparison, assembled by hand from the published papers |
| Table S65 | per-system molecular dynamics metadata |
| Molecular dynamics trajectories | DCD files are too large for git; the summaries and logs are here |

Two items are still being added: the expression matrix of GSE43777, and the benchmark
tables S52 and S53 across all eight gene sets. The benchmark run currently in
`05_Results/analysis/benchmark/` covers six of them.

## Reproducing a result

The rules, thresholds and splits were fixed before the withheld cohorts were
touched; they are recorded in the notebooks and in the Methodology.

Seeds: 42 for cross-validation splits, model initialisation and SHAP background;
0 for the label permutation null and the bootstrap. The permutation null uses 20
shuffled runs and the hub-gene bootstrap 1,000 resamples. GPU kernels are not
bit-deterministic, so metrics reproduce to about the third decimal.

Order: preprocessing and ComBat, then ANOVA and SHAP, then the classifier and
repeated cross-validation, then the five withheld cohorts **once**, then the
downstream analyses, then docking and molecular dynamics.
`02_Analysis-Scripts/Dengue_Analysis.ipynb` runs the transcriptomic stages and
`02_Analysis-Scripts/molecular_dynamics.ipynb` the simulations.

Enrichment was run against the live Enrichr service, whose libraries are updated;
the exported tables used in the paper are in
`05_Results/analysis/enrichment/enrichr_exports/`.

## Related work by the same authors

A conference paper by this group reports a separate screening analysis that draws on
two of the same GEO series, GSE28991 and GSE43777. The pipeline, the gene sets and
the targets reported here are independent of it, and none of its code is in this
repository.

## Checking a published number

`FIGURE_TABLE_INDEX.md` maps every figure and table to its file. Each table CSV
under `05_Results/main/` and `05_Results/supplementary/` is the content of the
corresponding table, so a value can be checked without opening the document.

## Environment

`requirements.txt` for Python (3.10 or later), `sessionInfo.txt` for the R
components (limma, sva, GSVA, WGCNA; R 4.3 or later). `session.txt` records the
hosted GPU sessions, the OpenCL fallback used for molecular dynamics, and the
wall-clock cost of each simulation.

## Licence

Code is released under the MIT Licence (`LICENSE`). Figures, tables and text are
released under CC BY 4.0. Redistributed third-party material stays under its own
terms: the Bangladeshi clinical deposit, STRING, Reactome, Gene Ontology and
PanglaoDB under CC BY 4.0, WikiPathways under CC0, KEGG free for academic use,
RCSB PDB in the public domain, Enrichr under Mount Sinai academic terms.

## Citation

See `CITATION.cff` and `citation.txt`.

## Funding

This work was supported by a Master's Fellowship from the Information and
Communication Technology (ICT) Division, Ministry of Posts, Telecommunications and
Information Technology, Government of the People's Republic of Bangladesh, awarded
to M.M.K. for the 2025-2026 fiscal year.
## Acknowledgement

The authors gratefully acknowledge the Information and Communication Technology
(ICT) Division, Ministry of Posts, Telecommunications and Information Technology,
Government of the People's Republic of Bangladesh, for the Master's Fellowship
awarded to M.M.K. in the 2025-2026 fiscal year, which made this research possible.
The authors thank the Department of Information and Communication Technology,
Mawlana Bhashani Science and Technology University, Tangail, for the institutional
support and computing facilities used in this work. The authors further thank the
investigators who deposited the eleven dengue transcriptome series in NCBI GEO, and
Thakur and Nasrin for releasing the Bangladeshi dengue haematology dataset on
Mendeley Data under a CC BY 4.0 licence.

## Contact

Department of Information and Communication Technology (ICT), Mawlana Bhashani
Science and Technology University (MBSTU), Santosh, Tangail, 1902, Bangladesh.
