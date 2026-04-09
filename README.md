# Fraud Detection & Investigation System

End-to-end fraud detection project on 590,000+ real transactions 
from the IEEE-CIS Kaggle dataset.

## What This Project Does
- Detects fraudulent transactions using XGBoost (0.924 AUC)
- Explains individual predictions using SHAP feature attribution
- Applies causal inference (DoWhy, Difference-in-Differences) to identify fraud drivers
- Integrates LLM (Gemini API) to auto-generate plain English fraud summaries

## Key Findings
- Credit cards carry 4.36 percentage points higher fraud probability than debit
- Missing billing address = 5x higher fraud rate
- Single-use cards have the highest fraud rate at 4.2%
- mail.com email domain has 19% fraud rate vs 3.5% average

## Stack
Python, XGBoost, SHAP, DoWhy, Scikit-learn, Pandas, Gemini API

## Dataset
IEEE-CIS Fraud Detection — Kaggle
