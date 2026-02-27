
**Cross-validation scores** are performance metrics that tell how well a machine learning model generalizes to new, unseen data.

Instead of training and testing a model just once, **cross-validation** splits the dataset into multiple parts and evaluates the model several times. The scores from each run are called *cross-validation scores*.

---

## 🔁 How Cross-Validation Works (Example: K-Fold)

The most common method is **K-Fold Cross-Validation**:

1. The dataset is split into **K equal parts (folds)**.
2. The model trains on **K−1 folds**.
3. It tests on the remaining fold.
4. This process repeats **K times**, each time using a different fold as the test set.
5. We get **K scores** → these are the *cross-validation scores*.

Example (5-fold):

```
Scores: [0.82, 0.79, 0.85, 0.80, 0.83]
Average CV Score = 0.818
```

---

## 📊 What Do These Scores Measure?

The score depends on the evaluation metric we choose:

* **Accuracy** → For classification problems
* **Precision / Recall / F1-score** → For imbalanced classification
* **Mean Squared Error (MSE)** → For regression
* **R² score** → For regression

---

## 🎯 Why Cross-Validation Scores Matter

They help to:

* ✔ Estimate how the model performs on unseen data
* ✔ Detect overfitting
* ✔ Compare different models fairly
* ✔ Tune hyperparameters

A model with:

* **High average score + low variation** → Stable and reliable
* **Large variation between folds** → Possibly unstable

---

## 🧠 Simple Intuition

Think of it like testing a student with multiple mini-exams instead of just one final exam. The average grade gives a more reliable estimate of their true ability.

---

