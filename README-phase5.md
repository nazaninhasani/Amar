# Phase 5 - Robustness and Sensitivity Analysis

## Overview
Phase 5 extends the previous statistical analyses through robustness checks, sensitivity analysis, subgroup comparisons, and alternative regression specifications.

## Analytical Dataset
The analysis uses the merged demographic and body measurement data.

Main variables:
- RIDAGEYR: Age
- RIAGENDR: Gender
- BMXWT: Body weight
- WTMEC2YR: Examination sample weight
- SDMVSTRA: Survey stratum
- SDMVPSU: Primary sampling unit

Adult analytical sample: 6,248 observations (age 18+).

## Analysis Tasks

1. Sample Selection Sensitivity
2. Stratified Cluster Bootstrap
3. Outlier and Influence Diagnostics
4. Age Subgroup Analysis
5. Regression Model Comparison
6. Age Variable Specification Sensitivity
7. Quadratic Age-Weight Visualization

## Age Groups
- 18-29
- 30-44
- 45-59
- 60+

## Output Structure

reports/phase5/tables/
figures/phase5/
notebooks/phase5_analysis.ipynb

## Methodological Notes

- HC3 robust standard errors are used in several regression models.
- Weighted least squares uses WTMEC2YR.
- Bootstrap analysis resamples primary sampling units within strata.
- Outlier removal is used only for sensitivity comparisons.
- Weighted least squares with HC3 does not replace full NHANES complex-survey variance estimation.
- The analysis is observational and does not establish causation.

## Reproducibility

The main analysis notebook is:
notebooks/phase5_analysis.ipynb

Bootstrap random seed: 2027.

