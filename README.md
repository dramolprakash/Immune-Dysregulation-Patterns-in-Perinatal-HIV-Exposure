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

- HIV Negative Controls  
- HIV Positive – ART Naïve  
- HIV Positive – ART Treated  

Final filtered cohort: **103 participants**

---

## Dataset & Variables

Data were extracted from a master immunology dataset containing:

- Demographics  
- HIV clinical markers  
- T-cell maturation markers  
- Immune activation markers  
- Exhaustion markers  
- B-cell phenotypes  
- NK-cell markers  
- Cytokine production profiles  

Total extracted variables: **138+ features**

---

## Methods

### Data Processing

Performed using:

- 

Quality filtering included:

- Excluding participants with >60% missing immune values (for visualization only)
- Excluding variables with >40% missingness (for heatmaps/correlograms only)

Primary statistical analyses retained all eligible participants.

---

## Statistical Analysis

### Between-Group Comparisons

Used **Kruskal-Wallis tests** across three HIV groups for each immune marker.

### Multiple Testing Correction

Applied:

- Benjamini-Krieger-Yekutieli (BKY) as primary FDR correction  
- 39 markers remained significant after correction

### Post-hoc Testing

Used **Dunn’s Test** for pairwise group comparisons:

- HIV Negative vs ART Naïve  
- HIV Negative vs ART Treated  
- ART Naïve vs ART Treated

---

## Age Correlation Analysis

Used **Spearman rank correlations** between age and immune markers within each cohort.

Outputs included:

- Positive vs negative age trends  
- Correlation strength classification  
- Significant developmental markers  
- Combined HIV+ analysis (ART groups merged)

---

## Visualizations

Generated publication-ready outputs including:

### Boxplots
For significant group differences with Dunn’s test annotations.

### Scatter Plots
Age vs immune marker trends with regression lines.

### Heatmaps
Z-score standardized immune expression patterns across patients.

### Correlograms
Cross-group correlation comparison matrices.

### PowerPoint Reports
Compiled results for presentation and review.

---

## Key Research Objective

To determine:

- Which immune developmental patterns are normal  
- Which are altered by HIV infection  
- Whether ART restores normal immune maturation  
- Persistent immune abnormalities despite treatment

---

## Tech Stack

### R

- tidyverse  
- ggplot2  
- ComplexHeatmap  
- rstatix  
- FSA  
- officer  

### Python

- pandas  
- openpyxl  

---

## Repository Structure

```bash
├── data/
├── scripts/
│   ├── preprocessing/
│   ├── statistics/
│   ├── visualization/
├── outputs/
│   ├── boxplots/
│   ├── heatmaps/
│   ├── correlograms/
│   ├── reports/
├── notebooks/
├── README.md
