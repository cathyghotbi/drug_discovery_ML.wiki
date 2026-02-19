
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


