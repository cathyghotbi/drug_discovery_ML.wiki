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
