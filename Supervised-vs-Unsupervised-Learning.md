

# 🧠 Supervised vs Unsupervised Learning

The main difference is:

> **Supervised learning uses labeled data.**
> **Unsupervised learning uses unlabeled data.**

---

# 🔵 Supervised Learning

In supervised learning, the model learns from **input–output pairs**.

You give it:

* Input data (features)
* The correct answer (label)

The model learns the mapping:

```
Input → Correct Output
```

### Example

| Email text       | Label    |
| ---------------- | -------- |
| "Win money now!" | Spam     |
| "Meeting at 3pm" | Not Spam |

The model learns to predict spam correctly.

### Types of Supervised Learning:

1. **Classification** → Predict category (Spam / Not Spam)
2. **Regression** → Predict number (House price)

### Common Algorithms:

* Linear Regression
* Logistic Regression
* Decision Trees
* Random Forest
* Neural Networks

---

# 🟢 Unsupervised Learning

In unsupervised learning, the model gets:

* Input data only
* No labels, no correct answers

It tries to **discover patterns or structure** in the data.

```
Input → Find hidden structure
```

### Example

You give customer data:

* Age
* Income
* Spending score

The algorithm might group customers into:

* High spenders
* Budget shoppers
* Occasional buyers

But you didn’t tell it what groups to create — it figured that out.

---

## Common Types of Unsupervised Learning

### 1️⃣ Clustering

Groups similar data points together.

Example algorithm:

* K-means clustering

---

### 2️⃣ Dimensionality Reduction

Reduces number of features while keeping important information.

Example algorithm:

* Principal Component Analysis

---

# 🔍 Simple Analogy

### 👨‍🏫 Supervised Learning

Like learning with a teacher.
You get questions **and correct answers**.

### 🧩 Unsupervised Learning

Like exploring on your own.
You must find patterns **without answers given**.

---

# 📊 Quick Comparison

| Feature     | Supervised         | Unsupervised          |
| ----------- | ------------------ | --------------------- |
| Has labels? | ✅ Yes              | ❌ No                  |
| Goal        | Predict outcome    | Discover patterns     |
| Example     | Spam detection     | Customer segmentation |
| Difficulty  | Easier to evaluate | Harder to evaluate    |

---

# 🧠 One-Line Summary

* **Supervised = Learn from answers**
* **Unsupervised = Discover hidden structure**

---

