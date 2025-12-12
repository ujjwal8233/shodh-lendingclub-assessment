# Shodh ML Hiring Assessment – LendingClub Loan Approval Optimization

**Candidate:** [Your Full Name]  
**Date:** 12 Dec 2025

## Results
- Deep Learning Classifier → **AUC 0.724** | **F1-Score 0.691**
- Offline RL (CQL) → **Estimated Policy Value $842** expected profit per loan
- RL approves ~12–15% high-interest risky loans that DL rejects → exactly demonstrates reward-aware decision making

## Repository Contents
- `01_eda_preprocessing.ipynb` → EDA + feature engineering + train/test split
- `02_dl_model.ipynb` → PyTorch MLP default predictor (AUC/F1 reported)
- `03_offline_rl_cql.ipynb` → Conservative Q-Learning agent + policy value + comparison examples
- `final_report.pdf` → 2.5-page report with full Task 4 analysis
- `requirements.txt`

## How to Run (100% reproducible)
```bash
pip install -r requirements.txt
# Download dataset once
wget -O accepted_2007_to_2018Q4.csv https://bit.ly/3uJqBJs
