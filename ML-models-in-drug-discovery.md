Here we explain what ML models are used in drug discovery, what each method is and how it works, then how it’s applied in drug discovery, with concrete examples so it doesn’t stay abstract.

## 1. Logistic Regression
### What it is

Logistic Regression is a statistical classification model used to predict a binary outcome (e.g., yes/no, active/inactive).

It models the probability that an input belongs to a class using a sigmoid (logistic) function

Output is a value between 0 and 1, interpreted as a probability

Despite the name, it’s used for classification, not regression

### Simple intuition:

“Given these molecular features, how likely is this compound to be active?”

### Key characteristics

Linear decision boundary

Fast to train

Easy to interpret (coefficients show feature importance)

Works best when the relationship between features and outcome is roughly linear

### Use in drug discovery

Logistic Regression is often used as a baseline or screening model.

Common applications:

Activity prediction

Predict whether a compound is active vs inactive against a biological target

Inputs: molecular descriptors (MW, logP, HBD/HBA, fingerprints)

ADMET classification

Toxic vs non-toxic

Permeable vs non-permeable

CYP inhibitor vs non-inhibitor

Early-stage filtering

Quickly screen millions of compounds

Remove low-probability candidates early to save resources

### Why it’s useful

Highly interpretable → chemists can see why a compound is predicted active

Good when data is limited

Often used to benchmark more complex models

---




