# Fintech A/B Testing & Causal Inference

End-to-end experimentation pipeline for a fintech use case — from data cleaning and feature engineering to statistical testing, causal inference, SHAP analysis, and a business recommendation.

---

## Overview

Running an A/B test is easy. Running it correctly is not. This project simulates a realistic fintech experiment (a new credit limit offer strategy) and walks through the full analytical pipeline a data scientist is expected to own — covering everything from data quality to causal effect estimation to stakeholder-ready conclusions.

---

## What This Project Does

**Data Cleaning & Preparation**
- Missing value treatment, outlier detection and handling
- Data type validation, duplication checks
- Treatment/control group integrity checks

**Exploratory Data Analysis**
- Univariate and bivariate analysis
- Group balance checks (are treatment/control comparable?)
- Time-based trends and seasonality

**Feature Engineering**
- Behavioral features: spend velocity, payment consistency, utilization ratios
- Interaction features and polynomial transforms
- Encoding, scaling, and selection pipeline

**SHAP Analysis**
- Train a predictive model on the outcome variable
- SHAP global importance: which features drive the outcome?
- SHAP local explanations: why did this user respond differently?

**A/B Testing**
- Power analysis and sample size calculation
- Frequentist: t-test, Mann-Whitney U, Chi-square
- Bayesian A/B testing with credible intervals
- Multiple testing correction (Bonferroni, FDR)

**Causal Inference**
- Difference-in-Differences (DiD) for pre/post analysis
- Propensity Score Matching (PSM) to correct for selection bias
- CUPED variance reduction technique

**Business Recommendation**
- Effect size, confidence intervals, practical significance
- Segment-level breakdown (did the treatment work differently by user type?)
- Go / No-go recommendation with supporting evidence

---

## Simulated Experiment

**Scenario:** A fintech company tests a new proactive credit limit increase offer. Users in the treatment group receive an automatic limit increase; the control group does not. The question: does this increase engagement, spend, and repayment — without raising default risk?

---

## Stack

| Component | Tool |
|-----------|------|
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Modeling | XGBoost, Scikit-learn |
| SHAP | `shap` |
| Statistical Testing | SciPy, Statsmodels |
| Bayesian Testing | PyMC |
| Causal Inference | `causalinference`, `econml` |
| Environment | Python 3.11 |

---

## Project Structure

```
fintech-ab-testing-causal-inference/
├── data/
│   └── simulate.py         # Synthetic data generation script
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_shap_analysis.ipynb
│   ├── 05_ab_testing.ipynb
│   └── 06_causal_inference.ipynb
├── src/
│   ├── simulate.py
│   ├── features.py
│   ├── testing.py
│   └── causal.py
├── results/
│   └── recommendation.md   # Final business recommendation
├── requirements.txt
└── README.md
```

---

## Key Results

*In progress — test results and causal estimates will be added here.*
