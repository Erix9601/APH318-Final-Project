# APH318 Final Project: Machine Learning for Type 2 Diabetes Classification in Inpatient Electronic Health Records

**Author:** Shengyao Ma (Student ID: 2256765)  
**Module:** APH318 — Artificial Intelligence in Healthcare (Xi'an Jiaotong-Liverpool University)  
**Instructor:** Dr. Tenglong Li  

---

## Overview

This repository contains the reproducible R Markdown analysis pipeline, publication figures, aggregated summary tables, and LaTeX manuscript source for a TRIPOD+AI compliant diagnostic classification study of Type 2 Diabetes Mellitus (T2DM) using the UCI *Diabetes 130-US Hospitals (1999–2008)* clinical database.

Key methodological components:
- **Task 2 (Data):** Patient-level deduplication (retaining the index encounter per unique `patient_nbr`, $N = 71,514$), pre-specified exclusion rules, explicit missing-race handling, and construction of the 12 APH318 Data Dictionary variables.
- **Task 3 (Methods):** Leakage-free 80:20 stratified patient-level split, 5-fold stratified cross-validation inside the training partition, original-distribution modeling with out-of-fold Youden threshold selection, and benchmarking of five model families (Logistic Regression, Elastic Net, Random Forest, XGBoost, and Multilayer Perceptron).
- **Task 4 (Results):** Hold-out evaluation across discrimination (DeLong AUROC, AUPRC), calibration (intercept, slope, LOESS + deciles), and clinical utility (Decision Curve Analysis); dual interpretability (multivariable OR forest plot + exact XGBoost TreeSHAP beeswarm); demographic fairness auditing across age, gender, and race; and sensitivity analyses (1:1 random undersampling + out-of-fold logistic recalibration; complete-case missing-race check).

---

## Repository Structure

```text
.
├── APH318_T2DM_TRIPOD_AI_Analysis.Rmd   # Complete annotated R analysis pipeline (Tasks 2–4)
├── APH318_T2DM_Manuscript.tex           # LaTeX source for the final report (12pt Times New Roman, APA)
├── references.bib                       # Clean APA BibTeX bibliography (19 references)
├── outputs/
│   ├── tables/                          # Aggregated summary tables (Table 0–5 CSVs)
│   └── figures/                         # Publication-grade figures (600 DPI PNG + vector PDF)
│       └── panels/                      # Standalone single-panel figures for slides
├── .gitignore
└── README.md
```

---

## Dataset & Reproduction Instructions

1. **Download the raw dataset** (not redistributed in this repository):
   - UCI Machine Learning Repository: [Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)
   - Place `diabetic_data.csv` in the repository root directory.

2. **Environment & Required R Packages** (tested on **R 4.5.3**):
   ```r
   install.packages(c(
     "data.table", "dplyr", "tidyr", "stringr", "forcats", "purrr",
     "rsample", "glmnet", "ranger", "xgboost", "nnet",
     "pROC", "ggplot2", "patchwork", "knitr", "scales"
   ))
   ```

3. **Run the full pipeline:**
   - Open `APH318_T2DM_TRIPOD_AI_Analysis.Rmd` in RStudio and click **Knit**, or run:
     ```r
     rmarkdown::render("APH318_T2DM_TRIPOD_AI_Analysis.Rmd")
     ```
   - All stochastic steps are fixed with `set.seed(2026)` for reproducibility. Outputs are written to `outputs/tables/` and `outputs/figures/`.

---

## License & Data Ethics

The source UCI dataset is HIPAA de-identified and publicly available for research use (Strack et al., 2014). Analysis code in this repository is shared for academic reproducibility.
