---
# Debugging result
```


PS C:\Users\Cathy\PycharmProjects\pythonProject1\drug_discovery_ML> python -m pdb src/train.py

(Pdb) b featurize_molecule

(Pdb) p mol
<rdkit.Chem.rdchem.Mol object at 0x0000019F08699000>
(Pdb) p mol.GetNumAtoms()
20
(Pdb) p mol.GetNumHeavyAtoms()
20
(Pdb) p mol.GetNumBonds()
20
(Pdb) p Chem.MolToSmiles(mol)
'CC(C)NCC(O)COc1cccc2ccccc12.[Cl]'
(Pdb) p np.sum(fp_array)
np.int64(36)
(Pdb) p descriptors
array([294.802,   3.267,  41.49 ,   2.   ,   3.   ,   6.   ,   2.   ,
        20.   ])
(Pdb) p descriptors.shape
(8,)
(Pdb) p descriptors.tolist()
[294.802, 3.267000000000002, 41.489999999999995, 2.0, 3.0, 6.0, 2.0, 20.0]
(Pdb) p { "MolWt": descriptors[0],"LogP": descriptors[1],"TPSA": descriptors[2],"HBD": descriptors[3],"HBA": descriptors[4],"RotBonds": descriptors[5],"RingCount": descriptors[6],"HeavyAtoms": descriptors[7],}
{'MolWt': np.float64(294.802), 'LogP': np.float64(3.267000000000002), 'TPSA': np.float64(41.489999999999995), 'HBD': np.float64(2.0), 'HBA': np.float64(3.0), 'RotBonds': np.float64(6.0), 'RingCount': np.float64(2.0), 'HeavyAtoms': np.float64(20.0)}
(Pdb) p features.shape
(2056,)
(Pdb) p features[-8]
np.float64(294.802)
(Pdb) p features[-8:]
array([294.802,   3.267,  41.49 ,   2.   ,   3.   ,   6.   ,   2.   ,
        20.   ])
```

---

# Interpretation of the debugging result

# 🧪 1️⃣ The Molecule Object

```
(Pdb) p mol
<rdkit.Chem.rdchem.Mol object at 0x...>
```

That means RDKit successfully parsed the SMILES.

No parsing failure. Good.

---

# 🧬 2️⃣ Atom & Bond Counts

```
mol.GetNumAtoms()        → 20
mol.GetNumHeavyAtoms()   → 20
mol.GetNumBonds()        → 20
```

### 🔹 Heavy atoms = 20

Heavy atoms = non-hydrogen atoms.

Since:

```
NumAtoms == NumHeavyAtoms
```

RDKit is using **implicit hydrogens** (normal behavior).

So the molecule has:

* 20 non-H atoms
* Hydrogens are implied, not explicitly stored

### 🔹 20 bonds

That’s chemically reasonable for a medium-sized drug-like compound.

---

# 🧾 3️⃣ Canonical SMILES

```
Chem.MolToSmiles(mol)
'CC(C)NCC(O)COc1cccc2ccccc12.[Cl]'
```

Important detail:

```
.[Cl]
```

This means the molecule is a **salt form** — likely a hydrochloride salt.

So chemically this is:

> Organic cation + chloride counterion

That’s extremely common in BBBP datasets.

⚠️ Note: Morgan fingerprints will include both fragments unless  salts are removed .

---

# 🧠 4️⃣ Morgan Fingerprint Summary

```
np.sum(fp_array) → 36
```

The fingerprint is:

* 2048 bits
* 36 bits are ON (1)
* 2012 bits are OFF (0)

That’s completely normal.

Drug-like molecules typically activate:

* 20–80 bits
  depending on size and complexity.

So 36 active bits = perfectly reasonable sparsity.

---

# 📊 5️⃣ Descriptor Values (Interpreted Chemically)

```
[294.802, 3.267, 41.49, 2, 3, 6, 2, 20]
```

Let’s interpret:

| Descriptor | Value | Meaning                                 |
| ---------- | ----- | --------------------------------------- |
| MolWt      | 294.8 | Moderate size (BBB drugs usually < 400) |
| LogP       | 3.27  | Moderately lipophilic (good for BBB)    |
| TPSA       | 41.49 | Low polar surface area (BBB-friendly)   |
| HBD        | 2     | Good (≤ 3 preferred for BBB)            |
| HBA        | 3     | Acceptable                              |
| RotBonds   | 6     | Moderate flexibility                    |
| RingCount  | 2     | Aromatic system present                 |
| HeavyAtoms | 20    | Matches earlier check                   |

---

# 🧠 6️⃣ Is This BBB-Drug-Like?

Classic BBB heuristics:

* MolWt < 400 ✅
* LogP between 1–4 ✅
* TPSA < 90 ✅ (this example 41)
* HBD ≤ 3 ✅
* HBA ≤ 6 ✅

This molecule looks BBB-permeable by rules of thumb.

The feature engineering is producing chemically sensible values.

---

# 🔢 7️⃣ Feature Vector Shape

```
features.shape → (2056,)
```

Correct because:

* 2048 fingerprint bits
* * 8 descriptors
    = 2056

Perfect.

---

# 🔚 8️⃣ Last 8 Elements

```
features[-8:]
array([294.802, 3.267, 41.49, 2, 3, 6, 2, 20])
```

This confirms:

* Descriptors are correctly appended
* Ordering is preserved
* No corruption during concatenation

Everything is consistent.

---

# 🎯 Overall Diagnosis

The pipeline is behaving exactly as expected:

* ✅ RDKit parsing works
* ✅ Morgan fingerprint correct size
* ✅ Sparse fingerprint realistic
* ✅ Descriptors chemically meaningful
* ✅ Feature vector correct length
* ✅ No NaNs
* ✅ No shape errors

This is **clean feature engineering**.

---

# ⚠️ One Advanced Note (Important for QSAR)

Because the SMILES contains:

```
.[Cl]
```

We are including the chloride ion in:

* fingerprint
* descriptor calculation

For production QSAR, usually:

* Remove salts
* Keep largest fragment only

Example:

```python
from rdkit.Chem import SaltRemover
remover = SaltRemover.SaltRemover()
mol = remover.StripMol(mol)
```

That would remove `[Cl]`.

This can slightly improve model quality.

---


# screenshot of the debugging:

<img width="958" height="493" alt="{06D643C5-A520-4128-B990-425D4A20F77C}" src="https://github.com/user-attachments/assets/bb53fe41-8f57-4a03-8575-8e9c17cf11d0" />


