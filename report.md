# Follow the Money: Detecting Money Laundering with Machine Learning

**FIN 410 – Project 2** | Frank Giaquinto (fg228@njit.edu) & Joe (jpu4@njit.edu) | AI coding agent: Claude Code

## 1. The question
Banks often catch money laundering with simple rules, like flagging any transfer over $200,000. Criminals can dodge that by keeping each transfer under the limit. We asked: **can machine learning catch the laundering transfers that a simple bank rule misses?**

## 2. Data
We used **PaySim** (Kaggle, `ealaxi/paysim1`): 6,362,620 mobile-money transactions over 30 days, simulated from real logs because real bank data is private. Only **8,213 (0.13%)** are fraud.

Key findings from exploring the data:
- **All fraud is in TRANSFER and CASH_OUT.** That's the laundering pattern: move the money, then withdraw it as cash.
- **Fraudsters drain the account.** 97.6% of fraud transactions take the sender's balance to $0, compared with 23.8% of normal ones.
- **Fraud amounts are bigger.** The median fraud is about $441,000, compared with about $75,000 for normal transactions. But many frauds are small, which a $200K rule can't catch.
- **The fraud rate jumps at night.** Fraudsters keep going while normal customers are asleep.
- **The bank's rule catches only 16 of 8,213 frauds (0.2%).** When it flags something it's right, but it misses almost everything.

## 3. Method
1. We kept only TRANSFER and CASH_OUT (about 2.77 million transactions).
2. We added 5 behavior features: transaction type, hour of day, whether the account was emptied, and two "balance errors" (money that doesn't add up on the sender's or receiver's side).
3. We split the data 80/20 into training and testing sets, keeping the same fraud rate in both.
4. Because fraud is so rare, we **undersampled the training set** to 10 normal transactions per fraud. The test set was left untouched, so it reflects the real fraud rate.
5. We trained **Logistic Regression**, **Random Forest** and **XGBoost**, flagging a transaction when its fraud score was 0.5 or higher.
6. We scored every model with **recall, precision, F1 and PR-AUC**. Accuracy is useless here: predicting "never fraud" is already 99.87% accurate.

## 4. Results
| Model | Recall | Precision | F1 | PR-AUC |
|---|---|---|---|---|
| Bank rule ($200K) | 0.002 | 1.000 | 0.004 | 0.005 |
| Logistic Regression | 0.825 | 0.364 | 0.505 | 0.688 |
| **Random Forest** | **0.997** | **0.983** | **0.990** | **0.998** |
| XGBoost | 0.998 | 0.947 | 0.972 | 0.997 |
| XGBoost (no balance columns) | 0.495 | 0.150 | 0.230 | 0.363 |
| XGBoost (future test: days 21–30) | 0.999 | 0.999 | 0.999 | 1.000 |

In the test set (554,082 transactions, 1,643 frauds), the bank rule caught **3** frauds. XGBoost caught **1,639**, missed 4, and raised 92 false alarms. Random Forest had the best PR-AUC (0.998), just ahead of XGBoost (0.997). Both beat our 0.90 goal.

Figures are in `results/`. The SHAP summary chart (`results/shap_summary.png`) shows which features drive the predictions.

## 5. What worked
- **Every machine learning model beat the bank rule** by a wide margin: recall of 0.83–1.00 versus 0.002.
- **Our behavior features helped.** XGBoost's PR-AUC rose from 0.917 with the raw columns alone to 0.997 with our features (notebook Step 9e).
- **The tree models were the strongest.** Random Forest and XGBoost beat the simpler Logistic Regression, which can only draw one straight dividing line.
- **The model held up on "future" data.** Trained on days 1–20 and tested on days 21–30, XGBoost scored a PR-AUC of 1.000.
- **SHAP made the model explainable.** We can show why a specific transaction was flagged, which a bank investigator would need.

## 6. What did not work (limitations)
- **The scores are probably too good to be true.** The dataset's own description says fraud transactions in PaySim were **cancelled**, so their balance columns look unusual and may "leak" the answer. Our leak check (Step 9f) drops all balance columns. PR-AUC falls from 0.997 to **0.363**, and only 15% of alerts are real fraud. So most of the near-perfect score comes from the balance columns. Even so, the no-balance model still catches about half the fraud (recall 0.495) versus 0.2% for the bank rule, and its PR-AUC is far above random guessing (about 0.003).
- **Logistic Regression struggled.** It caught 82.5% of fraud, but only 36% of its alerts were real (PR-AUC 0.688). The fraud patterns aren't a simple straight line.
- **The "future" test is easier than it looks.** PaySim has far fewer normal transactions after day 20 (134,154 vs. 2.64 million before), so 2.1% of that period is fraud versus about 0.2% earlier. A near-perfect score there is less impressive than it sounds.
- **PaySim is simulated.** Real transaction data is messier, so real-world results would likely be lower.
- **We used a fixed 0.5 cutoff.** A real bank would tune the cutoff to match how many alerts its investigators can handle.

## 7. Working with an AI coding agent
We used Claude Code to brainstorm the project, build the proposal slides, write the notebook and draft this repo. The full prompt list is in `ai_log/prompts.md`. What we learned:
- **It's fast, but it doesn't know our requirements.** It suggested a private GitHub repo. We corrected it because our professor has to clone the project.
- **Check every number it gives you.** We verified the slide numbers against the real data in Colab before presenting.
- **Explaining it back is the best test.** When we described PR-AUC and F1 in our own words, the agent caught two mistakes in our understanding.
- **Ask for the level you need.** Asking for "beginner friendly and very basic" code made the notebook much easier for us to understand and present.
- **It can't always run things itself.** Kaggle was blocked in the agent's workspace, so it tested the code on fake data. Only our own Colab run produced the real results.

## 8. Conclusion
A simple $200K rule caught 3 of 1,643 frauds in our test set, while Random Forest and XGBoost caught over 99% with few false alarms. But PaySim's balance columns may give away the answer, so the "no balance columns" model (PR-AUC 0.363, catching about half the fraud) is the more honest estimate of what this approach could do on real bank data. That is still a large improvement over the rule.
