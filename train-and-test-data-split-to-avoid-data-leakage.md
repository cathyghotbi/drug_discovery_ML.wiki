

# 📄 Description for `train.py`

**Title:** QSAR Model Training Pipeline for BBBP Prediction

**Purpose:**
This script implements a complete, research-grade training pipeline for predicting blood-brain barrier penetration (BBBP) using molecular features derived from SMILES strings. The pipeline follows best practices in molecular machine learning and QSAR modeling to ensure reproducibility, avoid data leakage, and produce scientifically valid performance estimates.

**Key Steps / Workflow:**

1. **Load Dataset**

   * Reads the BBBP dataset (`BBBP.csv`) containing SMILES strings and binary permeability labels (`p_np`).

2. **SMILES to Features Conversion**

   * Converts each SMILES string into a numeric molecular fingerprint vector using a custom featurization function (`smiles_to_features` in old_train.py and `featurize_molecule` in train.py).
   * Invalid molecules are skipped.
   * Produces `X` (feature matrix) and `y` (label vector).

3. **Dataset Splitting**

   * **Step 1 — Train/Test Split:**

     * Splits the dataset into **80% training+validation** and **20% held-out test set**, which remains untouched until final evaluation.
   * **Step 2 — Train/Validation Split:**

     * Further splits training+validation data into **80% training** and **20% validation** for hyperparameter tuning and early performance monitoring.
     * Final data distribution:

       * Training: 64%
       * Validation: 16%
       * Test: 20%

4. **Model Definition**

   * Initializes a `RandomForestClassifier` as the base QSAR model, with 200 trees and full CPU utilization.

5. **Cross-Validation (Training Set Only)**

   * Performs 5-fold stratified cross-validation on the training set to estimate model generalization and detect overfitting.
   * Validation and test sets are **never used** during cross-validation.

6. **Training and Validation Evaluation**

   * Trains the model on the training set.
   * Evaluates on the validation set to monitor performance (ROC-AUC) and support hyperparameter decisions.

7. **Retraining on Full Training+Validation Data**

   * After tuning and validation, retrains the model on the full 80% (training + validation) data to maximize learning before final evaluation.

8. **Save Model and Held-Out Test Set**

   * Serializes the trained model using `joblib`.
   * Saves the held-out test set (`X_test`, `y_test`) to ensure reproducible and unbiased final evaluation in `eval.py`.

**Scientific Notes:**

* The held-out test set is **never touched** during training, cross-validation, or hyperparameter tuning.
* Validation is used strictly for monitoring performance and tuning, **not final reporting**.
* This structure aligns with best practices in QSAR and molecular ML research.

**Outputs:**

* `rf_bbbp_model.pkl` → trained Random Forest model
* `test_set.npz` → held-out test set (X_test, y_test)

**Intended Use:**

* Training a BBBP prediction model for downstream evaluation in `eval.py`.
* Supports reproducible, research-grade ML experiments in drug discovery pipelines.

---


# 📄 Description for `eval.py`

**Title:** QSAR Model Evaluation Pipeline for BBBP Prediction

**Purpose:**
This script implements a research-grade evaluation pipeline for a trained blood-brain barrier penetration (BBBP) prediction model. It ensures unbiased, reproducible assessment of model performance using a held-out test set that was never exposed during training or cross-validation.

**Key Steps / Workflow:**

1. **Load Trained Model**

   * Loads the Random Forest model (`rf_bbbp_model.pkl`) previously trained on the combination of training + validation data (80% of the dataset).
   * If the model is missing, evaluation cannot proceed.

2. **Load Held-Out Test Set**

   * Loads the test set (`test_set.npz`) containing:

     * `X_test` → feature matrix
     * `y_test` → true binary labels
   * This test set represents 20% of the original dataset and was never used during training or hyperparameter tuning.
   * Ensures unbiased evaluation of generalization performance.

3. **Predict Probabilities**

   * Uses the trained model to predict **probabilities** of BBBP permeability (class 1).
   * Probabilities are used to compute ROC-AUC, which evaluates ranking quality rather than just discrete predictions.

4. **Compute ROC-AUC**

   * ROC-AUC (Receiver Operating Characteristic — Area Under Curve) measures the ability of the model to correctly rank permeable vs. non-permeable molecules:

     * 0.5 → random guessing
     * 1.0 → perfect classification

5. **Compute Confusion Matrix**

   * Converts probabilities into discrete predictions using the model’s `predict()` method.
   * Computes confusion matrix:

```
                Predicted
               0        1
True 0       TN       FP
True 1       FN       TP
```

* Provides additional insight into classification errors (false positives / false negatives) and supports metrics like precision, recall, and specificity.

6. **Print Final Results**

   * Displays ROC-AUC and confusion matrix.
   * Confirms that evaluation is performed strictly on the held-out test set.

**Scientific Notes:**

* The model was trained on **training + validation data** (80%).
* Evaluation is performed only on the **20% held-out test set**.
* No training or validation data is accessed, avoiding **data leakage**.
* Provides a realistic estimate of the model’s generalization ability.

**Outputs:**

* Printed ROC-AUC for the held-out test set.
* Printed confusion matrix summarizing prediction errors.

**Intended Use:**

* Scientific evaluation of BBBP QSAR models.
* Ensures reproducibility and unbiased reporting of predictive performance.
* Supports downstream analysis, reporting, and publication-quality ML evaluation.

---

**Comparing Results:**

🔴 Before (ROC-AUC ≈ 0.99)
ROC-AUC: 0.9920
Confusion Matrix:
[[ 433   46]
 [   7 1553]]


What was happening?

eval_old.py:

- Reloaded the entire BBBP dataset
- Recomputed features
- Evaluated on all samples
- Including the ones used for training

So the model was being tested on data it had already seen.

That leads to:

✔ Extremely high ROC-AUC
✔ Very low errors
❌ Completely unrealistic performance

This is called data leakage.

🟢 Now (ROC-AUC ≈ 0.94)
Final Test ROC-AUC: 0.9420
Confusion Matrix:
[[ 62  34]
 [  7 305]]


Now:

- 80% of data → used for training
- 20% of data → completely unseen
- Evaluation only on that unseen 20%

So performance dropped from ~0.99 → ~0.94.

That drop is normal and expected.

🧠 Why 0.99 Was Suspicious

In molecular ML (especially BBBP):

- Getting ~0.99 ROC-AUC is extremely rare
- Random forest rarely reaches near-perfect separation
- Almost always indicates:
> Data leakage
> Duplicate molecules
> Scaffold overlap
> Or evaluation mistake

New result (~0.94) is:

- Realistic
- Strong
- Scientifically believable


Why Confusion Matrix Got Smaller

Old confusion matrix total samples:
433 + 46 + 7 + 1553 = 2039 samples

New confusion matrix total samples:
62 + 34 + 7 + 305 = 408 samples

Why?
Because now evaluating is on 20% of dataset (~400 samples), not the full ~2000 samples.
That is correct.

🔬 What Actually Happened Mathematically

Before:

- Train on 100%
- Test on 100%
- → model partially memorizes patterns
- → inflated ROC-AUC


Now:

- Train on 80%
- Test on 20% unseen
- → real generalization performance

🎯 The Important Takeaway
Pipeline went from:
❌ "Looks amazing but wrong"

to:
✅ "Lower score but scientifically valid"

In research and industry, the second one is the only acceptable result.


Train / Validation / Test & Cross-Validation Workflow

```
Total Dataset (100%)
┌───────────────────────────────────────────┐
│                                           │
│                BBBP Data                  │
│                                           │
└───────────────────────────────────────────┘
                   │
                   │ Split 80% / 20%
                   ▼
       ┌─────────────────────────┐    ┌─────────────────┐
       │ Training + Validation   │    │  Held-out Test  │
       │        80%              │    │      20%        │
       └─────────────────────────┘    └─────────────────┘
                   │
                   │ Split 80% / 20%
                   ▼
       ┌───────────────┐   ┌─────────────────┐
       │ Training Set  │   │ Validation Set  │
       │   64% total   │   │    16% total   │
       └───────────────┘   └─────────────────┘
                   │
                   │ 5-Fold Cross-Validation (CV)
                   │ Only on Training Set
                   ▼
        ┌───────────────────────────┐
        │ Model Selection & Tuning  │
        └───────────────────────────┘
                   │
                   │ Retrain final model
                   │ on Training + Validation (80%)
                   ▼
       ┌───────────────────────────┐
       │ Final Model Ready         │
       └───────────────────────────┘
                   │
                   │ Evaluate on Held-Out Test Set (20%)
                   ▼
       ┌───────────────────────────┐
       │ ROC-AUC, Confusion Matrix │
       └───────────────────────────┘

```
