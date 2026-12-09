# Customer Churn Prediction

Which telecom customers are likely to leave, and what do they have in common?
This project cleans the IBM Telco Customer Churn data, explores the main churn drivers, and compares two classification models that flag customers at risk.

![ROC curves and churn rate by contract type](figures/portfolio-cover.png)

## Key findings

- **26.58% of customers churned** (1,869 of 7,032), so accuracy alone is misleading: predicting "stayed" for everyone already scores 73.42%.
- **Contract type:** month-to-month customers churn at **42.71%**, compared with **11.28%** on one-year and **2.85%** on two-year contracts.
- **Churners are newer and pay more:** median tenure **10 vs 38 months**, median monthly charge **79.65 vs 64.45**.
- **Logistic Regression is the better model:** ROC-AUC **0.836** and recall **57.49%**, ahead of Random Forest.

## Results

Stratified 80/20 train/test split (5,625 train / 1,407 test customers):

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **80.45%** | **64.95%** | **57.49%** | **0.610** | **0.836** |
| Random Forest | 78.61% | 62.46% | 48.93% | 0.549 | 0.813 |

## What I did

1. **Cleaned the data** in pandas: converted `TotalCharges` to numbers and removed 11 new customers with blank charges (7,043 → 7,032 rows); checked duplicates and category labels.
2. **Explored churn drivers:** class balance, churn rate by contract type, tenure and monthly charges by churn, and correlations.
3. **Built scikit-learn pipelines:** scaling for numeric features, one-hot encoding for categories, then Logistic Regression and Random Forest (200 trees).
4. **Evaluated both models** on the test set with accuracy, precision, recall, F1 and ROC-AUC.

## Limitations and next steps

- One train/test split, no hyperparameter tuning, and a fictional company's data.
- Next: tune the decision threshold for recall, try class weights, and use cross-validation.

## Project structure

```
├── notebooks/
│   └── telco_customer_churn.ipynb   # full analysis
├── figures/                         # charts created by the notebook
├── data/raw/                        # dataset (not included, see below)
├── portfolio.json                   # project summary for my portfolio website
└── requirements.txt
```

## How to run

1. Download `WA_Fn-UseC_-Telco-Customer-Churn.csv` from [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and put it in `data/raw/`.
2. Create and activate a virtual environment (Python 3.13):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Open `notebooks/telco_customer_churn.ipynb`, select the `.venv` kernel and click **Run All**.

## Tools

Python · pandas · Matplotlib · seaborn · scikit-learn · Jupyter
