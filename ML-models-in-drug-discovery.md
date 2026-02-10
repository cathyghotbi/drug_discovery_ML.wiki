Here we explain what ML models are used in drug discovery, what each method is and how it works, then how it’s applied in drug discovery, with concrete examples so it doesn’t stay abstract.

## 1. Logistic Regression
### What it is

Logistic Regression is a statistical classification model used to predict a binary outcome (e.g., yes/no, active/inactive).

* It models the probability that an input belongs to a class using a sigmoid (logistic) function

* Output is a value between 0 and 1, interpreted as a probability

* Despite the name, it’s used for classification, not regression

### Simple intuition:

“Given these molecular features, how likely is this compound to be active?”

### Key characteristics

* Linear decision boundary

* Fast to train

* Easy to interpret (coefficients show feature importance)

* Works best when the relationship between features and outcome is roughly linear

### Use in drug discovery

Logistic Regression is often used as a baseline or screening model.

Common applications:

1. Activity prediction

* Predict whether a compound is active vs inactive against a biological target

* Inputs: molecular descriptors (MW, logP, HBD/HBA, fingerprints)

2. ADMET classification

* Toxic vs non-toxic

* Permeable vs non-permeable

* CYP inhibitor vs non-inhibitor

3. Early-stage filtering

* Quickly screen millions of compounds

* Remove low-probability candidates early to save resources

### Why it’s useful

* Highly interpretable → chemists can see why a compound is predicted active

* Good when data is limited

* Often used to benchmark more complex models

---
2. Random Forest
### What it is

* Random Forest is an ensemble learning method based on many decision trees.

* Each tree is trained on a random subset of data and features

* Final prediction is made by majority vote (classification) or averaging (regression)

Reduces overfitting compared to a single decision tree

### Simple intuition:

“Ask hundreds of slightly different decision trees and trust the consensus.”

### Key characteristics

* Handles nonlinear relationships well

* Robust to noise

* Works well with high-dimensional data

* Provides feature importance estimates

* Less interpretable than Logistic Regression, but more powerful

### Use in drug discovery

Random Forest is one of the most popular ML models in cheminformatics.

Common applications:

1. QSAR modeling

* Predict biological activity (IC₅₀, EC₅₀, Ki)

* Can model complex structure–activity relationships

2. Virtual screening

* Rank large compound libraries by likelihood of activity

* Used before expensive docking or wet-lab experiments

3. ADMET prediction

* Toxicity

* Solubility

* Metabolic stability

* hERG inhibition

4. Feature analysis

* Identify which molecular descriptors matter most

* Helps medicinal chemists optimize compounds

### Why it’s useful

* Strong performance with minimal tuning

* Handles mixed feature types well

* Scales nicely to large chemical datasets

---

3. Support Vector Machine (SVM)
What it is

SVM is a powerful supervised learning algorithm that finds the optimal separating boundary between classes.

* It maximizes the margin between classes

* Uses kernel functions to model nonlinear relationships

* Only a subset of points (support vectors) define the decision boundary

Simple intuition:

“Find the cleanest possible boundary that best separates actives from inactives.”

Key characteristics

* Very effective in high-dimensional spaces

* Works well with small-to-medium datasets

* Can model complex nonlinear patterns via kernels (RBF, polynomial)

* Sensitive to parameter choice

* Less scalable for very large datasets

Use in drug discovery

SVMs have been widely used, especially before deep learning became common.

Common applications:

1. Compound classification

* Active vs inactive compounds

* Binding vs non-binding molecules

2. Target selectivity prediction

* Predict whether a compound binds selectively to one target over another

3. Toxicity and safety modeling

* Carcinogenic vs non-carcinogenic

* Mutagenicity prediction

4. Small, high-quality datasets

* Especially useful when experimental data is scarce

Why it’s useful

Excellent accuracy with limited data

Strong theoretical guarantees

Performs well with molecular fingerprints

---

Side-by-side comparison (drug discovery context)



Model | Interpretability | Handles Nonlinearity | Data Size | Typical Use
-- | -- | -- | -- | --
Logistic Regression | High | ❌ | Small–medium | Baselines, early filtering
Random Forest | Medium | ✅ | Medium–large | QSAR, ADMET, screening
SVM | Low–medium | ✅ (kernels) | Small–medium | High-accuracy classifiers


How they fit into a real drug discovery pipeline

A typical workflow might look like:

* Logistic Regression

> * Fast filtering of huge libraries

* Random Forest or SVM

> * More accurate activity & toxicity prediction

* Docking / Molecular Dynamics

> * Structural validation

* Wet-lab experiments

> * Final confirmation

