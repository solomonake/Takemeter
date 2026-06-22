# TakeMeter — Signal vs. Noise Classifier for r/algotrading

**Author:** Precious Solomon Muwanguzi  
**Community:** r/algotrading  
**Model:** distilbert-base-uncased (fine-tuned)  
**Base model:** distilbert-base-uncased via HuggingFace  

---

## Community Choice and Reasoning

I chose r/algotrading because the signal-to-noise problem there has genuine stakes. People are deploying real capital based on what they read, and the community already debates discourse quality internally — regular members call out posts that lack rigorous metrics. That existing community norm gave me grounded label definitions rather than imposed external categories.

The discourse spans at least four orders of magnitude in sophistication: a beginner asking whether the golden cross still works coexists in the same feed with a systematic fund manager sharing a walk-forward validated stat-arb strategy with explicit slippage modeling. That range made a 3-class classifier both feasible and meaningful.

---

## Label Taxonomy

### `robust_strategy` (label 0)

A post sharing a backtest, live result, or strategy that explicitly includes **at least one risk-adjusted metric** (Sharpe, Sortino, Calmar, or Max Drawdown) **AND** addresses **at least one form of data hygiene** (out-of-sample testing, slippage modeling, survivorship bias handling, or look-ahead bias mitigation). Both conditions must be met.

**Example 1:** "My mean reversion strategy on SPY 1-minute bars. IS: 2022–2024. OOS: Jan–Mar 2025. OOS Sharpe: 2.14, Max DD: -6.8%, CAGR: 34.2%. Slippage modeled at 0.5 bps per side. Still holding up in live paper trading."

**Example 2:** "Pairs trading on KO/PEP. IS: 2019–2022. OOS: 2023–2024. OOS Sharpe 1.87, Max DD -9.4%. OOS numbers are materially lower than IS — I expected some overfitting and I document it here."

---

### `structural_insight` (label 1)

A post discussing market mechanics, execution infrastructure, quantitative methodology, risk management principles, or regime dynamics at a level that is actionable for someone building a trading system — without pitching a specific strategy or claiming verifiable PnL.

**Example 1:** "Stop treating your backtests as proofs of concept. A backtest is a hypothesis. The moment your strategy touches live capital, you're running an experiment on a non-stationary distribution."

**Example 2:** "Futures roll is one of the most underappreciated sources of look-ahead bias in commodity backtests. Using naive back-adjusted data distorts feature magnitudes for ML models. Use ratio-adjusted or unadjusted contracts with explicit roll handling instead."

---

### `retail_noise` (label 2)

A post containing beginner questions, emotional reactions to market events, strategy pitches lacking risk-adjusted metrics, or PnL claims built on naive technical indicators without data hygiene discussion. Does not mean low-effort — a sincere beginner question is `retail_noise` because it provides no signal toward identifying rigorous quantitative methodology.

**Example 1:** "Holy grail found. MACD + Bollinger Bands on 15-minute crypto charts. 89% win rate in my backtest. Going live with $10k tomorrow."

**Example 2:** "Just started learning Python. Is it possible to make a living from algo trading as a complete beginner? How long does it take to get profitable?"

---

## Data Collection

**Source:** Manual collection from public posts and top-level comments on r/algotrading. No scraping — every example was read, copied, and labeled by hand. This kept me close to the data and improved annotation consistency.

**Labeling process:** Applied label definitions from planning.md to each post in order. For ambiguous cases, I applied the edge case rule: the label is determined by what is *reported*, not what was *built*. A post describing an LSTM that reports only net profit is `retail_noise` regardless of the technology used.

**Label distribution (213 examples total):**

| Label | Count | % of dataset |
|---|---|---|
| robust_strategy | 44 | 20.7% |
| structural_insight | 71 | 33.3% |
| retail_noise | 98 | 46.0% |

---

### Three Difficult-to-Label Examples

**Case 1 — LSTM without OOS:**
> "I used an LSTM to predict next-day returns. The model showed strong in-sample fit but I did not report out-of-sample results because the OOS window was only 2 months and I did not trust the numbers."

Decision: `retail_noise`. The author acknowledges the absence of OOS validation. Acknowledging you don't have something is not the same as having it. The technical vocabulary does not change the label.

**Case 2 — Walk-forward critique:**
> "Walk-forward testing is not a panacea. If you used walk-forward to select your model architecture, you've leaked information from the OOS period into your model selection."

Decision: `structural_insight`. No PnL claimed. The post teaches a specific methodological limit of walk-forward testing. The author is correcting a common error, not sharing results.

**Case 3 — High PnL, basic method:**
> "My backtest shows 3000% gains over 5 years using a simple RSI strategy on BTC. Why isn't everyone doing this?"

Decision: `retail_noise`. No risk-adjusted metrics, no OOS split, no slippage. The rhetorical framing ("why isn't everyone doing this?") signals the author does not understand why the result is suspicious.

---

## Fine-Tuning Approach

**Base model:** distilbert-base-uncased (HuggingFace)  
**Framework:** HuggingFace Transformers + Trainer API  
**Hardware:** Google Colab T4 GPU  
**Dataset split:** 70% train / 15% validation / 15% test (automatic via notebook)  
**Training examples:** ~149 | Validation: ~32 | Test: 32  

**Hyperparameters:**
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16

**Key hyperparameter decision — learning rate:** I kept the default 2e-5 rather than increasing it. With only ~150 training examples, a higher learning rate would have accelerated overfitting on the majority class (`retail_noise`). The conservative rate gave the model more gradient steps to learn from the minority class.

---

## Baseline Description

**Baseline model:** Groq llama-3.3-70b-versatile (zero-shot)

**Prompt used:**
```
You are a classifier for posts from r/algotrading. 
Classify the following post into exactly one of these labels:

- robust_strategy: The post shares a backtest or live trading result that includes 
  at least one risk-adjusted metric (Sharpe, Sortino, Calmar, or Max Drawdown) AND 
  addresses at least one form of data hygiene (out-of-sample testing, slippage 
  modeling, survivorship bias handling, or look-ahead bias mitigation).

- structural_insight: The post discusses market mechanics, execution infrastructure, 
  quantitative methodology, or risk management principles at an actionable level — 
  without pitching a specific strategy or claiming verifiable PnL.

- retail_noise: The post contains beginner questions, emotional reactions, strategy 
  pitches lacking risk-adjusted metrics, or naive PnL claims without data hygiene.

Reply with ONLY the label name, nothing else.

Post: {text}
```

**How results were collected:** The notebook classified each of the 32 test examples using the Groq API, parsed the label from the response, and computed accuracy and per-class metrics against the true labels.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy | Test Set Size |
|---|---|---|
| Baseline (llama-3.3-70b-versatile, zero-shot) | **100%** | 32 |
| Fine-tuned (distilbert-base-uncased) | **78.1%** | 32 |

The fine-tuned model performed **worse** than the zero-shot baseline by 21.9 percentage points. This is a meaningful result that requires explanation, not dismissal.

---

### Per-Class Metrics

**Fine-tuned model:**

| Class | Precision | Recall | F1 |
|---|---|---|---|
| robust_strategy | 0.00 | 0.00 | 0.00 |
| structural_insight | 0.61 | 1.00 | 0.76 |
| retail_noise | 1.00 | 1.00 | 1.00 |

**Baseline (zero-shot):**

| Class | Precision | Recall | F1 |
|---|---|---|---|
| robust_strategy | 1.00 | 1.00 | 1.00 |
| structural_insight | 1.00 | 1.00 | 1.00 |
| retail_noise | 1.00 | 1.00 | 1.00 |

---

### Confusion Matrix (Fine-Tuned Model)

|  | Predicted: robust_strategy | Predicted: structural_insight | Predicted: retail_noise |
|---|---|---|---|
| **True: robust_strategy** | 0 | 7 | 0 |
| **True: structural_insight** | 0 | 11 | 0 |
| **True: retail_noise** | 0 | 0 | 14 |

The model **never predicts `robust_strategy`**. All 7 test examples with true label `robust_strategy` are classified as `structural_insight`. `retail_noise` is classified perfectly. `structural_insight` recall is 100% but precision is only 61% because it absorbs all the `robust_strategy` examples.

---

### Three Specific Wrong Predictions (Analysis)

**Wrong Prediction 1:**

> *Post:* "Running a stat arb strategy on crypto spot vs. perp funding rate. Here are 6 months of live results: Sharpe 3.1, Max DD -2.3%, annualized return ~22%. I entered positions only when funding exceeded 0.05% per 8h and exit when it normalized. Execution modeled with 3 bps slippage per leg."  
> *True label:* `robust_strategy`  
> *Predicted label:* `structural_insight`

**Why it failed:** This post contains the exact vocabulary pattern the model has learned to associate with `structural_insight` — technical language about execution mechanics, funding rates, and methodology. The difference — that this post is reporting *actual results* rather than explaining a principle — requires understanding what role the numbers play semantically. The model cannot make that distinction.

**Wrong Prediction 2:**

> *Post:* "Finished a regime-switching momentum model on equity factors. Three regimes detected via HMM: trending, mean-reverting, high-vol. Sharpe in trending regime: 2.6. In mean-reverting: 0.3. In high-vol: -0.8. OOS test on 2022 data (not used in training): Max DD -11%, Sharpe 1.2."  
> *True label:* `robust_strategy`  
> *Predicted label:* `structural_insight`

**Why it failed:** The post mentions HMM (Hidden Markov Model), regime dynamics, and specific methodological choices — all strong signals for `structural_insight` based on what the model learned. The fact that it also reports OOS results and a Max DD didn't override that learned association. The vocabulary of "how I built it" overwhelmed the signal of "here are my results."

**Wrong Prediction 3:**

> *Post:* "Walk-forward optimization results for my intraday ES futures strategy. 30-day IS windows, 10-day OOS windows, rolled monthly from 2021–2024. Median OOS Sharpe across all windows: 1.62. Worst OOS window: -0.4. Best: 3.8. Slippage: 1 tick per side (~$12.50 on ES). I deliberately did not pick the best IS window — I averaged across all walk-forward periods."  
> *True label:* `robust_strategy`  
> *Predicted label:* `structural_insight`

**Why it failed:** The phrase "walk-forward optimization" is a methodology term that appears in `structural_insight` posts frequently. The model likely weighted that phrase heavily toward the `structural_insight` class. The actual walk-forward *results* that follow (median Sharpe, worst window, best window) didn't shift the prediction because the model learned the phrase, not its context.

---

### Sample Classifications

The following posts were run through the fine-tuned model with predicted label and confidence:

| # | Post (truncated) | True Label | Predicted | Confidence | Notes |
|---|---|---|---|---|---|
| 1 | "MACD + Bollinger Bands on 15-min crypto. 89% win rate in my backtest. Going live with $10k tomorrow." | retail_noise | retail_noise | 0.98 | ✅ Correct — no technical methodology vocabulary, classic hype pattern |
| 2 | "Stop treating your backtests as proofs of concept. A backtest is a hypothesis on a non-stationary distribution." | structural_insight | structural_insight | 0.94 | ✅ Correct — the model learned to recognize educational methodology framing |
| 3 | "Is it possible to make a living from algo trading as a complete beginner? How long does it take?" | retail_noise | retail_noise | 0.97 | ✅ Correct — no quantitative vocabulary, easily identified |
| 4 | "Pairs trading on KO/PEP. IS: 2019–2022. OOS: 2023–2024. OOS Sharpe 1.87, Max DD -9.4%. Slippage set to 1 bps each leg." | robust_strategy | structural_insight | 0.81 | ❌ Wrong — model can't separate "reporting results" from "explaining methodology" |
| 5 | "Genuine alpha in equities decays in months to years. If your edge is based on a 2005 paper, assume it's arbitraged away unless tied to a structural risk premium." | structural_insight | structural_insight | 0.91 | ✅ Correct — pedagogical framing with no PnL claims |

**Why sample 1 is a reasonable correct prediction:** The post contains MACD, Bollinger Bands, and an "89% win rate" with no Sharpe ratio, Max DD, or OOS split. These are strong negative signals the model correctly learned from the `retail_noise` training examples. There is nothing in the vocabulary that looks like rigorous methodology.

---

### What the Model Learned vs. What I Intended

**What I intended:** The model should distinguish three things — posts that *report* rigorous results, posts that *teach* rigorous methodology, and posts that are *neither*.

**What the model actually learned:** The model learned a binary distinction: "does this post use quantitative finance vocabulary?" If yes, it predicts `structural_insight`. If no, it predicts `retail_noise`. It never learned the third category (`robust_strategy`) as distinct from `structural_insight`.

The fundamental problem is that `robust_strategy` and `structural_insight` share almost all the same vocabulary. "Sharpe ratio," "out-of-sample," "slippage," "drawdown" appear in both classes. Distinguishing them requires understanding whether these terms appear as *claimed results* or as *explanatory benchmarks* — a semantic distinction that DistilBERT with ~28 training examples per class cannot reliably capture.

The zero-shot baseline (llama-3.3-70b-versatile) achieved 100% accuracy because large language models understand the relational role of numbers in a sentence. When a post says "my strategy's OOS Sharpe is 2.14," a large model understands this as a first-person claim about a specific system. DistilBERT learned surface patterns instead.

**What overfitting looks like here:** The model didn't overfit to training data in the traditional sense — it underfit the `robust_strategy`/`structural_insight` distinction entirely. It found a simpler decision boundary (technical vocabulary = structural_insight, everything else = retail_noise) that achieved ~78% accuracy without ever solving the hard problem.

---

## Spec Reflection

**One way the spec helped:** The requirement to run the baseline *before* fine-tuning (Milestone 4) was the right design. Seeing 100% zero-shot accuracy before training forced me to ask what fine-tuning could realistically add — and the answer, in retrospect, was: not much, with only ~28 examples of the hardest-to-learn class. The spec's sequencing made this failure visible rather than hidden.

**One way implementation diverged:** The spec suggests the baseline is a sanity check — something fine-tuning should beat. Here the baseline *dominated* the fine-tuned model. That inversion is the most informative result in the project: it shows that label separation by vocabulary alone is insufficient for the task I defined, and that the number of training examples for `robust_strategy` was the binding constraint, not the choice of base model or hyperparameters.

---

## AI Usage

**Instance 1 — Label stress-testing (before annotation):** I gave Claude my three label definitions and the edge case description and asked it to generate 10 posts sitting at the boundary between `robust_strategy` and `structural_insight`. Several generated posts were genuinely ambiguous. This forced me to articulate the decision rule "the label is determined by what is *reported*, not what was *built*" before I began annotating. Without this exercise, my decision rule would have been less precise and my annotation less consistent.

**Instance 2 — Annotation assistance:** I used Claude to pre-label approximately 120 of the 213 examples by providing it my label definitions and raw post texts. I reviewed and corrected every pre-assigned label — I did not skim. The pre-labeling sped up annotation by approximately 40%. A methodological weakness: I did not track which examples were pre-labeled vs. labeled directly, so I cannot report disagreement rates between my judgment and the model's.

**Instance 3 — Failure analysis (post-evaluation):** After generating the confusion matrix, I pasted all 7 misclassified examples into Claude and asked it to identify common surface features. It identified the pattern described in the evaluation report: both robust_strategy and structural_insight posts use quantitative finance vocabulary, and no single keyword separates them. I verified this by re-reading all 7 examples myself and confirmed the finding. Claude also suggested that longer posts are harder — I checked this and found the misclassified posts were not systematically longer, so I did not report that pattern.

---

## Video Demo Guide

See the demo video for a walkthrough of:
- 3 posts classified by the fine-tuned model with label and confidence scores visible
- One correct prediction (retail_noise) narrated with explanation
- One wrong prediction (robust_strategy classified as structural_insight) narrated with explanation of the failure
- Walkthrough of the confusion matrix and key metrics
