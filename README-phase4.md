# Phase 4 – Advanced Statistical Analysis

## 1. Overview

Phase 4 extends the previous analytical work through advanced regression modeling, diagnostic testing, survey-weighted estimation, variable transformation, and model comparison.

The main objective is to investigate the relationship between age, sex, and body weight using the NHANES dataset.

## 2. Dataset and Variables

The analysis uses two NHANES XPT files:

- DEMO_L.xpt: Demographic information.
- BMX_L.xpt: Body measurements.

Main variables:

| Variable | Description |
|---|---|
| RIDAGEYR | Age in years |
| RIAGENDR | Sex |
| BMXWT | Body weight in kilograms |
| WTMEC2YR | Examination sample weight |
| SDMVSTRA | Survey stratum |
| SDMVPSU | Primary sampling unit |

Final analytical sample size: 5,983 observations.

## 3. Statistical Methods

The following methods were implemented:

1. Simple linear regression (OLS).
2. Multiple linear regression (OLS).
3. Nested model F-test.
4. HC3 heteroskedasticity-robust standard errors.
5. Regression diagnostics.
6. Survey-weighted regression.
7. Variable transformation using logarithmic body weight.
8. Pearson correlation analysis.
9. Multicollinearity diagnostics.
10. Confidence and prediction interval estimation.
11. Phase 3 versus Phase 4 regression comparison.

## 4. Simple Linear Regression

The simple regression model examines the relationship between age and body weight.

Results:

| Metric | Value |
|---|---:|
| Sample size | 5,983 |
| Intercept | 88.001470 |
| Age coefficient | -0.087496 |
| R-squared | 0.004507 |
| Adjusted R-squared | 0.004341 |
| F-statistic | 27.079627 |
| RMSE | 22.325696 |

The estimated coefficient indicates a weak negative association between age and body weight.

The model explains approximately 0.45% of the observed variation in body weight.

## 5. Multiple Linear Regression

The multiple regression model includes age and sex as predictors.

Estimated coefficients:

| Variable | Coefficient |
|---|---:|
| Intercept | 83.339857 |
| Age | -0.093627 |
| Male | 11.110362 |

Model R-squared: 0.065506.

The results indicate that age and sex jointly explain more variation in body weight than age alone.

The estimated male coefficient represents the adjusted difference in body weight between males and females, conditional on age.

## 6. Nested Model F-test

A partial F-test was conducted to evaluate whether adding sex improves the simple regression model.

| Metric | Value |
|---|---:|
| F-statistic | 390.340311 |
| Numerator degrees of freedom | 1 |
| Denominator degrees of freedom | 5980 |
| P-value | < 0.001 |
| R-squared increase | 0.060998 |

The addition of sex significantly improves model fit.

## 7. HC3 Robust Regression

HC3 heteroskedasticity-robust standard errors were calculated for the multiple regression model.

| Variable | Coefficient | HC3 SE |
|---|---:|---:|
| Intercept | 83.339857 | 0.986026 |
| Age | -0.093627 | 0.015904 |
| Male | 11.110362 | 0.562165 |

The coefficient estimates remain unchanged, while robust standard errors provide more reliable inference under heteroskedasticity.

## 8. Regression Diagnostics

Several diagnostic procedures were performed to evaluate model assumptions.

| Diagnostic | Result |
|---|---:|
| Sample size | 5983 |
| Breusch-Pagan LM | 48.609117 |
| Breusch-Pagan P-value | < 0.001 |
| Studentized residuals > 3 | 73 |
| Cook's D > 4/n | 280 |
| High leverage observations | 27 |
| Maximum Cook's D | 0.010995 |
| Maximum leverage | 0.001035 |

The Breusch-Pagan test indicates evidence of heteroskedasticity.

Residual plots, Q-Q plots, scale-location plots, and Cook's distance were also examined.

The diagnostic findings suggest that the classical OLS assumptions should be interpreted with caution.

## 9. Variable Transformation

A logarithmic transformation of body weight was evaluated.

| Metric | Original Weight | Log Weight |
|---|---:|---:|
| Sample size | 5983 | 5983 |
| Response skewness | 1.10893 | 0.217895 |
| Residual skewness | 1.18583 | 0.329173 |
| R-squared | 0.065510 | 0.077852 |
| Breusch-Pagan LM | 48.60912 | 95.69367 |

The logarithmic transformation substantially reduces response and residual skewness.

However, the Breusch-Pagan test remains significant, indicating that the transformation does not eliminate heteroskedasticity.

The R-squared values should also be interpreted cautiously because the dependent variables are measured on different scales.

## 10. Survey-Weighted Regression

Survey-weighted regression was conducted using the available NHANES survey design information.

Results:

| Variable | Coefficient | Standard Error | P-value |
|---|---:|---:|---:|
| Age | -0.040242 | 0.022656 | 0.095982 |
| Male vs Female | 12.320475 | 0.841128 | < 0.001 |

The survey-weighted age coefficient is not statistically significant at the 5% level.

The estimated sex difference remains positive and statistically significant.

The survey-weighted model uses 15 design degrees of freedom.

## 11. Pearson Correlation Analysis

The Pearson correlation between age and body weight was calculated.

| Metric | Value |
|---|---:|
| Sample size | 5983 |
| Pearson correlation | -0.06714 |
| P-value | 2.017522e-07 |
| Regression slope | -0.08750 |
| R-squared | 0.00451 |

The relationship is statistically significant but weak in magnitude.

Correlation does not establish causation.

## 12. Multicollinearity Analysis

Predictor correlations and VIF diagnostics were examined.

The correlation between age and the male indicator was approximately 0.019.

The analysis did not identify serious multicollinearity among the included predictors.

## 13. Confidence and Prediction Intervals

Confidence intervals and prediction intervals were calculated and visualized for different sex groups.

The visualizations distinguish uncertainty around the predicted mean response from uncertainty around individual observations.

Prediction intervals are wider than confidence intervals because they account for individual-level variation.

## 14. Phase 3 vs Phase 4 Comparison

The regression comparison includes:

- Survey-weighted regression.
- Multiple OLS regression.
- OLS with HC3 robust standard errors.

The comparison demonstrates differences between conventional regression estimates and survey-weighted estimates.

In particular, the estimated age effect is weaker and not statistically significant in the survey-weighted model.

HC3 estimation preserves the OLS coefficients while adjusting their standard errors.

## 15. Limitations

Several limitations should be considered:

- The analysis is observational and does not establish causal relationships.
- Heteroskedasticity remains an important diagnostic concern.
- Some influential observations require careful interpretation.
- Survey-weighted and conventional regression estimates use different inferential frameworks.
- Model fit alone does not establish predictive validity.

## 16. Output Structure

Generated analytical outputs are organized into:

- reports/phase4/tables/
- figures/phase4/

The output files include regression summaries, coefficient tables, model comparisons, diagnostic results, correlation analyses, and graphical visualizations.

## 17. Conclusion

Phase 4 provides an extended statistical investigation of the relationship between age, sex, and body weight.

The results indicate that sex contributes substantially to explaining body-weight variation, while the relationship between age and body weight is comparatively weak.

The analysis also demonstrates the importance of robust inference, survey design considerations, diagnostic testing, and appropriate interpretation of transformed regression models.

