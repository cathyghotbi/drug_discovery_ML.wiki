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

