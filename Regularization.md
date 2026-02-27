**Regularization** is a technique used to **prevent overfitting** by making the model simpler or penalizing extreme parameter values. Think of it as a “discipline tool” for the model so it doesn’t memorize the training data.

---

# 1️⃣ Why We Need Regularization

* Without it, complex models (like deep neural networks or big decision trees) might **fit the noise** in the training data.
* This gives high training accuracy but **poor generalization** on new data.

Regularization helps **balance fitting the data well and keeping the model simple**.

---

# 2️⃣ How It Works (Mathematically)

Regularization **adds a penalty term** to the loss function.

[
\text{Loss}*{\text{regularized}} = \text{Loss}*{\text{original}} + \text{Penalty}
]

---

# 3️⃣ Common Types of Regularization

### 🔹 L1 Regularization (Lasso)

* Penalty = sum of absolute values of weights: ( \lambda \sum |w_i| )
* Encourages **sparsity** → some weights become exactly 0 → feature selection

### 🔹 L2 Regularization (Ridge)

* Penalty = sum of squared weights: ( \lambda \sum w_i^2 )
* Encourages **small weights**, but rarely zero → smooths the model

### 🔹 Elastic Net

* Combination of L1 + L2

### 🔹 Dropout (Neural Networks)

* Randomly “drops” neurons during training
* Prevents the network from relying too heavily on specific nodes

---

# 4️⃣ Hyperparameter Involved

* **λ (lambda)** or **alpha** = strength of regularization

  * Small → weak regularization → risk of overfitting
  * Large → strong regularization → risk of underfitting

---

# 5️⃣ Intuition / Analogy

* Imagine the model is a student:

  * Without rules → student memorizes every past exam question (overfitting)
  * With rules → student learns core concepts instead of memorizing (regularization)

---

