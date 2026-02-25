---

# Debugging result
```

(Pdb) b 115  # train_test_split
(Pdb) c
(Pdb) s

(Pdb) n

(Pdb) b 127  # train_test_split


(Pdb) p X
array([[ 0.,  1.,  0., ...,  6.,  2., 20.],
       [ 0.,  0.,  0., ...,  9.,  1., 23.],
       [ 0.,  0.,  0., ...,  2.,  4., 26.],
       ...,
       [ 0.,  1.,  0., ...,  5.,  3., 24.],
       [ 0.,  0.,  0., ...,  6.,  3., 28.],
       [ 0.,  1.,  0., ...,  7.,  1., 21.]], shape=(2039, 2056))
(Pdb) p y
array([1, 1, 1, ..., 1, 1, 1], shape=(2039,))
(Pdb) p X.shape
(2039, 2056)
(Pdb) p y.shape
(2039,)
(Pdb) p X_train_full.shape
(1631, 2056)
(Pdb) p X_test.shape
(408, 2056)
(Pdb) p y_train_full.shape
(1631,)
(Pdb) p y_test.shape
(408,)
(Pdb) p X_train.shape
(1304, 2056)
(Pdb) p X_val.shape
(327, 2056)
(Pdb) p y_train.shape
(1304,)
(Pdb) p y_val.shape
(327,)
(Pdb) p np.bincount(y_train_full)
array([ 383, 1248])
(Pdb) p np.bincount(y_train)      
array([306, 998])
(Pdb) p np.bincount(y_test)
array([ 96, 312])
(Pdb) p np.bincount(y_val)  
array([ 77, 250])
```
---
# Explanation of result



# 🔢 1️⃣ Full Feature Matrix

```python
X.shape → (2039, 2056)
y.shape → (2039,)
```

### ✅ Interpretation

* We have **2039 molecules**
* Each molecule has **2056 features**

  * 2048 Morgan bits
  * 8 physicochemical descriptors

So the featurization step worked correctly.

Also important:

We started with BBBP.csv — some molecules were probably dropped because:

```python
if features is not None:
```

So any invalid SMILES were removed.

Final usable dataset size: **2039 compounds**

That’s perfectly normal.

---

# ✂️ 2️⃣ Train / Test Split (80 / 20)

```python
X_train_full.shape → (1631, 2056)
X_test.shape       → (408, 2056)
```

Let’s check the math:

* 20% of 2039 ≈ 408
* 80% ≈ 1631

Correct.

The held-out test set contains:

> 408 molecules (never touched during training)

Good ML hygiene.

---

# ✂️ 3️⃣ Train / Validation Split (Within 80%)

```python
X_train.shape → (1304, 2056)
X_val.shape   → (327, 2056)
```

Check math:

* 20% of 1631 ≈ 327
* Remaining ≈ 1304

Correct again.

So final proportions relative to full dataset:

| Split | Size | % of total |
| ----- | ---- | ---------- |
| Train | 1304 | 64%        |
| Val   | 327  | 16%        |
| Test  | 408  | 20%        |

Exactly what the comments describe.

* 1631 + 408 = 2039 ; ((Train + Val) + held-out test  = whole dataset)
* 1304 + 327 = 1631 ; Train + Val

Pipeline split logic is correct.

---

# ⚖️ 4️⃣ Class Distribution

Now this is the most important part.

### 🔹 Full Training Set

```python
np.bincount(y_train_full)
array([ 383, 1248])
```

Meaning:

* Class 0: 383
* Class 1: 1248

Total = 1631

### Class imbalance:

[
\frac{1248}{1631} ≈ 76.5%
]

So ~76% positives, ~24% negatives.

Dataset is imbalanced — but not extreme.

---

# 🔹 Train Subset

```python
np.bincount(y_train)
array([306, 998])
```

Check proportions:

[
998 / 1304 ≈ 76.5%
]

Perfect.

Stratified split worked.

---

# 🔹 Validation Set

```python
np.bincount(y_val)
array([ 77, 250])
```

[
250 / 327 ≈ 76.4%
]

Still consistent.

---

# 🔹 Test Set

```python
np.bincount(y_test)
array([ 96, 312])
```

[
312 / 408 ≈ 76.5%
]

Again consistent.

---

# ✅ Conclusion: Stratification Worked Perfectly

Because we used:

```python
stratify=y
```

All splits preserve the same class ratio (~76% class 1).

That is exactly what was wanted.

No label leakage.
No sampling bias.
No accidental imbalance shift.

---

# 🧠 What This Means for The Model

Since:

* Majority class = 76%
* Minority class = 24%

A dumb classifier predicting all 1’s would get:

[
76% \text{ accuracy}
]

That’s why we’re using:

```python
scoring="roc_auc"
```

Very good decision.

ROC-AUC is robust to imbalance.

---


# 🎯 Overall Assessment

Overall debugging shows:

✔ Feature extraction correct
✔ Dataset size reasonable
✔ Split proportions correct
✔ Stratification preserved
✔ No shape mismatches
✔ No NaNs observed
✔ Class imbalance handled correctly

---



## Screenshot of result




<img width="523" height="458" alt="{565B311B-EC04-41B9-BE3C-BE6ECBEA6201}" src="https://github.com/user-attachments/assets/01727c01-1fb0-41d6-9065-f37a6984a159" />


<img width="319" height="273" alt="{6BF7B711-3C9B-40AB-B504-65FCD423E6C4}" src="https://github.com/user-attachments/assets/39b18310-b993-4b3e-b02c-ffbb5ac8d4a3" />







