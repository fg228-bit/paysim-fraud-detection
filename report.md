Project 2 Report: Detecting Money Laundering with Machine Learning

FIN 410 | Frank Giaquinto (fg228@njit.edu) and Joe (jpu4@njit.edu)

What we wanted to find out

Money laundering is when criminals try to make dirty money look clean. One common way to do it is to move money into another account and then take it out as cash right away, so it's hard to trace where it came from.

Banks try to catch this, but a lot of the time they use simple rules. A common example is flagging any transfer over $200,000. The problem with a rule like that is that it's easy to get around. If a criminal knows about the limit, they can just keep every transfer under it.

So our question was pretty simple: can a machine learning model catch the money laundering transfers that a basic bank rule misses?

The data

We used a dataset called PaySim, which we got from Kaggle. It has about 6.36 million mobile-money transactions over 30 days. Each row has the type of transaction, the amount, the balances of the sender and receiver before and after, and a label that says if it was fraud or not.

PaySim is simulated data, not real bank data. It was built from one month of real logs from a mobile-money company, but the actual data was turned into a simulation. We used it because banks don't share real fraud data. They have to protect customer privacy, and they also don't want criminals to see what gets caught.

The hardest part of this dataset is that fraud is very rare. Only 8,213 of the 6.36 million transactions are fraud, which is about 0.13%. That's about 1 in every 775 transactions.

What we found when we explored the data

Before building any models, we looked at the data to see if fraud had any patterns. A few things stood out:

All of the fraud happens in just two types of transactions, TRANSFER and CASH_OUT. The other three types (PAYMENT, CASH_IN and DEBIT) have no fraud at all. This matches how laundering works: move the money, then cash it out.
Almost every fraud (97.6%) takes all the money out of the account, leaving it at $0. Only about 24% of normal transactions do that.
Fraud amounts are usually bigger. The median fraud was about $441,000 and the median normal transaction was about $75,000. But a lot of frauds were small too, and a $200K rule would never catch those.
Fraud jumps in the early morning. Around 4 to 5 AM, about 22% of all transactions are fraud. We think this is because normal customers are asleep but the fraud keeps going.
The bank's $200K rule, which is a column in the dataset, only caught 16 of the 8,213 frauds. It was right every time it flagged something, but it flagged almost nothing.
How we built the models

Step 1: Cleaning the data. Since only TRANSFER and CASH_OUT had fraud, we removed the other transaction types. That left about 2.77 million rows to work with.

Step 2: Adding features. Features are the clues the model uses to make a guess. We kept the original amount and balance columns and added 5 new ones:

Whether the transaction was a transfer or a cash out
The hour of the day (0 to 23)
Whether the sender's account was emptied to $0
Two "balance error" columns. Normally, the old balance minus the amount should equal the new balance. These columns measure how much money doesn't add up on the sender's side and on the receiver's side.

Step 3: Splitting the data. We used 80% of the data to train the models and kept 20% to test them. The test data is like a final exam, since the model never sees it while it's learning. We made sure both parts had the same fraud rate.

Step 4: Fixing the rare fraud problem. Because fraud is so rare, a model can get lazy and just guess "not fraud" every time. To stop this, we undersampled the training data. We kept all 6,570 frauds in the training set and only 10 normal transactions for each one, which cut it from about 2.2 million rows down to 72,270. We only did this to the training data. The test data stayed the same, so our scores show how the models would do on real-looking data.

Step 5: Training the models. We trained three models, going from simple to more advanced:

Logistic Regression, which basically draws one straight line to separate fraud from normal transactions
Random Forest, which is 100 decision trees that vote on the answer
XGBoost, which builds trees one after another, with each one trying to fix the mistakes of the last one

Step 6: Scoring the models. We didn't use accuracy, because a model that says "not fraud" every single time would be 99.87% accurate and still catch nothing. Instead we used:

Recall: out of all the real fraud, how much did the model catch?
Precision: out of everything the model flagged, how much was actually fraud?
F1: a mix of recall and precision
PR-AUC: an overall score from 0 to 1 that checks the model at every level of strictness. This was our main score, and our goal from the proposal was 0.90 or higher.
Results

The test set had 554,082 transactions and 1,643 of them were fraud.

Model	Recall	Precision	F1	PR-AUC
Bank rule ($200K)	0.002	1.000	0.004	0.005
Logistic Regression	0.825	0.364	0.505	0.688
Random Forest	0.997	0.983	0.990	0.998
XGBoost	0.998	0.947	0.972	0.997
XGBoost (no balance columns)	0.495	0.150	0.230	0.363
XGBoost (future test, days 21-30)	0.999	0.999	0.999	1.000

The bank rule only caught 3 of the 1,643 frauds in the test set. XGBoost caught 1,639 of them, and it only had 92 false alarms out of more than 550,000 normal transactions. That means a bank using it wouldn't be buried in alerts.

Random Forest had the best overall score at 0.998, but it was basically tied with XGBoost at 0.997. Random Forest was a little better at only flagging real fraud, and XGBoost was a little better at catching all of it. Both of them easily beat our 0.90 goal.

Logistic Regression was the weakest of the three. It caught 82.5% of the fraud, which is still way better than the rule, but only about a third of its alerts were real fraud. We think this is because it can only draw one straight line, and the fraud patterns are more complicated than that.

We also wanted to know if our new features actually helped. We trained XGBoost once with just the original columns and got a PR-AUC of 0.917. With our features added, it went up to 0.997, so they made a clear difference.

To understand why the model was making its decisions, we used a tool called SHAP. It shows which features pushed the model toward "fraud" or "normal." The most important feature was our balance error on the sender's side.

What didn't work as well

Our scores looked almost too good, so we decided to check them. The SHAP chart showed that the top three clues the model used were all about account balances. Then we found that the dataset's description says fraud transactions in PaySim were cancelled. Because of this, their balances look strange in a way that real fraud might not. Basically, the balance columns give away the answer.

To test how much this mattered, we trained XGBoost again without any of the balance columns. It only got to use the amount, the type of transaction, and the hour. The PR-AUC dropped from 0.997 all the way down to 0.363, and only 15% of its alerts were real fraud. This told us that most of our near-perfect score came from a quirk in the simulated data, not from the model being amazing.

Still, this version caught about half of the fraud (recall of 0.495), compared to 0.2% for the bank rule. It also did more than 100 times better than random guessing. So even in the worst case, machine learning was a big improvement over the rule. We think this 0.363 score is the more honest guess of how our approach would do on real bank data.

We also tried training the model on the first 20 days and testing it on the last 10, to see if it could predict "future" transactions. That got a perfect score of 1.000. But when we looked closer, we found that PaySim has a lot fewer normal transactions after day 20 (about 134,000 compared to 2.64 million before). That means about 2.1% of that time period is fraud, compared to 0.2% before, which makes the test a lot easier than real life. So we don't think that perfect score means much.

There are a few other limitations too. The data is simulated, and real bank data would be a lot messier. We also used a fixed cutoff of 0.5 to decide what gets flagged. A real bank would probably adjust that cutoff based on how many alerts their investigators can handle.

Working with an AI coding agent

For this project we used Claude Code, an AI coding agent. It helped us write the code for the notebook and set up our GitHub files, and explained what the different metrics and libraries meant. We worked on the code together on Frank's computer, made the decisions, ran everything on the real data in Google Colab, and checked the results ourselves.

A few things we learned from using it:

It's really fast, but it doesn't know what your class needs. For example, it told us to make our GitHub repo private, which wouldn't work because our professor has to be able to clone it.
You can't just trust its numbers. It couldn't download the data itself, so it tested the code on fake data. Only our own run in Colab gave us the real results.
Explaining things back to it in our own words was helpful. When we described F1 and PR-AUC to it, it caught a couple of things we had wrong before we presented.
Being specific about what you want makes a big difference. When we asked for basic, beginner friendly code, the notebook got a lot easier for us to follow and explain.
Conclusion

The $200K bank rule barely catches any fraud, only 3 out of 1,643 in our test. Our machine learning models caught almost all of it in PaySim. But a lot of that success came from the balance columns giving away the answer. When we took those out, the model still caught about half of the fraud, which is much better than the rule. We think that's the more realistic result, and it shows that machine learning is still worth using to catch money laundering, as long as you're careful about checking your results.
