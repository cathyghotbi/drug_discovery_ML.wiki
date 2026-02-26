Classification and  Regression — these are two fundamental types of supervised learning problems in machine learning.

---

# 🔵 Classification

**Classification** is when the model predicts a **category (label)**.

👉 The output is **discrete** (one of several possible classes).

### Examples:

* Email → *Spam or Not Spam*
* Tumor → *Benign or Malignant*
* Image → *Cat, Dog, or Bird*
* Customer → *Will Buy or Will Not Buy*

### Output Type:

* Yes/No
* A named category
* A class number (0, 1, 2, etc.)

### Example:

If we build a model to detect spam:

```
Input: Email text
Output: "Spam"
```

That is classification.

---

# 🟢 Regression

**Regression** is when the model predicts a **number (continuous value)**.

👉 The output is **continuous** (can take any value in a range).

### Examples:

* House price → $350,000
* Temperature tomorrow → 23.4°C
* Stock price → 178.52
* Student score → 87.5

### Output Type:

* Any real number
* Continuous value

### Example:

If we predict house prices:

```
Input: House size, location, age
Output: 420,000
```

That is regression.

---

# 🆚 Simple Comparison

| Feature     | Classification  | Regression    |
| ----------- | --------------- | ------------- |
| Output type | Category        | Number        |
| Example     | Spam / Not Spam | House price   |
| Goal        | Assign label    | Predict value |

---

# 🧠 Quick Rule to Remember

* If the answer is a **label → Classification**
* If the answer is a **number → Regression**

---

