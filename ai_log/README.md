# AI-Agent Log

**Agent used:** Claude Code
**How we worked:** Frank and Joe worked on the code together on Frank's computer, so every prompt and change below was made by both of us.
**Full prompt list:** [`prompts.md`](prompts.md)

## What the agent produced
- **Project ideas and comparison:** 10 project ideas, then a side-by-side table of our top 3.
- **Proposal slides:** the 9-slide pitch deck in [`../slides/`](../slides/), with speaker notes.
- **Data loading code:** the `kagglehub` cell that downloads PaySim into Colab.
- **The full notebook:** exploration charts, 5 behavior features, the bank-rule baseline, undersampling, Logistic Regression / Random Forest / XGBoost, comparison charts, SHAP explanations, the "future" test and the leak check.
- **Repo files:** README, `requirements.txt` and the first draft of the report.
- **Explanations:** plain-English explanations of PR-AUC, F1, recall, precision and each library, which we used to prepare for the presentation.

## What we kept
- The project choice (PaySim money laundering) and the overall plan from the proposal.
- The notebook's structure and all 3 models.
- PR-AUC as the main metric, with recall, precision and F1 alongside it.
- Undersampling **only the training set**, so the test scores stay honest.
- The SHAP charts for explaining predictions.

## What we changed or fixed by hand
1. **Chose the project ourselves.** We narrowed the agent's 10 ideas down to 3, compared them, and picked money laundering (#2) over the riskier Bitcoin project (#3).
2. **Made the repo public.** The agent told us to make the GitHub repo **private**. We corrected it, because our professor needs to clone and test it from the URL.
3. **Picked our own repo name.** The agent suggested `follow-the-money`. We used `paysim-fraud-detection` because it says what the project is.
4. **Checked the agent's numbers before presenting.** The slides were written before we had the data. We ran a check cell in Colab ourselves and confirmed 8,213 frauds, 0.13%, and 16 caught by the bank rule.
5. **Fixed our own understanding of the metrics.** We explained F1 and PR-AUC back to the agent in our own words, and it corrected two mistakes before we presented.
6. **Turned down an extra dataset.** After our professor asked about real data, the agent suggested adding the IEEE-CIS real-transaction dataset. We decided not to, to stay with the approved plan.
7. **Waited for approval.** We didn't start the analysis until the professor approved the proposal, even though the data was already loading.
8. **Asked for simpler code.** The first notebook used a scoring function with a dictionary, f-strings and a list trick. We asked for the most basic version possible, and it was rewritten with plain `print` and `round`.
9. **Asked for every result to be saved.** The first notebook only showed results on screen. We had it save all charts, the metrics table and the model to `results/` so the professor can compare.

10. **Ran the full project ourselves.** We ran the notebook end to end in Colab on the real 6.3 million rows. Those runs are where every number in the README and report comes from, since the agent could only test on fake data.
11. **Rewrote the notebook explanations in a plainer style.** We removed the bold text and code formatting from the explanations in Steps 1–7 (for example, "table called `df`" became "table called df", and "**What this shows:**" became "What this shows:") so the notebook reads more like normal sentences.
12. **Added our own limitation.** In the Limitations section we added that banks usually don't release their labeled fraud transactions or how they identify fraud, for security reasons. This came from our professor's question about real data during the proposal.

## Problems we ran into with the agent
- **It couldn't download the data itself.** Kaggle was blocked in the agent's workspace, so it gave us code to run in Colab instead.
- **It tested the code on fake data.** Because it couldn't get the real CSV, it checked that every cell ran using made-up data with the same columns. The real numbers only came from our own Colab run.
- **It wrote some conclusions before seeing results.** We had to check that the "What we learned" section matched our real numbers.

## What we learned about working with an AI coding agent
- **It's fast, but it doesn't know our situation.** The private-repo advice was reasonable in general but wrong for our class. We had to know our own requirements.
- **Verify every number.** The agent's slide numbers turned out to be right, but we only knew that because we checked them against the real data.
- **Ask it to explain, then explain it back.** Saying the metrics in our own words exposed two misunderstandings we would have repeated in front of the class.
- **Be specific about the level you want.** "Beginner friendly and very basic" changed the code a lot. Without saying it, we got code that was correct but harder to explain.
