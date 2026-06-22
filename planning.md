# TakeMeter — Planning Document

**Project:** AI201 Project 3 | Signal vs. Noise Classifier for r/algotrading  
**Author:** Precious Solomon Muwanguzi  
**Status:** Living document — updated before each new phase

---

## 1\. Community

**Community:** r/algotrading

I chose this community for a reason that goes beyond academic convenience: the discourse quality problem here has real stakes. People are deploying real capital based on what they read and share in this space. A post that looks rigorous and turns out to be a narrative fiction built on an overfit backtest can genuinely damage someone's financial position. The ability to automatically filter that out is not a toy problem.

The community is also exceptionally well-suited for classification because the signal-to-noise distinction is already a live, contested topic within the community itself. Regular members actively call out posts that lack rigorous metrics. The labels I chose reflect distinctions that the community already cares about — I'm not imposing external categories onto a population that doesn't recognize them.

**Why the discourse is varied enough to be interesting:** r/algotrading hosts everyone from self-taught retail traders who just discovered RSI crossovers to systematic fund managers sharing genuine quantitative research. The variance in sophistication spans at least 4 orders of magnitude. A post asking "is the golden cross still profitable?" and a post sharing a walk-forward validated stat-arb strategy with slippage modeling both exist in the same feed. That range is exactly what makes a classifier useful and challenging to build.

---

## 2\. Label Taxonomy

### `robust_strategy`

**Definition:** The post shares a backtest, live trading result, or strategy that explicitly includes at least one risk-adjusted performance metric (Sharpe ratio, Sortino ratio, Calmar ratio, or Max Drawdown) AND addresses at least one form of data hygiene (out-of-sample testing, slippage modeling, survivorship bias handling, or look-ahead bias mitigation).

Both conditions must be present. A post with a Sharpe ratio but no OOS split is not `robust_strategy`. A post with OOS split but only net profit reported is not `robust_strategy`. The conjunction is the definition.

**Example 1:**

"My mean reversion strategy on SPY 1-minute bars. IS: 2022–2024. OOS: Jan–Mar 2025\. OOS Sharpe: 2.14, Max DD: \-6.8%, CAGR: 34.2%. Slippage modeled at 0.5 bps per side. Still holding up in live paper trading."

*Why this qualifies:* Risk metric (Sharpe, Max DD) present. Explicit IS/OOS split. Slippage modeled. The post is reporting honestly, including a live validation step.

**Example 2:**

"Pairs trading on KO/PEP. IS: 2019–2022. OOS: 2023–2024. OOS Sharpe 1.87, Max DD \-9.4%. OOS numbers are materially lower than IS — I expected some overfitting and I document it here."

*Why this qualifies:* Risk metrics present. IS/OOS split explicit. The author acknowledges degradation rather than hiding it — that honesty is itself a marker of rigorous methodology.

---

### `structural_insight`

**Definition:** The post discusses market mechanics, execution infrastructure, quantitative methodology, risk management principles, or regime dynamics at a level that would be actionable for someone building or improving a trading system — without pitching a specific strategy or claiming verifiable PnL.

The distinguishing feature is that `structural_insight` posts teach you *how to think*, whereas `robust_strategy` posts show you *what they built*. A post explaining why naive backtests overstate edge is `structural_insight`. A post sharing actual backtest numbers is `robust_strategy`.

**Example 1:**

"Stop treating your backtests as proofs of concept. A backtest is a hypothesis. The moment your strategy touches live capital, you're running an experiment on a non-stationary distribution. What worked in 2019–2022 may not work in 2024 because the market regime shifted after COVID liquidity injection unwound."

*Why this qualifies:* No PnL claimed. The post provides a conceptual framework (backtest as hypothesis, market regime as context) that changes how a reader approaches strategy development. Actionable without being a pitch.

**Example 2:**

"Futures roll is one of the most underappreciated sources of look-ahead bias in commodity backtests. Using naive back-adjusted data distorts the magnitude of price changes. For ML models, this ruins your feature magnitudes. Use ratio-adjusted or unadjusted contracts with explicit roll handling instead."

*Why this qualifies:* Specific, technical, actionable. A reader building an ML strategy on futures data can directly apply this. No strategy pitch, no PnL, just methodology.

---

### `retail_noise`

**Definition:** The post contains beginner questions, emotional reactions to market events, strategy pitches that lack any risk-adjusted metrics or data hygiene discussion, or claims of exceptional PnL that rely on naive technical indicators without addressing the conditions under which those results were generated.

`retail_noise` does not mean low-effort or unintelligent. It means the post provides no signal toward understanding what makes a trading strategy robust. A sincere question from a beginner is `retail_noise` by this definition — not because the question is bad, but because it does not contribute to the task of identifying rigorous quantitative methodology.

**Example 1:**

"Holy grail found. MACD \+ Bollinger Bands on 15-minute crypto charts. 89% win rate in my backtest. Going live with $10k tomorrow."

*Why this qualifies:* No risk metrics. No OOS split. No slippage. 89% win rate on a technical indicator system without any hygiene discussion is a canonical overfit pattern.

**Example 2:**

"Just started learning Python. Is it possible to make a living from algo trading as a complete beginner? How long does it take to get profitable?"

*Why this qualifies:* Genuine question, but it contributes zero signal toward identifying robust quantitative methodology. This is the cleanest form of `retail_noise` — not malicious, just not relevant to the classification task.

---

## 3\. Hard Edge Cases

### The Edge Case That Will Actually Cause Problems

**The post:** A user shares a strategy that uses genuinely advanced methodology — an LSTM, a Kalman filter, a regime-switching model — but reports only net profit or a single screenshot of their equity curve. No Sharpe. No Max Drawdown. No IS/OOS split.

**Why it's hard:** The surface features of this post (ML terminology, specific model names, technical vocabulary) are shared with `structural_insight` and `robust_strategy`. A model that learns to associate "LSTM" or "Kalman filter" with the positive classes will misclassify these posts every time.

**Decision rule:** The label is determined by what is *reported*, not what was *built*. If a post describes an LSTM but reports only net profit, it is `retail_noise`. The underlying technology does not upgrade the label. A quant using an LSTM who fails to report risk-adjusted metrics is making the same epistemological mistake as a retail trader who posts a PnL screenshot — they are presenting evidence that cannot be evaluated.

**Annotation procedure:** When I encounter this case, I ask myself: "Could a professional quant evaluate the quality of this strategy from what is written here?" If the answer is no — because the necessary metrics are absent — the label is `retail_noise` regardless of the sophistication of the vocabulary.

### Secondary Edge Case: Structural Insight That Mentions Numbers

**The post:** A structural insight post that includes a specific metric as an illustration — for example, "Quantitative hedge funds typically dismiss strategies with Sharpe below 2.0" or "In my experience, walk-forward Sharpe degrades by about 30% relative to IS."

**Why it's hard:** These posts contain Sharpe ratio language, which is a signal I associate with `robust_strategy`. But the metric is being used as pedagogical context, not as a claim about the author's strategy performance.

**Decision rule:** If the metric is describing *general standards or benchmarks* rather than *the author's specific realized results*, the post is `structural_insight`. The test is: "Is the author making a claim about their own strategy's performance?" If yes, check for `robust_strategy`. If no, it stays `structural_insight`.

---

## 4\. Data Collection Plan

**Source:** Manual collection from public posts and top comments on r/algotrading. No authentication required. Reddit public posts are fair game.

**Collection method:** Read posts directly on Reddit. Copy the post text (title \+ body, or comment body if a comment) into a CSV. No scraping tool — manual collection keeps me close to the data and forces genuine reading of each example, which improves annotation consistency.

**Target distribution:**

- `robust_strategy`: 40–50 examples. This label is genuinely rare on Reddit. Hitting 40 required actively searching for posts containing "Sharpe," "drawdown," "out-of-sample," "slippage." I did not inflate this class with borderline examples to hit a round number.  
- `structural_insight`: 65–75 examples. Moderately common. Educational posts and methodology discussions appear regularly.  
- `retail_noise`: 90–100 examples. The dominant category on Reddit. I varied the type — beginner questions, hype posts, emotional reactions, code debugging requests — to prevent the model from learning noise by a single surface feature.

**Total collected:** 213 examples.

**Imbalance strategy:** If `robust_strategy` fell below 20% of the dataset after an initial pass, I searched explicitly for posts containing rigorous terminology. I did not create synthetic examples or relax the label definition to increase the count. The label distribution should reflect the actual community, not an artificial balance that misrepresents the task.

**What I excluded:** Posts that were primarily images or screenshots with minimal text. Posts in threads where the context would be required to interpret the text (e.g., replies that make sense only in context of a parent post I did not include). Posts with fewer than 15 words.

---

## 5\. Evaluation Metrics

**Overall accuracy** — reported but not emphasized. Accuracy is interpretable only when classes are balanced, and mine are not. A model that predicts `retail_noise` for every post would achieve 44.6% accuracy on this dataset, which sounds bad but reveals nothing about whether the model learned anything useful.

**Per-class F1 score** — this is the primary metric. F1 is the harmonic mean of precision and recall, which penalizes a model that achieves high recall by over-predicting a class. The reason I need per-class F1 rather than macro F1 alone:

- `robust_strategy` is the most important class to get right in a deployment context — it's the signal I am trying to surface. A model with macro F1 of 0.80 that achieves F1 of 0.40 on `robust_strategy` has failed at the core task.  
- The classes have different costs of error. A false positive on `robust_strategy` (labeling a `structural_insight` post as robust) is less damaging than a false negative (missing an actual rigorous post). I want to understand the direction of the model's errors, not just the rate.

**Confusion matrix** — essential for diagnosing which specific label boundaries the model struggles with. I expect the hardest boundary to be `robust_strategy` vs. `structural_insight` (both contain technical language) and the easiest to be `retail_noise` vs. either positive class (surface vocabulary is very different).

**Why I am not reporting AUC-ROC as a primary metric:** AUC-ROC assumes a binary classification problem or requires averaging in ways that obscure per-class performance. For a 3-class problem where the classes have different practical importance, F1 per class is more honest.

---

## 6\. Definition of Success

**Minimum bar for this project:** Per-class F1 ≥ 0.70 on all three classes on the held-out test set.

This is the threshold below which I would not deploy this model in any real context. An F1 of 0.70 on `robust_strategy` means the model misses 30% of genuinely rigorous posts (false negatives) or falsely flags 30% of non-rigorous posts as rigorous (false positives). That error rate is acceptable for a prototype but not for a production filter.

**Bar for genuine usefulness:** `robust_strategy` F1 ≥ 0.75, `retail_noise` F1 ≥ 0.80, `structural_insight` F1 ≥ 0.72. These thresholds reflect the fact that `retail_noise` should be the easiest to distinguish (vocabulary is very different) and `structural_insight` the hardest (it shares technical language with `robust_strategy`).

**What I would accept as good enough for deployment in a real community tool:** The classifier would be deployed as a filter, not a gatekeeper. It surfaces high-signal posts for priority attention, not to hide low-signal posts. In that context, an `robust_strategy` precision of 0.75 means that 3 out of 4 posts the filter surfaces are genuinely rigorous — which is already far better than unfiltered browsing. I would deploy at this threshold with appropriate user-facing caveats.

**What would make me distrust the results:** If fine-tuned model accuracy exceeds 95% on this test set, I will examine whether my labels were too easy (vocabulary is a sufficient classifier without semantic understanding) rather than assuming the model is genuinely strong. A subjective 3-class task on short text should not achieve 95%+ accuracy with 200 training examples unless the classes are nearly linearly separable by surface features.

---

## 7\. AI Tool Plan

### Label stress-testing (before annotation)

I gave Claude my three label definitions and the edge case description and asked it to generate 10 posts that sit at the boundary between `robust_strategy` and `structural_insight`. The exercise was productive: several of the generated posts were genuinely ambiguous, which forced me to articulate the decision rule more precisely (the "what is reported, not what was built" rule came directly from this process). I revised my definitions once before committing to annotation.

I also asked Claude to generate posts that used advanced ML vocabulary without rigorous metrics — the LSTM edge case. The model produced several convincing examples, which confirmed that this is a real failure mode worth monitoring.

### Annotation assistance

I used Claude to pre-label batches of examples by providing it with my label definitions and a set of raw post texts. I reviewed and corrected every pre-assigned label before including it in the dataset. I did not skim — I read each post against my definitions. Pre-labeling sped up the annotation process by approximately 40%, but the quality of the final labels reflects my judgment, not Claude's.

Disclosure: Approximately 120 of the 213 examples were pre-labeled by an LLM and then reviewed and corrected by me. The remaining 93 were labeled directly. I cannot identify which are which in the final CSV because I did not track this separately — I should have, and this is a methodological weakness I will note in my evaluation.

### Failure analysis (after evaluation)

After generating the confusion matrix, I will paste all misclassified examples into Claude and ask it to identify common patterns. Specifically I will ask: "Are there surface features that predict misclassification? Do the errors cluster by post length, by vocabulary type, by the presence of specific terms?" I will then verify these patterns by re-reading the examples myself. If Claude identifies a pattern that I cannot verify by reading the examples, I will not report it.

---

## 8\. Difficult Annotation Decisions (Running Log)

The following examples gave me genuine pause during annotation. I record them here to document my decision rule in action.

**Case 1:**

"I used an LSTM to predict next-day returns. The model showed strong in-sample fit but I did not report out-of-sample results because the OOS window was only 2 months and I did not trust the numbers."

Label assigned: `retail_noise`

Reasoning: The author explicitly acknowledges lack of OOS validation. Acknowledging the absence of a hygiene check is not the same as performing it. The post does not report risk-adjusted metrics. The technical vocabulary does not change the label.

**Case 2:**

"Walk-forward testing is not a panacea. If you used walk-forward to select your model architecture, you've leaked information from the OOS period into your model selection."

Label assigned: `structural_insight`

Reasoning: No PnL claimed. The post teaches a specific, actionable idea about the limits of walk-forward testing. The author is not sharing their strategy results — they are correcting a common methodological error.

**Case 3:**

"My backtest shows 3000% gains over 5 years using a simple RSI strategy on BTC. Why isn't everyone doing this?"

Label assigned: `retail_noise`

Reasoning: No risk-adjusted metrics. No OOS split. No slippage. 3000% return claim on a simple RSI indicator is a canonical overfit without the methodology to distinguish luck from edge. The rhetorical framing ("why isn't everyone doing this?") signals the author does not understand why this result is suspicious.

---

*Document last updated: before data collection phase. Will be updated again before any stretch features.*  
