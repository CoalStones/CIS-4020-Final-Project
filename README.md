# Predicting Diabetes from Health Survey Responses

CIS 4020 group project: binary classification of diabetes/prediabetes using the
CDC Diabetes Health Indicators dataset.

## Research question

How accurately can health survey responses identify individuals with diabetes or
prediabetes, and which health and lifestyle indicators contribute most to that prediction?

## Data

- **Source:** [CDC Diabetes Health Indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators).
- **Size:** 253,680 respondents, 21 features.
- **Target:** `Diabetes_binary` (0 = no diabetes, 1 = prediabetes or diabetes).

Download the CSV from https://archive.ics.uci.edu/static/public/891/data.csv and save it as:

```
content/cdc_diabetes.csv
```

## Setup

Requires **Python 3.11**.

```bash

pip install -r requirements.txt
```

## How to run

1. Open `CIS_4020_Project.ipynb` in VS Code or Jupyter
   (for Jupyter, also run `pip install notebook`).
2. Run all cells (**Restart & Run All**).

All random values use `RANDOM_SEED = 42`, so results are reproducible.

## Pipeline

| Section | What it does |
|---|---|
| 1. Problem framing | Research question, task setup, success metrics (MCC, recall) |
| 2. Data loading | Load and describe the dataset |
| 3. Data cleaning | Missing/impossible values, duplicates, outliers (drops 584 rows with BMI > 70) |
| 4. Exploratory analysis | BMI and blood pressure patterns, chi-square feature ranking |
| 5. Feature engineering | BMI categories and day-count bands; group-based train/test split so identical rows never appear in both sets |
| 6. Modeling | Baselines, per-group models, logistic regression, decision trees (5-fold grouped cross-validation) |
| 7. Evaluation | Test-set results, confusion matrix, feature importance vs. chi-square |
| 8. Reflection | Limitations, ethics, future work |

## Results

Final model: **logistic regression** with balanced class weights.

| Metric (test set) | Value |
|---|---|
| MCC | 0.36 (baseline: 0) |
| Recall | 0.76 |
| Precision | 0.31 |

The strongest indicators were general health, high blood pressure, BMI and high cholesterol.
The model is suitable for flagging people for screening, not for diagnosis.

## Repository contents

- `CIS_4020_Project.ipynb`: full analysis notebook
- `requirements.txt`: Python dependencies
- `README.md`: this file

## Authors

Cameron Schulz
Cole Dickson
Jayden Revelpulle
Sukhman Dhaliwal
