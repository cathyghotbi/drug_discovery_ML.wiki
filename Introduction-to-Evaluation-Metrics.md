Evaluation metrics are essential in machine learning (ML) for drug discovery because they determine how well a model predicts biological activity, toxicity, binding affinity, or other pharmacological properties. The choice of metric depends heavily on the task—classification (e.g., active vs inactive compounds), regression (e.g., predicting IC₅₀ values), or ranking (e.g., prioritizing compounds for screening). Below are key evaluation metrics commonly used in drug discovery, each explained in two concise paragraphs.

---

## 1) Accuracy

Accuracy measures the proportion of correct predictions out of all predictions made. In binary classification tasks—such as predicting whether a compound is active or inactive—it is calculated as (true positives + true negatives) divided by total samples. It is intuitive and easy to interpret, making it one of the most commonly reported metrics.

However, in drug discovery, datasets are often highly imbalanced (e.g., very few active compounds among many inactive ones). In such cases, accuracy can be misleading because a model predicting all compounds as inactive may still achieve high accuracy. Therefore, accuracy is rarely sufficient on its own for evaluating models in virtual screening.

---

## 2) Precision

Precision measures how many predicted positives are actually positive. It is calculated as true positives divided by (true positives + false positives). In drug discovery, high precision means that when the model predicts a compound as active, it is likely to truly be active.

This metric is especially important when experimental validation is expensive. A high-precision model reduces wasted laboratory resources by minimizing false positives. However, precision alone does not account for how many true actives the model fails to identify.

---

## 3) Recall (Sensitivity)

Recall, also known as sensitivity or true positive rate, measures how many actual positives are correctly identified. It is calculated as true positives divided by (true positives + false negatives). In drug discovery, recall reflects how well the model captures truly active compounds.

High recall is crucial when missing a potentially effective compound would be costly. However, optimizing recall alone may increase false positives, leading to inefficient downstream validation. Thus, it must be balanced with precision.

---

## 4) F1 Score

The F1 score is the harmonic mean of precision and recall. It provides a single metric that balances both false positives and false negatives. The harmonic mean penalizes extreme values more than the arithmetic mean, making F1 sensitive to imbalance between precision and recall.

In drug discovery, F1 is particularly useful when datasets are imbalanced and both identifying actives and limiting false leads are important. It offers a more informative performance measure than accuracy in many screening tasks.

---

## 5) ROC-AUC (Receiver Operating Characteristic – Area Under Curve)

ROC-AUC measures a model’s ability to distinguish between classes across all classification thresholds. The ROC curve plots true positive rate (recall) against false positive rate. The area under this curve (AUC) summarizes overall separability performance.

In drug discovery, ROC-AUC is widely used because it is threshold-independent and robust to moderate imbalance. However, when datasets are extremely imbalanced, ROC-AUC can overestimate performance since it considers false positive rate relative to many true negatives.

---

## 6) PR-AUC (Precision–Recall Area Under Curve)

PR-AUC evaluates performance by plotting precision against recall across thresholds. It focuses more directly on the positive class, making it especially relevant when actives are rare.

In virtual screening, where active compounds may represent less than 1% of data, PR-AUC often provides a more realistic assessment than ROC-AUC. It better reflects the model’s ability to retrieve meaningful hits from large chemical libraries.

---

## 7) Mean Squared Error (MSE)

MSE is a regression metric measuring the average squared difference between predicted and actual values. It is commonly used when predicting continuous outcomes such as binding affinity, solubility, or toxicity levels.

Because errors are squared, larger deviations are penalized more heavily. In drug discovery, this is useful when large prediction errors are especially undesirable, but it can make the metric sensitive to outliers.

---

## 8) Root Mean Squared Error (RMSE)

RMSE is the square root of MSE, expressed in the same units as the target variable. This makes interpretation easier when predicting quantities like pIC₅₀ or binding free energy.

RMSE is widely reported in quantitative structure–activity relationship (QSAR) modeling. It provides an intuitive sense of typical prediction error magnitude but still remains sensitive to extreme outliers.

---

## 9) Mean Absolute Error (MAE)

MAE measures the average absolute difference between predicted and actual values. Unlike MSE, it does not square errors, so each deviation contributes proportionally.

In drug discovery regression tasks, MAE is more robust to outliers than MSE or RMSE. It provides a clearer understanding of average prediction deviation without overemphasizing rare large errors.

---

## 10) Enrichment Factor (EF)

Enrichment Factor measures how many active compounds are found in the top-ranked fraction of predictions compared to random selection. It is especially relevant in virtual screening scenarios.

In drug discovery, EF at early percentages (e.g., EF1% or EF5%) is critical because only a small subset of compounds can be experimentally tested. High early enrichment indicates strong prioritization ability, which is often more important than global metrics like ROC-AUC.

---

# Comparison table of key evaluation metrics used in machine learning for drug discovery


| **Metric**                 | **Task Type**               | **What It Measures**                                  | **Strengths**                                     | **Limitations**                                                | **Best Used When**                                   |
| -------------------------- | --------------------------- | ----------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------- |
| **Accuracy**               | Classification              | Overall proportion of correct predictions             | Simple and intuitive                              | Misleading with imbalanced datasets (common in drug discovery) | Dataset is balanced and class distribution is even   |
| **Precision**              | Classification              | Proportion of predicted actives that are truly active | Reduces false positives (saves experimental cost) | Ignores missed actives (false negatives)                       | Experimental validation is expensive                 |
| **Recall (Sensitivity)**   | Classification              | Proportion of true actives correctly identified       | Minimizes missed hits                             | May increase false positives                                   | Missing active compounds is costly                   |
| **F1 Score**               | Classification              | Harmonic mean of precision and recall                 | Balances false positives and false negatives      | Doesn’t consider true negatives                                | Dataset is imbalanced and both errors matter         |
| **ROC-AUC**                | Classification              | Overall class separability across thresholds          | Threshold-independent, widely used                | Can overestimate performance in highly imbalanced datasets     | Moderate imbalance; need global performance view     |
| **PR-AUC**                 | Classification              | Trade-off between precision and recall                | Focuses on positive (active) class                | Harder to interpret than ROC-AUC                               | Actives are rare (e.g., virtual screening)           |
| **Enrichment Factor (EF)** | Ranking / Virtual Screening | Early retrieval of actives in top-ranked compounds    | Directly reflects screening usefulness            | Depends on chosen cutoff (e.g., top 1%)                        | Only small fraction of compounds can be tested       |
| **MSE**                    | Regression                  | Average squared prediction error                      | Penalizes large errors strongly                   | Sensitive to outliers                                          | Large prediction errors are particularly undesirable |
| **RMSE**                   | Regression                  | Square root of MSE (error in original units)          | Easier interpretation than MSE                    | Still sensitive to outliers                                    | QSAR and binding affinity prediction                 |
| **MAE**                    | Regression                  | Average absolute prediction error                     | More robust to outliers                           | Less sensitive to large deviations                             | Want stable average error estimate                   |


## Quick Selection Guide:
* Virtual screening (rare actives): PR-AUC + Enrichment Factor
* General classification (balanced data): ROC-AUC + F1
* Cost-sensitive hit identification: Precision or Recall (depending on priority)
* QSAR / affinity prediction: RMSE + MAE
* Early-stage prioritization: Enrichment Factor (e.g., EF1%)

---

Decision flowchart (text-based guide) to help you choose the right evaluation metric for machine learning in drug discovery.

# 🔬 Step 1: What type of prediction are you making?

## ➤ A) Continuous value (e.g., IC₅₀, pIC₅₀, binding affinity, solubility)

👉 This is a **regression task**

**Ask yourself:**

* Do large prediction errors need to be heavily penalized?
  → Use **RMSE** (and optionally MSE)

* Do you want a robust average error less sensitive to outliers?
  → Use **MAE**

* Publishing QSAR results?
  → Report **RMSE + MAE** together (standard practice)

---

## ➤ B) Active vs Inactive (binary classification)

👉 This is a **classification task**

# Step 2: Is your dataset imbalanced?

(In drug discovery, it usually is — actives are rare.)

---

### ✅ If data is **balanced**

* Want overall performance?
  → **Accuracy**

* Want threshold-independent performance?
  → **ROC-AUC**

* Want balance between precision and recall?
  → **F1 Score**

---

### ⚠️ If data is **imbalanced (common case)**

Now ask:

#### 1️⃣ Are actives rare (<10%)?

Yes →

* Use **PR-AUC** (more informative than ROC-AUC)
* Also report **F1 Score**

---

#### 2️⃣ Is experimental validation expensive?

Yes →

* Prioritize **Precision**
  (You want fewer false positives)

---

#### 3️⃣ Is missing a true active unacceptable?

Yes →

* Prioritize **Recall**
  (You want fewer false negatives)

---

# 🔬 Step 3: Are you ranking compounds for screening?

👉 This is a **virtual screening / prioritization task**

Ask:

* Can you experimentally test only the top 1–5% of compounds?

Yes →

* Use **Enrichment Factor (EF1%, EF5%)**
* Also report **PR-AUC**

Early enrichment is usually more important than global metrics like ROC-AUC in this case.

---

# 🎯 Practical Recommendations by Scenario

| Scenario                                       | Recommended Metrics |
| ---------------------------------------------- | ------------------- |
| QSAR model predicting pIC₅₀                    | RMSE + MAE          |
| Large-scale virtual screening                  | PR-AUC + EF1%       |
| Toxicity classification (rare toxic compounds) | PR-AUC + Recall     |
| Hit confirmation with limited budget           | Precision + F1      |
| Balanced bioactivity dataset                   | ROC-AUC + F1        |

---

# 🧠 Key Insight for Drug Discovery

In real-world drug discovery:

* Datasets are usually **imbalanced**
* Testing compounds is **expensive**
* Early hit identification is **critical**

So in practice, the most informative metrics are often:

> **PR-AUC + Enrichment Factor + F1**

---
# Confusion matrix
The confusion matrix absolutely belongs in model evaluation for drug discovery. The reason it wasn’t in the previous list is that a confusion matrix is not a single summary metric like F1 or ROC-AUC — it’s a diagnostic table from which many of those metrics are derived.

🔎 What Is a Confusion Matrix?

For binary classification (e.g., Active vs Inactive compounds), a confusion matrix is a 2×2 table:

|                     | Predicted Active    | Predicted Inactive  |
| ------------------- | ------------------- | ------------------- |
| **Actual Active**   | True Positive (TP)  | False Negative (FN) |
| **Actual Inactive** | False Positive (FP) | True Negative (TN)  |

From these four numbers, we compute:
* * Accuracy
* * Precision
* * Recall (Sensitivity)
* * Specificity
* * F1 Score
* * Balanced Accuracy

So the confusion matrix is the foundation of most classification metrics.

---

🧪 Why It’s Especially Important in Drug Discovery

Drug discovery datasets are often highly imbalanced (e.g., 1% actives, 99% inactives). In such cases:

* * A model might show 99% accuracy
* * But the confusion matrix may reveal it predicted zero actives

Without looking at the confusion matrix, you can completely misunderstand model performance.

It helps you directly see:
* * How many actives were missed (FN)
* * How many false leads you’ll test (FP)

Whether the model is biased toward the majority class

🎯 Why It Wasn’t Listed Like the Others

Metrics like:

* * F1
* * ROC-AUC
* * PR-AUC
* * Enrichment Factor

are single-number summaries used to compare models easily.

A confusion matrix, in contrast:
* * Depends on a specific threshold
* * Doesn’t give a single score
* * Is more diagnostic than comparative

That’s why it’s often shown alongside metrics rather than listed as one.

🚀 When You Should Always Report It
* * You should include a confusion matrix when:
* * You are publishing a classification model
* * You are choosing a decision threshold
* * You need to explain trade-offs to experimental collaborators
* * You want transparency about model errors

In applied drug discovery, showing the confusion matrix is often more informative to chemists and biologists than reporting ROC-AUC alone.

🧠 Bottom Line

The confusion matrix is not missing from list of evaluation metrics because it’s unimportant.

It’s missing because:

It is the source of many metrics, not a metric itself.

And in practice, it should almost always be examined for classification tasks in drug discovery.

---
