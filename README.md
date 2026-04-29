# Immune-Dysregulation-Patterns-in-Perinatal-HIV-Exposure
Study examined how perinatally acquired HIV affects immune development in children under five. Comparing healthy children with HIV-positive children (ART-naïve and treated), it identified which normal immune patterns were maintained or disrupted, revealing the effects of HIV infection and treatment on early immunity.

This repository contains the analytical workflow, statistical methodology, and visualization outputs for a pediatric immunology research project investigating how **perinatally acquired HIV infection** affects immune system development in children under five years of age.

The study compares immune marker profiles between healthy children and children living with HIV, including both **ART-naïve** and **ART-treated** groups, to identify which normal immune developmental patterns are preserved or disrupted.

---

## Project Overview

Early childhood is a critical period for immune system maturation. HIV infection acquired at birth may alter these developmental processes, even when treatment is initiated.

This project uses cross-sectional immunological data to evaluate:

- Differences in immune marker distributions across HIV status groups
- Age-related immune developmental trajectories
- Preserved vs disrupted immune maturation patterns
- Effects of antiretroviral therapy (ART) on immune restoration

---

## Study Population

Children aged **0–5 years** divided into three cohorts:

- HIV Negative (controls)
- HIV Positive – ART Naïve
- HIV Positive – ART Treated

Final filtered cohort: **103 participants**

---

## Dataset & Variables

**Source file:** `PIA.Master_4.2023_Visit1.foranalysis.2.2025.xlsx`

Data were extracted using a Python-based pipeline (Python 3.10, pandas 1.5.3, openpyxl 3.1.2) and contained **138 variables** spanning:

- Demographics
- HIV clinical markers
- T-cell maturation and exhaustion markers
- Immune activation markers (soluble)
- B-cell phenotypes
- NK-cell markers
- Cytokine production profiles

---

## Methods

### Data Processing and Quality Control

Quality filtering applied **only to visualizations** (heatmaps and correlograms):

- Participants with >60% missing immune values excluded → 90 participants retained for heatmaps
- Immune parameters with >40% missingness excluded from heatmaps/correlograms

Primary statistical analyses (Kruskal-Wallis, Spearman correlations) retained **all 103 eligible participants** to maximize statistical power.

**Tiered heatmap datasets:**

| Dataset | Participants | Parameters |
|---|---|---|
| Full filtered | 90 | All immune parameters |
| Significant subset | 90 | KW p < 0.05 |
| Extended subset | 90 | KW p < 0.1 |

---

## Statistical Analysis

### Distribution Testing and Test Selection

Preliminary normality and variance checks used:

- **Shapiro-Wilk test** for normality
- **Levene's test** for homogeneity of variance

Significant deviations from normality justified the use of non-parametric methods throughout.

### Between-Group Comparisons

**Kruskal-Wallis tests** were applied to each of 125 immune parameters across the three HIV status groups. Effect sizes were quantified using epsilon squared (ε²):

| Classification | ε² range |
|---|---|
| Small | < 0.01 |
| Moderate | 0.01 – 0.06 |
| Large | ≥ 0.06 |

### Multiple Testing Correction

- **Primary correction:** Benjamini-Krieger-Yekutieli (BKY) step-down FDR — selected for its ability to account for dependencies between immune parameters
- **39 parameters** remained significant after BKY correction
- Benjamini-Hochberg (BH) values were also calculated for comparison but not used for final results

### Post-hoc Testing

**Dunn's test** (BH-corrected) for pairwise comparisons on all **53 parameters** significant at KW p < 0.05:

- HIV Negative vs ART Naïve
- HIV Negative vs ART Treated
- ART Naïve vs ART Treated

### Exported Statistical Subsets

| File | Parameters | Clinical variables |
|---|---|---|
| `significant_kw_immuneparams_0.05.csv` | 53 | 10 |
| `significant_kw_immuneparams_0.1.csv` | 66 | 10 |

---

## Age Correlation Analysis

**Spearman's rank correlation** was used to assess age-related immune developmental patterns within each cohort separately. Pairwise deletion was applied for missing values; parameters with fewer than 5 complete cases were excluded.

**Correlation classifications:**

| Dimension | Categories |
|---|---|
| Significance | p < 0.001 (***), p < 0.01 (**), p < 0.05 (*), p ≥ 0.05 (ns) |
| Direction | Positive (increasing with age) / Negative (decreasing with age) |
| Strength | Very strong (≥0.7), Strong (0.5–0.7), Moderate (0.3–0.5), Weak (0.1–0.3), Negligible (<0.1) |

Analyses were conducted separately for:

- ART-naïve HIV+ children
- ART-treated HIV+ children
- HIV-negative children

A **combined HIV+ analysis** (ART-naïve + ART-treated pooled) was also performed to identify core HIV-associated developmental patterns with greater statistical power.

### Cross-Group Directional Pattern Analysis

HIV-negative children served as the reference standard for normal immune development. For each parameter significantly correlated with age in HIV-negative children, directional patterns were compared across all three groups:

| Classification | Definition |
|---|---|
| Preserved | Same direction across all three groups |
| Disrupted | Different direction in at least one HIV+ group |
| Missing in HIV+ | Insufficient data in one or both HIV+ groups |

---

## Visualizations

### Boxplots
- Created for all 53 KW-significant parameters
- Group distributions with median, IQR, whiskers, and overlaid individual data points
- Dunn's test pairwise significance annotated directly on plots
- JCO color palette; exported as PNG, PDF, and compiled into PowerPoint

### Scatter Plots
- Age (x-axis) vs immune marker (y-axis) for each significant Spearman correlation (p < 0.05)
- Linear regression trend line with confidence interval bands
- Spearman rho and significance level annotated
- Organized by direction (increasing vs decreasing); exported as individual plots, composite grids, facet panels, and PowerPoint

### Heatmaps
- Z-score standardized (Z = (X − μ) / σ) with special handling for zero-variance parameters
- Patients ordered by HIV status, then age within group; parameters hierarchically clustered
- Divergent red-white-blue palette (red = above mean, blue = below mean)
- Annotated with HIV category (color-coded) and age (continuous gradient)
- Three variants: comprehensive, significant (p < 0.05), extended (p < 0.1)

**Comprehensive heatmap (all immune parameters):**
![Full immune heatmap](04_Complexheatmaps_using_multiple_datasets/01_Heatmap_pia_hivcat_immuneparams/exports/immune_heatmap_nolabel.png)

**Significant parameters heatmap (KW p < 0.05):**
![Significant immune heatmap p0.05](04_Complexheatmaps_using_multiple_datasets/02_Heatmap_significant_kw_immuneparams_0.05/exports/immune_heatmap_0.5_nolabel.png)

**Extended significance heatmap (KW p < 0.1):**
![Significant immune heatmap p0.1](04_Complexheatmaps_using_multiple_datasets/03_Heatmap_significant_kw_immuneparams_0.1/exports/immune_heatmap_0.1_nolabel.png)

### Correlograms
- Spearman rho matrices with red-white-blue color encoding
- Non-significant correlations masked
- Three variants: complete, filtered (significant in ≥1 group), HIV-negative focused

**Age correlation across all three HIV status groups (HIV-negative reference, significant only):**
![Age correlation correlogram](05_Spearmans_correlation/06_Age-related%20immune%20changes%20in%20ALL%203%20hiv%20cats,%20in%20correlogram/exports/Age_Correlation_HIVNeg_Significant_Square.png)

### Cross-Group Directional Pattern Analysis

**Overall comparison of age-related immune trajectories across groups:**
![HIV group comparison](05_Spearmans_correlation/05_comparing_correlation%20with%20HIV%20negative/exports/Step4_HIV_Comparison.png)

**Preserved developmental patterns (same direction across all groups):**
![Preserved patterns](05_Spearmans_correlation/05_comparing_correlation%20with%20HIV%20negative/exports/Step4_HIV_Comparison_Preserved.png)

**Disrupted developmental patterns (divergent in HIV+ groups):**
![Disrupted patterns](05_Spearmans_correlation/05_comparing_correlation%20with%20HIV%20negative/exports/Step4_HIV_Comparison_Disrupted.png)

### Age-Grouped Summary Statistics
Descriptive statistics (mean, SD, n) calculated by age group (0–1, 1–2, 2–3, 3–5 years) for all significant parameters and exported in CSV, HTML, and table formats.

---

## Key Research Objective

To determine:

- Which immune developmental patterns are normal in early childhood
- Which are altered by perinatal HIV infection
- Whether ART restores normal immune maturation trajectories
- Persistent immune abnormalities despite treatment

---

## Tech Stack

### R (version 4.3.0)

**Data manipulation:** dplyr, tidyr, tidyverse  
**Statistics:** stats, rstatix, FSA, dunn.test, mutoss  
**Visualization:** ggplot2, ggpubr, ComplexHeatmap, circlize, RColorBrewer, pheatmap, grid, gridExtra  
**Export/reporting:** knitr, kableExtra, officer, rvg, gt, flextable

### Python (version 3.10)

**Data manipulation:** pandas (1.5.3), openpyxl (3.1.2)

---

## Ethics

All data were collected in accordance with institutional ethical guidelines. Patient identifiers were anonymized prior to analysis to protect confidentiality.

---

## Repository Structure

```
├── 01_Data_Extraction_and_Curation/
├── 02_Kruskal_wallis_BKY_DUNN_BOXPLOTS_DATAEXPORT/
├── 03_exporting datasets with kruskalwallis results/
├── 04_Complexheatmaps_using_multiple_datasets/
├── 05_Spearmans_correlation/
├── All Python and RMD files/
├── Final Figures, PDF and PPT/
└── README.md
```
