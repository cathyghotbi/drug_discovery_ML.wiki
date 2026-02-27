
Cross-Validation, Validation and Test scores:
These three terms are related but used at different stages of model building.

---

# 1️⃣ Cross-Validation Score

**What it is:**
The **average performance across multiple splits of the training data**.

**How it works:**

* The training data is split into K folds.
* The model trains and validates K times.
* We get K scores → take the mean (and std).

### 📌 Purpose:

* Model selection
* Hyperparameter tuning
* Checking stability

### 🔎 Key idea:

Uses **only the training data**, but splits it internally.

---

# 2️⃣ Validation Score

**What it is:**
The performance on a **single validation set**.

**How it works:**

* Split data into:

  * Training set
  * Validation set
* Train on training set
* Evaluate on validation set

### 📌 Purpose:

* Tune hyperparameters
* Compare models during development

### 🔎 Key idea:

Uses a **separate validation dataset**, but usually only one split.

---

# 3️⃣ Test Score

**What it is:**
The performance on the **final, completely unseen test dataset**.

### 📌 Purpose:

* Final evaluation of the chosen model
* Estimate real-world performance

### 🔎 Key idea:

The test set is used **only once**, at the very end.

---

# 📊 Simple Comparison Table

| Type                   | Data Used               | How Many Splits?   | When Used?                    | Purpose          |
| ---------------------- | ----------------------- | ------------------ | ----------------------------- | ---------------- |
| Cross-validation score | Training data           | Multiple (K folds) | During model tuning           | Model selection  |
| Validation score       | Separate validation set | One split          | During training               | Tune parameters  |
| Test score             | Separate test set       | One split          | After everything is finalized | Final evaluation |

---

# 🧠 Easy Analogy (Exam Example)

* **Cross-validation score** → Practice tests (many small tests)
* **Validation score** → One mock exam
* **Test score** → Final official exam

---

# 🎯 Important Rule

Never use the **test score** to tune the model.
If done, we leak information and get overly optimistic results.

---


