## 🚨 Data Leakage — Simple Explanation

**Data leakage** happens when information from **outside the training dataset** (or future data) **accidentally gets used to train the model**, giving it an **unrealistically high performance**.

In short:

> The model “cheats” because it sees data it shouldn’t.

---

# 🔍 Why It’s Bad

* Leads to **overly optimistic accuracy** during training
* Model **fails on real-world unseen data**
* Hard to detect until deployment

---

# 📊 Real-World Examples

### 1️⃣ Future Information

Predicting stock prices using tomorrow’s closing price as input.

* Training sees the answer → perfect accuracy, but impossible in reality.

### 2️⃣ Target Leakage

Features contain the answer indirectly.

* Predicting hospital readmission
* Feature: “Was patient readmitted?” → obviously leaks the target

### 3️⃣ Data Split Issues

* Mixing test data into training by accident
* Example: Normalizing using **entire dataset** instead of only training data

---

# ⚡ How to Prevent Data Leakage

1. **Careful Feature Selection**

   * Only use features available **at prediction time**.

2. **Proper Data Splitting**

   * Split data into training, validation, and test **before feature engineering**.

3. **Pipeline Approach**

   * Apply transformations (scaling, encoding) **only on training data**, then apply the same transformation to test data.

4. **Avoid Using Future Data**

   * Make sure no data from “later time” is included for predictions of earlier events.

---

# 🧠 Analogy

Imagine studying for an exam **with the answer key in front of you**. You’ll get perfect scores on practice tests, but you don’t actually know the material. That’s exactly what data leakage does to ML models.

---

# 📌 Quick Summary

> Data leakage is when the model accidentally gets access to information it shouldn’t have, causing artificially high performance and poor real-world results.

---


Let’s go step by step with a **Python example** of data leakage and how to fix it. We’ll simulate a **binary classification** problem (predicting if a patient has a disease).

---

## 1️⃣ Setup: Simulate Dataset

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# Simulated dataset
data = pd.DataFrame({
    'age': [25, 45, 52, 36, 23, 43, 56, 30],
    'blood_pressure': [120, 140, 135, 130, 110, 145, 150, 125],
    'has_disease_next_visit': [0, 1, 1, 0, 0, 1, 1, 0],  # Target
    'diagnosed_disease': [0, 1, 1, 0, 0, 1, 1, 0]  # THIS leaks info
})

X = data[['age', 'blood_pressure', 'diagnosed_disease']]  # feature with leakage
y = data['has_disease_next_visit']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
```

Here, **`diagnosed_disease`** is **leaking target information** because it’s basically giving away the answer.

---

## 2️⃣ Train Model with Leakage

```python
model = LogisticRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

print("Accuracy with leakage:", accuracy_score(y_test, y_pred))
```

✅ Result:

* Accuracy may appear **very high** (like 100%)
* But the model is “cheating” by seeing the target indirectly.

---

## 3️⃣ Fix: Remove Leaky Feature

```python
X = data[['age', 'blood_pressure']]  # remove 'diagnosed_disease'
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)

model = LogisticRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

print("Accuracy without leakage:", accuracy_score(y_test, y_pred))
```

✅ Result:

* Accuracy drops to a more **realistic value**
* The model now only uses features available at prediction time

---

## 4️⃣ Key Takeaways

1. **Data leakage inflates accuracy** → you get a false sense of performance.
2. **Always check features** → can they be known at prediction time?
3. **Use proper train/test split and pipelines** → transformations should not use test info.
4. **Feature engineering carefully** → avoid including features derived from the target.

---

# 🧠 One Sentence

> Data leakage happens when your model sees information it shouldn’t, making it “cheat” and appear better than it really is.

---


