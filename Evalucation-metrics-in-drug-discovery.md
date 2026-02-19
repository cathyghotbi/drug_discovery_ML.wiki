
In **drug discovery**, datasets are very often **imbalanced** — meaning there are far fewer “active” compounds (hits) than “inactive” ones.

For example:

* 10,000 compounds screened
* 200 active (2%)
* 9,800 inactive (98%)

If a model predicts *everything* as inactive, it would still be **98% accurate** — but completely useless.

That’s why we use better metrics than accuracy.

---

# 1️⃣ ROC–AUC (Receiver Operating Characteristic – Area Under Curve)

### What it measures

How well the model separates actives from inactives **across all classification thresholds**.

* X-axis: False Positive Rate (FPR)
* Y-axis: True Positive Rate (Recall)

### Interpretation

* **0.5** → random guessing
* **1.0** → perfect classifier
* **> 0.8** → usually strong in drug discovery

### Why useful in imbalanced data?

ROC-AUC evaluates ranking quality instead of fixed threshold performance.

However:

⚠️ In *very* imbalanced datasets, ROC-AUC can look good even when early enrichment is poor (which matters in screening).

---

# 2️⃣ Precision and Recall

These are often more informative in drug discovery.

### Recall (Sensitivity)

> Of all true actives, how many did we correctly find?

[
Recall = \frac{TP}{TP + FN}
]

High recall → you miss fewer potential drug candidates.

---

### Precision

> Of the compounds predicted active, how many are truly active?

[
Precision = \frac{TP}{TP + FP}
]

High precision → fewer wasted lab experiments.

---

### Tradeoff

* High recall → find more actives but include false positives.
* High precision → fewer false positives but may miss actives.

In drug discovery, the balance depends on cost:

* If lab testing is expensive → prioritize **precision**
* If missing a breakthrough is costly → prioritize **recall**

---

# 3️⃣ Confusion Matrix

A confusion matrix shows:

|                     | Predicted Active | Predicted Inactive |
| ------------------- | ---------------- | ------------------ |
| **Actual Active**   | TP               | FN                 |
| **Actual Inactive** | FP               | TN                 |

It helps you see:

* Are you missing actives? (FN high)
* Are you flooding the lab with false positives? (FP high)

---

# Why Accuracy Is Misleading

If only 2% are active:

A dumb classifier:

* Predict all inactive
* Accuracy = 98%
* Recall = 0
* Precision = undefined / 0

So accuracy tells you nothing useful in imbalanced drug data.

---

# In Practice in Drug Discovery

Researchers often also use:

* **PR-AUC (Precision–Recall AUC)** → better than ROC-AUC for extreme imbalance
* **Enrichment Factor (EF)** → measures early retrieval performance
* **BEDROC** → emphasizes early ranking

Early enrichment matters because only the **top-ranked compounds** get experimentally tested.

---

# Summary

| Metric           | Good For                 | Caution                                |
| ---------------- | ------------------------ | -------------------------------------- |
| ROC-AUC          | Overall ranking ability  | Can be optimistic in extreme imbalance |
| Precision        | Cost control             | Ignores missed actives                 |
| Recall           | Finding all actives      | Can flood with false positives         |
| Confusion Matrix | Detailed error breakdown | Threshold-dependent                    |

---


Great — let’s contextualize these metrics specifically for **BBBP**.

## What is BBBP?

**BBBP = Blood–Brain Barrier Penetration**

In datasets like Blood-Brain Barrier Penetration Dataset (commonly used in MoleculeNet), compounds are labeled as:

* **1 (positive)** → penetrates the blood–brain barrier
* **0 (negative)** → does not penetrate

This is a **binary classification** task.

The dataset is typically **moderately imbalanced** (more non-penetrating than penetrating compounds).

In BBBP modeling, the goal is usually:

> Correctly identify molecules that *can* cross the BBB while avoiding too many false positives.

---

# 1️⃣ ROC–AUC for BBBP

### What it tells us

ROC-AUC measures how well the model ranks:

> Does the model assign higher scores to BBB-penetrating molecules than to non-penetrating ones?

It is threshold-independent.

### In BBBP context

* ROC-AUC = 0.5 → random ranking
* ROC-AUC = 0.8 → good separation
* ROC-AUC > 0.9 → very strong discrimination

### Limitation for BBBP

Because BBBP is imbalanced:

* ROC-AUC may still look good even if the model performs poorly on the minority class.
* It does not directly reflect how many predicted BBB+ molecules are correct.

It’s useful for:

* Comparing models
* Evaluating general ranking performance

But it does *not* tell you practical screening efficiency.

---

# 2️⃣ Precision and Recall in BBBP

These become very important when deciding which compounds to synthesize or test.

---

## Recall (Sensitivity) in BBBP

[
Recall = \frac{TP}{TP + FN}
]

Interpretation:

> Of all true BBB-permeable compounds, how many did we correctly identify?

High recall means:

* You don’t miss many CNS-capable compounds.
* Useful when discovering CNS drugs (e.g., antidepressants, antipsychotics).

Low recall means:

* You are discarding potentially valuable CNS compounds.

---

## Precision in BBBP

[
Precision = \frac{TP}{TP + FP}
]

Interpretation:

> Of all compounds predicted BBB+, how many truly cross?

High precision means:

* Fewer wasted synthesis and in vivo experiments.
* More efficient screening pipeline.

Low precision means:

* Many predicted CNS candidates will fail experimentally.

---

### Tradeoff in BBBP

If your goal is:

🧠 **CNS drug discovery** → prioritize recall (don’t miss brain-penetrating molecules)

🚫 **Avoid CNS side effects** (e.g., peripheral drugs) → prioritize precision for BBB- class

So the “right” balance depends on project goal.

---

# 3️⃣ Confusion Matrix for BBBP

Example:

|                 | Pred BBB+ | Pred BBB- |
| --------------- | --------- | --------- |
| **Actual BBB+** | TP        | FN        |
| **Actual BBB-** | FP        | TN        |

Interpretation in BBBP:

* **TP** → Correctly identified brain-penetrating compounds
* **FN** → Missed CNS-active compounds
* **FP** → Incorrectly predicted brain penetration (dangerous for peripheral drugs)
* **TN** → Correctly identified non-penetrating compounds

This matrix helps answer:

* Are we missing too many CNS candidates? (high FN)
* Are we falsely labeling too many molecules as CNS-active? (high FP)

---

# Why Accuracy Is Misleading in BBBP

Suppose:

* 70% BBB-
* 30% BBB+

If a model predicts all BBB-:

* Accuracy = 70%
* Recall (BBB+) = 0
* Useless for CNS discovery

That’s why accuracy is rarely reported alone in BBBP papers.

---

# What Is Usually Reported for BBBP?

In literature (including benchmarks like MoleculeNet):

Most common metric:

* **ROC-AUC**

Often also:

* PR-AUC
* F1-score
* Sensitivity / Specificity

---

# Practical Interpretation Example

If your BBBP model has:

* ROC-AUC = 0.88
* Precision = 0.75
* Recall = 0.60

It means:

* The model ranks compounds well overall.
* 75% of predicted BBB+ are correct.
* But it misses 40% of real BBB+ compounds.

Depending on your objective, that may or may not be acceptable.

---

# Key Takeaway for BBBP

| Metric           | What It Means for BBBP                              |
| ---------------- | --------------------------------------------------- |
| ROC-AUC          | Can the model separate BBB+ from BBB-?              |
| Recall           | Are we missing brain-penetrating compounds?         |
| Precision        | Are we wasting experiments on false CNS candidates? |
| Confusion Matrix | Where exactly are the errors?                       |

---



