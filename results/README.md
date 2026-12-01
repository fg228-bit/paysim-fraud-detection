# Results

Running the notebook saves these files here:

| File | What it is |
|---|---|
| `metrics.csv` | Recall, Precision, F1 and PR-AUC for every model |
| `fraud_by_type.png` | Fraud cases by transaction type |
| `fraud_amounts.png` | Amounts of fraud transactions |
| `fraud_rate_by_hour.png` | Fraud rate by hour of the day |
| `model_comparison.png` | Recall and PR-AUC for each model vs. the bank rule |
| `precision_recall_curves.png` | Precision-Recall curves for the 3 models |
| `shap_summary.png` | Which features matter most (SHAP) |
| `shap_one_transaction.png` | Why one fraud transaction was flagged (SHAP) |
| `xgboost_model.json` | The trained XGBoost model |
| `versions.txt` | Python and library versions used |
