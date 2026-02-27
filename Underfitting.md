**Underfitting** is a classic concept in machine learning — basically, it’s when your model is **too simple to capture the patterns in your data**.

---

# 1️⃣ What is Underfitting?

* Happens when the model **cannot learn the underlying relationship** between features (input) and labels (output).
* Both **training and validation/test performance are poor**.
* The model is “lazy” or “stupid” — it misses important patterns.

---

# 2️⃣ Signs of Underfitting

| Sign                         | What it Looks Like                                     |
| ---------------------------- | ------------------------------------------------------ |
| Low training accuracy        | Model can’t even fit the training data                 |
| Low validation/test accuracy | Model generalizes poorly because it never learned well |
| Oversimplified predictions   | Example: Predicting the same value for all inputs      |

---

# 3️⃣ Causes of Underfitting

1. **Model too simple**

   * Example: Using linear regression for a nonlinear dataset
2. **Not enough features**

   * Missing important input data
3. **Too much regularization**

   * Regularization penalizes complexity → model becomes too simple

---

# 4️⃣ How to Fix Underfitting

* Increase model complexity: deeper trees, more neurons, higher-degree polynomial, etc.
* Add relevant features or transform features
* Reduce regularization if it’s too strong
* Train longer if learning hasn’t converged

---

# 5️⃣ Simple Analogy

Think of underfitting like trying to **draw a detailed mountain landscape with just a straight line**. The line is too simple — it doesn’t capture the peaks and valleys.

---

