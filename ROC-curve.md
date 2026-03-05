The **ROC curve** (Receiver Operating Characteristic curve) is a graphical tool used to evaluate how well a **binary classification model** performs. It is widely used in fields such as Machine Learning, Statistics, and medical diagnostics.

A ROC curve shows the relationship between two important metrics calculated at different classification thresholds:

* **True Positive Rate (TPR)** – also called **sensitivity** or **recall**. It measures the proportion of actual positive cases that the model correctly identifies.
* **False Positive Rate (FPR)** – the proportion of negative cases that the model incorrectly classifies as positive.

To create the ROC curve, the decision threshold of a classifier is varied from very strict to very lenient. For each threshold, the TPR and FPR are calculated and plotted on a graph where the **x-axis represents the False Positive Rate** and the **y-axis represents the True Positive Rate**. The resulting curve shows how the model balances detecting positives while avoiding false alarms.

A common summary metric derived from the ROC curve is the **Area Under the Curve (AUC)**. The **AUC value** ranges from **0 to 1**:

* **1.0** indicates a perfect classifier.
* **0.5** indicates a model that performs no better than random guessing.
* Values between these represent different levels of predictive ability.

In practice, the ROC curve helps researchers compare different models and choose the one that provides the best trade-off between correctly detecting positive cases and minimizing false positives. It is particularly useful when class distributions are imbalanced or when the cost of false positives and false negatives must be considered.

---
# ROC curve in details


The **ROC curve (Receiver Operating Characteristic curve)** is a graphical method used to evaluate the performance of a **binary classifier**—a model that predicts one of two possible classes (for example: disease vs. no disease, spam vs. not spam). It is widely used in Machine Learning, Statistics, and fields such as Medical Diagnostics.

---

## 1. Basic Idea

Most classification models do not simply output a class label. Instead, they produce a **probability score** (for example, a value between 0 and 1 indicating how likely the instance belongs to the positive class).

To convert this probability into a class prediction, we choose a **decision threshold**.

Example:

* If probability ≥ **0.5** → predict **positive**
* If probability < **0.5** → predict **negative**

However, this threshold can be changed. Different thresholds produce different numbers of correct and incorrect predictions. The **ROC curve visualizes how performance changes across all possible thresholds**.

---

## 2. Confusion Matrix Foundation

ROC analysis relies on values from a **confusion matrix**, which contains four outcomes:

|                    | Predicted  Positive | Predicted Negative  |
| ------------------ | ------------------- | ------------------- |
| Actual Positive    | True Positive (TP)  | False Negative (FN) |
| Actual  Negative   | False Positive (FP) | True Negative (TN)  |




From these values we compute:

### True Positive Rate (TPR)

Also called **Sensitivity** or **Recall**.

[
TPR = TP/ (TP + FN)
]

It measures **how many actual positive cases the model correctly identifies**.

Example:
If 80 out of 100 sick patients are detected, the TPR = 0.8.

---

### False Positive Rate (FPR)

[
FPR = FP / (FP + TN)
]

It measures **how many negative cases are incorrectly predicted as positive**.

Example:
If 20 out of 200 healthy patients are incorrectly labeled sick, the FPR = 0.1.

---

## 3. Constructing the ROC Curve

The ROC curve plots:

* **X-axis:** False Positive Rate (FPR)
* **Y-axis:** True Positive Rate (TPR)

To build the curve:

1. Sort predictions by probability.
2. Start with a **very high threshold** (almost everything predicted negative).
3. Gradually **lower the threshold**.
4. For each threshold:

   * Compute TPR
   * Compute FPR
5. Plot the point (FPR, TPR).

Connecting all these points forms the **ROC curve**.

---

## 4. Interpretation

### Ideal Model

The best classifier moves quickly toward the **top-left corner** of the graph.

That means:

* **High TPR** (detects positives well)
* **Low FPR** (few false alarms)

### Random Model

A random classifier forms a **diagonal line** from (0,0) to (1,1).

This line represents **random guessing**.

---

## 5. Area Under the Curve (AUC)

A key summary statistic is the **AUC (Area Under the Curve)**.

[
AUC = Area under ROC curve
]

Interpretation:

| AUC     | Meaning            |
| ------- | ------------------ |
| 1.0     | Perfect classifier |
| 0.9–1.0 | Excellent          |
| 0.8–0.9 | Good               |
| 0.7–0.8 | Fair               |
| 0.5     | Random guessing    |

Another interpretation:

**AUC is the probability that the model ranks a randomly chosen positive example higher than a randomly chosen negative example.**

---

## 6. Example

Suppose a medical test predicts cancer risk.

Threshold = **0.8**

* Very strict
* Few false positives
* But many real patients might be missed

Threshold = **0.3**

* More patients detected
* But many healthy people flagged

The ROC curve shows **all such trade-offs simultaneously**.

---

## 7. Why ROC Curves Are Useful

ROC curves are used because they:

1. **Evaluate models independent of a specific threshold**
2. **Compare multiple classifiers**
3. Show the **trade-off between sensitivity and false alarms**
4. Work well when **class distributions change**

---

## 8. ROC vs Precision–Recall Curves

In highly imbalanced datasets, researchers often prefer **precision–recall curves**, also used in Data Science. These emphasize performance on the positive class.

However, ROC curves remain one of the **most widely used evaluation tools** in classification.

---

✅ **In short:**
The ROC curve evaluates a binary classifier by plotting **True Positive Rate vs False Positive Rate across all classification thresholds**, while **AUC summarizes overall performance**.

---

<img width="612" height="570" alt="image" src="https://github.com/user-attachments/assets/9a884c97-d95c-494a-bdb2-d4e202011526" />


Photo from link:
https://medium.com/computer-architecture-club/what-is-the-auc-roc-curve-47fbdcbf7a4a

---