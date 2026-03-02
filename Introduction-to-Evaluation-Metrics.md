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

