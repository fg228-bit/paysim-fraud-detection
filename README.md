# Follow the Money: Detecting Money Laundering with Machine Learning

**FIN 410 – Project 2**

| Team member | NJIT email | Main role |
|---|---|---|
| Frank Giaquinto | fg228@njit.edu | Data exploration, features, bank-rule baseline, slides |
| Joe | jpu4@njit.edu | Model training, evaluation, SHAP, report |

We wrote and ran the code together on Frank's computer.

AI coding agent: **Claude Code** (see [`ai_log/`](ai_log/))

---

## The problem
Criminals launder money by **transferring** it to another account and then quickly **cashing it out**. Banks often catch this with simple rules like "flag any transfer over $200,000." Those rules are easy to dodge by staying under the limit.

**Our question:** Can machine learning catch the money-laundering transfers that a simple bank rule misses?

## The dataset
| | |
|---|---|
| **Name** | PaySim: Synthetic Financial Datasets for Fraud Detection |
| **Source** | Kaggle: https://www.kaggle.com/datasets/ealaxi/paysim1 |
| **Created by** | E. A. Lopez-Rojas, A. Elmir and S. Axelsson, "PaySim: A financial mobile money simulator for fraud detection," EMSS 2016 |
| **Size** | 6,362,620 transactions, 11 columns, one CSV (about 470 MB; 178 MB zipped) |
| **Fraud** | 8,213 cases (0.13%), all in TRANSFER and CASH_OUT |
| **License** | CC BY-SA 4.0 (as listed on the Kaggle page) |

PaySim is **simulated** from one month of real mobile-money logs, because real bank transaction data is private.

**The data is not stored in this repo** (it's too large for GitHub). The notebook downloads it automatically from Kaggle with `kagglehub`.

## Our approach
1. **Explore** the data: fraud by type, fraud amounts, fraud by hour, drained accounts.
2. **Filter** to TRANSFER and CASH_OUT, the only types with fraud.
3. **Build 5 behavior features:** `is_transfer`, `hour`, `emptied` (account went to $0), `error_orig` and `error_dest` (balances that don't add up).
4. **Split** 80% training / 20% testing (stratified, `random_state=42`).
5. **Baseline:** score the bank's $200K rule (`isFlaggedFraud`).
6. **Fix class imbalance:** undersample the **training set only** to 10 normal transactions per fraud (`imbalanced-learn`).
7. **Train 3 models:** Logistic Regression, Random Forest, XGBoost.
8. **Score** with Recall, Precision, F1 and **PR-AUC** (main metric). We don't use accuracy, because saying "never fraud" is already 99.87% accurate.
9. **Extra checks:** XGBoost with raw columns only, a leak check without any balance columns, and a "future" test (train on days 1–20, test on days 21–30).
10. **Explain** the model with SHAP.

## Results
Test set: 20% of TRANSFER and CASH_OUT transactions (554,082 transactions, 1,643 frauds). All numbers below come from [`results/metrics.csv`](results/metrics.csv).

| Model | Recall | Precision | F1 | PR-AUC |
|---|---|---|---|---|
| Bank rule ($200K) | 0.002 | 1.000 | 0.004 | 0.005 |
| Logistic Regression | 0.825 | 0.364 | 0.505 | 0.688 |
| **Random Forest** | **0.997** | **0.983** | **0.990** | **0.998** |
| XGBoost | 0.998 | 0.947 | 0.972 | 0.997 |
| XGBoost (no balance columns) | 0.495 | 0.150 | 0.230 | 0.363 |
| XGBoost (future test: days 21–30) | 0.999 | 0.999 | 0.999 | 1.000 |

**In plain numbers:** the bank rule caught **3 of 1,643** frauds in the test set. XGBoost caught **1,639**, with 92 false alarms out of 552,439 normal transactions. Our behavior features raised XGBoost's PR-AUC from 0.917 (raw columns only) to 0.997.

**Leak check:** PaySim cancels fraud transactions, so the balance columns may give away the answer. Without any balance columns (only amount, type and hour), XGBoost's PR-AUC drops to **0.363**, and it still catches about half the fraud (recall 0.495). That's a more realistic estimate of real-world performance, and it's still far better than the bank rule (0.005) or random guessing (about 0.003).

**Saved figures** (in [`results/`](results/)):
- `fraud_by_type.png`, `fraud_amounts.png`, `fraud_rate_by_hour.png`: data exploration
- `model_comparison.png`, `precision_recall_curves.png`: model results
- `shap_summary.png`, `shap_one_transaction.png`: model explanations
- `xgboost_model.json`: the trained XGBoost model
- `versions.txt`: the Python and library versions used

Full write-up: [`report.md`](report.md) | Slides: [`slides/`](slides/)

## How to reproduce everything from a fresh clone

### Option 1: Google Colab (easiest, what we used)
1. Go to https://colab.research.google.com → **File → Open notebook → GitHub**.
2. Paste `https://github.com/fg228-bit/paysim-fraud-detection` and open `FIN_410_Project_2_Frank_and_Joe.ipynb`.
3. Click **Runtime → Run all**. It takes a few minutes.
4. The notebook downloads the data, trains every model, and saves all figures and tables to `results/`. The last code cell downloads `results.zip`.

### Option 2: On your own computer
Requires Python 3.13 (tested) and about 4 GB of free RAM.
```bash
git clone https://github.com/fg228-bit/paysim-fraud-detection.git
cd paysim-fraud-detection
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook FIN_410_Project_2_Frank_and_Joe.ipynb
```
Then click **Run → Run All Cells**. The results are saved in `results/`.

**If Kaggle asks for a login:** create a free Kaggle account, go to **Settings → API → Create New Token**, then run `import kagglehub; kagglehub.login()` and paste your username and key.

**Same results every time:** every random step uses `random_state=42`, so a re-run should match `results/metrics.csv`.

## Repository contents
```
├── README.md                              ← this file
├── FIN_410_Project_2_Frank_and_Joe.ipynb  ← all code: exploration, features, models, results
├── requirements.txt                       ← pinned library versions
├── report.md                              ← short write-up of findings
├── results/                               ← saved figures, metrics table, model file
├── ai_log/                                ← prompts given to Claude Code + notes on what we kept and fixed
└── slides/                                ← presentation slides
```
