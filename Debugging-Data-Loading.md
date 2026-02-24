
---

# Debugging Data Loading (`df = pd.read_csv(DATA_PATH)`)

This section documents the debugging and validation steps performed immediately after loading the BBBP dataset in `train.py`.

```python
df = pd.read_csv(DATA_PATH)
```

A breakpoint was placed after this line to verify data integrity before proceeding with feature engineering and model training.

---
## Debug steps:
In PyCharm Terminal: 
```
python -m pdb src/train.py

(Pdb) b 60  # line of code:  df = pd.read_csv(DATA_PATH)
(Pdb) c
(Pdb) n
(Pdb) p df.shape
(Pdb) p DATA_PATH
(Pdb) p os.path.exists(DATA_PATH)
(Pdb) p df.columns
(Pdb) p df.head()
(Pdb) p df.isnull().sum()
(Pdb) p df["p_np"].value_counts()
(Pdb) p df["smiles"].duplicated().sum()
```
---
## 1️⃣ File Path Verification

```python
(Pdb) p DATA_PATH
'C:\\Users\\Cathy\\PycharmProjects\\pythonProject1\\drug_discovery_ML\\data\\BBBP.csv'

(Pdb) p os.path.exists(DATA_PATH)
True
```

✔ The dataset file exists at the expected location.
✔ No path resolution errors.

---

## 2️⃣ Dataset Shape

```python
(Pdb) p df.shape
(2050, 4)
```

The dataset contains:

* **2050 rows** (molecules)
* **4 columns**

This confirms the dataset loaded successfully and is not empty or truncated.

---

## 3️⃣ Column Names Validation

```python
(Pdb) p df.columns
Index(['num', 'name', 'p_np', 'smiles'], dtype='str')
```

Expected columns for the pipeline:

* `smiles` → molecular structure representation
* `p_np` → binary BBB permeability label (0/1)

✔ Required columns are present.
✔ No column name mismatches.
✔ No hidden whitespace in column names.

---

## 4️⃣ Preview of Dataset

```python
(Pdb) p df.head()
```

Output:

| num | name                 | p_np | smiles                           |
| --- | -------------------- | ---- | -------------------------------- |
| 1   | Propanolol           | 1    | [Cl].CC(C)NCC(O)COc1cccc2ccccc12 |
| 2   | Terbutylchlorambucil | 1    | C(=O)(OC(C)(C)C)...              |
| 3   | 40730                | 1    | c12c3c(N4CCN(C)CC4)...           |
| 4   | 24                   | 1    | C1CCN(CC1)...                    |
| 5   | cloxacillin          | 1    | Cc1onc(c2ccccc2Cl)...            |

✔ SMILES strings are present and valid-looking.
✔ Labels appear binary (1 shown in preview).

---

## 5️⃣ Missing Values Check

```python
(Pdb) p df.isnull().sum()
```

Output:

```
num       0
name      0
p_np      0
smiles    0
```

✔ No missing values.
✔ No molecules will be dropped due to NaNs at this stage.

---

## 6️⃣ Class Distribution Analysis

```python
(Pdb) p df["p_np"].value_counts()
```

Output:

```
1    1567
0     483
```

Class distribution:

* BBB permeable (1): **1567**
* Non-permeable (0): **483**

### ⚠ Class Imbalance Observed

The dataset is imbalanced (~76% positive class).

Implications:

* Accuracy would be misleading.
* ROC-AUC is an appropriate metric.
* Stratified splitting is necessary (and correctly used in this pipeline).

---

## 7️⃣ Duplicate Molecule Check

```python
(Pdb) p df["smiles"].duplicated().sum()
np.int64(0)
```

✔ No duplicate SMILES strings.
✔ No risk of data leakage from duplicated compounds.

---

## 8️⃣ Data Types Validation

```python
(Pdb) p df.dtypes
```

Output:

```
num       int64
name        str
p_np      int64
smiles      str
```

✔ `p_np` is integer (correct for classification).
✔ `smiles` is string.
✔ No incorrect type casting detected.

---

# ✅ Data Integrity Conclusion

After debugging the dataset loading step:

* ✔ File path is correct
* ✔ Dataset shape is valid (2050 samples)
* ✔ Required columns are present
* ✔ No missing values
* ✔ No duplicate molecules
* ✔ Labels correctly formatted
* ⚠ Dataset is moderately imbalanced (76% positive class)

The dataset is clean and safe to proceed with:

* SMILES → feature conversion
* Stratified splitting
* Cross-validation
* Model training

---

# Why This Step Is Critical

Validating the dataset immediately after loading prevents:

* Silent column mismatches
* Hidden missing values
* Data leakage via duplicates
* Incorrect label types
* Misleading performance metrics

In QSAR and drug discovery pipelines, **data validation is more important than model tuning**.

---

# Screenshot of the debugging results:


<img width="491" height="476" alt="{916011DF-B45D-4245-92F6-60EC3610C89D}" src="https://github.com/user-attachments/assets/120a95dc-418f-47fd-abde-32a3d42f73a3" />



<img width="526" height="418" alt="{A77815D2-5DFF-4738-AA18-03269D401357}" src="https://github.com/user-attachments/assets/c86c3878-5494-4db9-b736-f072cc770d3e" />
