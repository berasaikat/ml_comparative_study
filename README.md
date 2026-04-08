# Home Credit Default Risk - ML Comparative Study

## Project Status: 🚧 **Setup Phase - Not Yet Implemented**

This project is currently in the initial planning and requirements phase. No code has been implemented yet.

## Overview

A comprehensive machine learning comparative study for the Home Credit Default Risk prediction problem. This project will implement, evaluate, and compare multiple ML models including:

- Logistic Regression
- Decision Trees
- Random Forest
- XGBoost
- LightGBM
- Stacking Ensemble

## Project Structure (Planned)

```
project/
├── data/
│   ├── raw/           # Original Kaggle data
│   ├── processed/     # Intermediate processed data
│   └── features/      # Final feature matrices
├── src/
│   ├── preprocessing/ # Data cleaning & feature engineering
│   ├── models/        # Model training scripts
│   ├── evaluation/    # Metrics & statistical tests
│   └── explainability/# SHAP, LIME analysis
├── notebooks/         # Analysis notebooks
├── outputs/           # Generated artifacts
├── reports/           # Figures, metrics, model cards
└── mlruns/           # MLflow tracking
```

## Requirements

See `requirements.txt` for complete list (to be created). Key dependencies:
- pandas, numpy, scikit-learn
- xgboost, lightgbm
- shap, lime
- optuna, mlflow
- imbalanced-learn

## Phases

| Phase | Description |
|-------|-------------|
| 1 | Environment Setup & Data Acquisition |
| 2 | Exploratory Data Analysis |
| 3 | Data Preprocessing & Feature Engineering |
| 4 | Feature Selection |
| 5 | Model Training & Hyperparameter Tuning |
| 6 | Rigorous Evaluation & Statistical Testing |
| 7 | Probability Calibration |
| 8 | Model Interpretability (SHAP + LIME) |
| 9 | Reporting & Reproducibility |

## Getting Started

```bash
# Clone repository
git clone <repo-url>

# Create virtual environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Install dependencies (once requirements.txt is created)
pip install -r requirements.txt
```

## Status Updates

Check back for implementation progress. Each step in the requirements document will be implemented sequentially.