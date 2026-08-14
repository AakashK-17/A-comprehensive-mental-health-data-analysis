# A-comprehensive-mental-health-data-analysis# A Comprehensive Mental Health Data Analysis

Analysis of a youth mental health program's clinical data — client demographics, trauma burden, and treatment outcomes — using statistical testing and machine learning to identify what actually predicts improvement.

## Background

The data comes from a mental health program serving children and teenagers, which collects three types of information per client:

- **YOQ** (Youth Outcome Questionnaire) — parent-reported impairment score; scores above 46 indicate clinical distress
- **Demographics** — age, gender, and ethnicity
- **PEARLS** — Adverse Childhood Experiences (ACEs) score, range 0–10, measuring childhood trauma exposure

The source data spans 6,792 assessment records across 3,012 unique clients.

## Goal

Answer six research questions about who the program serves, how trauma is distributed across client groups, and whether — and for whom — the program actually works, then build a predictive model of treatment outcome.

## Methodology

1. **Data cleaning** — type conversion, deduplication, and merging YOQ, Demographics, and PEARLS into a single per-client dataset (left join on PatientID)
2. **Outcome construction** — computed each client's first and last YOQ score and derived a change score; excluded clients without a valid first/last pair (1,629 of 3,012 clients retained)
3. **Descriptive analysis** — client demographics, ACEs distribution by gender/ethnicity/age, and reliable-improvement rates using the Reliable Change Index (RCI ≥ 13-point threshold)
4. **Statistical testing** — correlation analysis, independent-samples t-tests, and violin-plot comparisons between clients who reliably improved vs. worsened
5. **Data quality review** — missing-value analysis, IQR-based outlier detection, skewness checks, imputation, and winsorizing prior to modeling
6. **Predictive modeling** — logistic regression, random forest, and gradient boosting classifiers (with feature engineering, 5-fold cross-validation, and GridSearchCV hyperparameter tuning) to predict reliable improvement, plus a final model evaluation and example client-level predictions

## Key Findings

- **55.8%** of clients with valid outcome data reliably improved (RCI ≥ 13 points); 15.5% reliably worsened; 28.7% showed no reliable change
- **Baseline severity is the strongest predictor of improvement** — clients starting more impaired (higher First YOQ) were far more likely to show reliable improvement (odds ratio 2.22; feature importance 0.809 in the final model), consistent across correlation, t-test, and all three ML models
- **ACEs burden is not evenly distributed** — FTM-identifying clients (4.90) and Black/African-American clients (4.54) carry the highest reliable-sample ACEs scores; trauma burden correlates weakly with baseline impairment (r = 0.18) but not with treatment change (r = 0.03)
- **Age has no meaningful relationship** with ACEs, baseline severity, or outcome
- **Model ceiling is in the data, not the algorithm** — logistic regression, random forest, and gradient boosting all converge around 0.69–0.70 AUC; the final gradient boosting model achieves Test AUC = 0.702, 67.2% accuracy
- Demographic features (gender, ethnicity, age) contribute almost nothing to the final model's predictions (importance 0.000–0.005), while clinical baseline severity dominates — a reassuring result from an equity standpoint

## Notebook Structure

The notebook (`MRC_WorkSample_Analysis.ipynb`) is organized into 19 sequential tasks, each with an explanatory markdown cell followed by code and a findings write-up:

| Tasks | Section |
|---|---|
| 1–6 | Data loading, exploration, cleaning, and merging |
| 7 | Core research questions: demographics, ACEs distribution, reliable improvement rate |
| 8–10 | Visualizations: demographics, outcome distribution, correlation heatmap |
| 11 | T-tests and violin plots comparing improved vs. worsened clients |
| 12–13 | Data quality assessment and preprocessing (imputation, winsorizing, standardization) |
| 14–17 | Model building: baseline logistic regression, feature engineering, hyperparameter tuning, model comparison |
| 18–19 | Comprehensive model evaluation and example client-level predictions |

## Tech Stack

- Python (pandas, numpy)
- scipy — statistical testing
- scikit-learn — logistic regression, random forest, gradient boosting, cross-validation, GridSearchCV
- matplotlib, seaborn — visualization

## Data Privacy

This repository contains only the analysis notebook. No patient-identifiable data or raw source file is included — all findings in the notebook are reported at the aggregate/group level.

## Running the Notebook

Built for Google Colab with the source Excel file mounted via Google Drive. To run:

1. Open the notebook in Google Colab
2. Provide the source Excel workbook (Notes, YOQ, Demographics, PEARLS sheets) at the path referenced in the notebook
3. Run cells sequentially — each task builds on the cleaned/merged dataset produced by earlier steps
