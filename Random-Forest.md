### 🌳 Random Forest — Simple Explanation

**Random Forest** is a **machine learning algorithm** used for **classification** and **regression** tasks. It belongs to a family of models called *ensemble methods*, meaning it combines multiple models to make better predictions.

It was introduced by Leo Breiman in 2001.

---

## 🔍 How It Works (Intuition)

A Random Forest is made up of many **Decision Trees**.

Instead of relying on just one tree (which can overfit), Random Forest:

1. Creates many decision trees.
2. Trains each tree on a **random subset of the data** (bootstrap sampling).
3. At each split, it considers a **random subset of features**.
4. Combines all tree predictions:

   * **Classification** → Majority vote
   * **Regression** → Average prediction

This randomness makes the model more robust and accurate.

---

## 🌲 Why Is It Called "Random Forest"?

* **Forest** → A collection of many trees
* **Random** → Uses randomness in:

  * Data sampling
  * Feature selection

---

## ✅ Advantages

* Handles large datasets well
* Works for both classification and regression
* Reduces overfitting compared to a single decision tree
* Can measure **feature importance**
* Works well even with missing data

---

## ⚠️ Disadvantages

* Can be computationally expensive
* Harder to interpret than a single decision tree
* Large memory usage for many trees

---

## 📌 Example

Imagine predicting whether an email is spam:

* Each tree gives a prediction.
* If 80 out of 100 trees say "spam", the forest predicts **spam**.

---

## 🧠 Key Idea in One Sentence

> Random Forest improves accuracy by combining many randomly built decision trees and letting them vote.

---


