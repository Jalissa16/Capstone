# Predicting Elevated Exposure Risk in U.S. Metal/Nonmetal Mines Using MSHA Personal Health Sample Data

## Project Overview

This capstone project uses Mine Safety and Health Administration (MSHA) Personal Health Samples data to predict whether a contaminant exposure sample is elevated relative to its listed exposure limit. Elevated exposure was defined as a binary outcome where `C_OVER_E > 1`, meaning the measured concentration exceeded the exposure limit for that sample.

The goal of this project is to determine whether contaminant family, work location, job group, sample year, and protection-use status can help identify samples that are more likely to exceed exposure limits. The project is intended as a risk-screening and prioritization tool for MSHA or occupational health stakeholders, not as an automated enforcement or causal decision-making model.

## Research Question

Which contaminant and operational factors best predict elevated exposure relative to the exposure limit in MSHA Personal Health Samples from U.S. metal/nonmetal mines?

## Hypothesis and Prediction

My hypothesis is that elevated exposure in MSHA personal health samples can be predicted with meaningful success because exposure risk in mining is not random. Instead, elevated exposure is likely related to contaminant type, job role, work location, sampling year, and whether protection use was recorded.

My prediction is that samples involving higher-risk contaminant groups, especially quartz/silica-related contaminants and dust-related exposures, and samples tied to active production, ore processing, crushing, underground work, or similar higher-risk work areas will be more likely to show elevated exposure than samples from lower-risk settings. I also predicted that tree-based models such as random forest and XGBoost would capture these work-context patterns better than logistic regression, while logistic regression would still provide a useful interpretable baseline.

## Data Source

The data for this project came from the MSHA Personal Health Samples dataset for U.S. metal/nonmetal mines. The original file was manually downloaded from the MSHA Open Government portal as a text-delimited file, along with the accompanying data definition file.

The original dataset contained:

- 307,739 sample-level records
- 20 original variables
- Sample-level information including contaminant description, concentration, exposure limit, sample date, job description, work location, protection-use status, and action-taken fields

The final model-ready dataset contained:

- 218,265 records
- 6.74% elevated-exposure cases
- Predictors: `CONTAMINANT_FAMILY`, `LOCATION_FINAL`, `JOB_GRP`, `SAMPLE_YEAR`, and `PROTECTION_FLAG`
- Outcome: `ELEVATED_EXPOSURE`

## Repository Structure

```text
Capstone/
│
├── README.md
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   └── 03_Modeling_Hyperparameter_Tuning.ipynb
│
├── data/
│   ├── raw/
│   │   └── PersonalHealthSamples.txt
│   └── processed/
│       ├── df_engineered.csv
│       └── df_model_baseline.csv
├── reports/
│   ├── EDA Writeup_Horinek.pdf
│   ├── Final Report_Lambda_Horinek.pdf
│   ├── FinalProposal_Horinek.pdf
│   ├── Hyperparameter tuning report.pdf
│   ├── Modeling Report.pdf
│   └── Preprocessing Report.pdf