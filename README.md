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
| Training set | 436 samples (93 control, 343 dengue) |
| Feature selection | ANOVA F to 6,200 genes, SHAP to 3,000 |
| Classifier | wide-and-deep with feature attention and a zero-initialised gate |
| Core gene set | 38 genes shared by the model panel and the limma DEGs |
| Clinical cohort | 1,268 febrile patients, Dhaka (936 NS1+, 332 NS1-) |
| Structure-based work | AutoDock Vina screening, 5 OpenMM systems, 10 ns each |
| Outputs | 12 main tables, 11 main figures, 64 supplementary tables, 5 supplementary figures |

## Repository Structure

```
01_Data/
    raw/                      GEO series matrices as downloaded (not tracked)
    processed/                ComBat-corrected matrix, per-cohort matrices
    validation/               the five withheld cohorts, kept apart
    clinical/                 Bangladeshi haematology cohort, de-identified
    external/                 core gene list, marker sets, published signatures
02_Analysis-Scripts/          notebooks and R scripts
03_Molecular-Docking/
    structures_raw/           PDB entries as downloaded (mmCIF)
    receptors/                cleaned receptors
    receptors_trimmed/        trimmed to box + 12 A margin, used for docking
    natives/                  co-crystallised reference ligands
    ligands/                  all docked compounds (PDBQT)
    pool/                     decoy source pools for DUD-E property matching
    redocking/                protocol validation runs, with Vina logs
    poses/                    docking output, one folder per target and seed
    box_sensitivity/          receptor-centred box run
04_Molecular-Dynamics/
    systems/                  prepared topologies and OpenMM inputs
    trajectories/             500-frame DCDs (Git LFS or Zenodo)
    logs/                     OpenMM run logs
05_Results/
    main/                     Tables 1-12 as CSV
    supplementary/            Tables S1-S64 as CSV
    analysis/                 every result file, by analysis stage
06_Figures/
    main/                     Figures 1-11
    supplementary/            Figures S1-S5
    panels/                   source panels of the merged figures
07_Supplementary/             supplementary file (DOCX)
README.md
LICENSE
CITATION.cff
citation.txt
requirements.txt
session.txt                   compute sessions, hardware, wall clock, failures
sessionInfo.txt               R package versions
FIGURE_TABLE_INDEX.md         every figure and table with its caption and file
```

## Data availability

All transcriptome data are public in NCBI GEO.

Training (436 samples): GSE18090, GSE25001, GSE28405, GSE28991, GSE51808, GSE84331.
Withheld, never seen during fitting: GSE43777 (principal external cohort), GSE96656,
GSE157240, GSE38246, GSE40628.

GSE25001, GSE28405, GSE28991 and GSE43777 contain repeated specimens from the same
patients. Folds could not be grouped by patient, so cross-validated and external
estimates are upper bounds.

The Bangladeshi clinical cohort is included de-identified under `01_Data/clinical/`.
A second dataset from Jamalpur is included for completeness and was excluded from
analysis; its file name says so.

## Reproducing a result

The rules, thresholds and splits were fixed before the withheld cohorts were
touched; they are recorded in the notebooks and in the Methodology.

Seeds: 42 for cross-validation splits, model initialisation and SHAP background;
0 for the 1,000-draw permutation null and the 2,000-draw bootstrap. GPU kernels are
not bit-deterministic, so metrics reproduce to about the third decimal.

Order: preprocessing and ComBat, then ANOVA and SHAP, then the classifier and
repeated cross-validation, then the five withheld cohorts **once**, then the
downstream analyses, then docking and molecular dynamics.
`02_Analysis-Scripts/01_Dengue_Analysis.ipynb` runs the transcriptomic stages and
`02_Molecular_Dynamics.ipynb` the simulations.

Enrichment was run against the live Enrichr service, whose libraries are updated;
the exported tables used in the paper are in `05_Results/analysis/enrichment/enrichr_exports/`.

## Checking a published number

`FIGURE_TABLE_INDEX.md` maps every figure and table to its file. Each table CSV
under `05_Results/main/` and `05_Results/supplementary/` is the exact content of
the corresponding table, so a value can be checked without opening the document.

## Environment

`requirements.txt` for Python (3.10 or later), `sessionInfo.txt` for the R
components (limma, sva, GSVA, WGCNA; R 4.3 or later). `session.txt` records the
hosted GPU sessions, the OpenCL fallback used for molecular dynamics, and the
wall-clock cost of each simulation.

## Licence

Code is released under the MIT Licence (`LICENSE`). Data, figures, tables and text
are released under CC BY 4.0. Redistributed third-party material stays under its own
terms: STRING, Reactome, Gene Ontology and PanglaoDB under CC BY 4.0, WikiPathways
under CC0, KEGG free for academic use, RCSB PDB in the public domain, Enrichr under
Mount Sinai academic terms.

## Citation

See `CITATION.cff` and `citation.txt`.

## Funding

Information and Communication Technology (ICT) Division Fellowship, Ministry of
Posts, Telecommunications and Information Technology, Government of the People's
Republic of Bangladesh.

## Contact

Department of Biotechnology and Genetic Engineering, Mawlana Bhashani Science and
Technology University, Santosh, Tangail-1902, Bangladesh.
