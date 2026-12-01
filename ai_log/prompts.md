# Prompts given to Claude Code

All prompts are listed in order. Spelling and typos are cleaned up, but the wording and meaning are ours. The short note under each one says what the agent did.

---

## Session 1: Picking the project and writing the proposal (Oct 21, 2026)

**1.** *(pasted the full Project 2 assignment)* "I was thinking something along the lines of cybersecurity / financial crimes. What do you think? Give me options related to that, as well as some other unrelated ones that I can do and that can be easy. Also tell me if a financial crime project could be easy to do here."
> Agent suggested 6 security/financial-crime ideas (credit card fraud, money laundering with PaySim, Bitcoin with Elliptic, phishing URLs, SMS scams, network intrusion) plus 4 non-security ideas. It warned about class imbalance and said to use precision/recall/PR-AUC instead of accuracy.

**2.** "I'm between 2 and 3. What do you think?"
> Agent compared money laundering (PaySim) with illicit Bitcoin (Elliptic) and recommended PaySim as the safer choice.

**3.** "Give me a list of 2, 3 and 4 so I can look at them together and narrow it down."
> Agent made a comparison table of the three options: data, tools, metric, difficulty, risk.

**4.** "Is #2 going to be fine for me and you to complete?"
> Agent explained why PaySim is doable (one clean CSV, standard models, runs on free Colab) and flagged the two risks: class imbalance and synthetic data.

**5.** "Let's do number 2. Frank fg228@njit.edu, Joe jpu4@njit.edu. We are going to use you / Claude Code, so make the slide pitch for this. It should be easy to read, meet all the requirements, and be visually appealing."
> Agent built the 9-slide proposal deck (`slides/Project2_Proposal_Frank_Joe.pptx`) with speaker notes.

**6.** "Get the file we will be using (the transaction CSV) and return it here, or tell me where to get it if you can't."
> Agent couldn't reach Kaggle from its workspace, so it gave us `kagglehub` code to load the data straight into Colab.

**7.** "So should I make a new notebook on Colab?"

**8.** *(pasted the first 5 rows of the data from Colab)*
> Agent explained each column and gave us a check cell to verify the numbers on our slides.

**9.** *(pasted the check results: 8,213 frauds, 0.13%, 16 caught by the bank rule)*
> Agent confirmed every number on the slides matched the real data.

**10.** "Explain why it's worth building."

**11.** *(screenshot of GitHub "Create a new repository" page)* "To prep, what should I do?"
> Agent suggested settings for the repo, including a **private** repo.

**12.** "I have to be able to send the URL to my professor so he can clone it and then test it."
> Agent changed its advice to a **public** repo.

**13.** "Resend the new steps for creating the repository."

**14.** "This is it: https://github.com/fg228-bit/paysim-fraud-detection"

## Session 2: Presenting the proposal (Oct 22, 2026)

**15.** *(screenshot of the Success metrics box)* "Explain what this is so I can talk about it."

**16.** "Give me PR-AUC and F1 in an easy-to-remember way."

**17.** "So F1 is determining whether the model is actually catching everything, and the right ones, and PR-AUC is judging what the cutoff is and how strict it can be?"
> Agent corrected two parts of our explanation: F1 is measured at one cutoff, and PR-AUC doesn't pick the cutoff, it tests all of them.

**18.** *(screenshot of the Python libraries box)* "Explain bullets 2–4."

**19.** "Put this together with F1 and PR-AUC as an easy-to-read sheet for when I'm presenting."

**20.** *(screenshot of the dataset slide)* "How do I explain this graph?"
> Agent noticed the chart showed 1–5 instead of transaction type names and told us what each bar was.

**21.** "Can we get real transaction data? Our professor asked, but I told him banks don't like to give it out."
> Agent confirmed real laundering data isn't public and suggested adding the IEEE-CIS real-transaction dataset as an extra check.

**22.** "Approved. He asked if we can find that, but I told him why we can't."

**23.** "We do not have to add that."

## Session 3: Building the project (Nov 24, 2026)

**24.** *(uploaded our Colab notebook)* "Finish the project here and return the complete file. Keep it beginner friendly and very basic, while still being correct."
> Agent wrote the full notebook: exploration, features, bank-rule baseline, undersampling, 3 models, comparison charts, SHAP, and a "future" test. It tested every cell on fake data with the same columns (Kaggle was blocked in its workspace).

**25.** *(screenshot of the GitHub repo)* "Where do I upload everything?"

## Session 4: Cleaning up for submission (Dec 1, 2026)

**26.** "Are all of the formulas and content in the Jupyter notebook as basic as they can be?"
> Agent listed which parts could be simpler (the scoring function, the summary cell, number formatting) and which parts had to stay for the results to be correct.

**27.** *(pasted the repository requirements)* "Return everything that's missing here. For the AI log, create one and add the changes that I made."
> Agent updated the notebook to save every figure, table and the model to `results/`, made the scoring function simpler, added a leak check, and wrote the README, `requirements.txt`, this AI log and the report.

**28.** *(uploaded our edited notebook with the real Colab results; paraphrased)* "Update the notebook with our formatting changes and update the AI log."
> Agent found our edits by comparing our notebook with its last version, merged them into the new notebook, and filled the README and report tables with our real Colab results.
