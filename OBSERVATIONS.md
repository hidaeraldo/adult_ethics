# Observations: what we take away from this exercise

This note captures how we are **framing** the Adult fairness notebook—not new experimental results. Use it alongside [adult_fairness_analysis.ipynb](adult_fairness_analysis.ipynb).

## What the data actually is

- The [UCI Adult](https://archive.ics.uci.edu/dataset/2/adult) dataset is **Census-related tabular data** about adults, with a label derived from **income bracket**, not from a real employer’s “hire / no-hire” decision.
- Treating **`income >50K` as “hired”** is a **pedagogical proxy** so we can practice binary classification and group-wise evaluation. It is **not** a claim that income equals hiring or that the label is causal.

## What we are measuring in EDA

- **Representation** (counts and shares by `sex`, `race`, and age bins) tells us **who appears in the sample**, not whether the sampling process was fair or whether the world should look like this distribution.
- **Underrepresented groups** (smaller counts or percentages) matter for **statistical reliability**: metrics for very small groups bounce more from split to split, and models may **underfit** patterns that are rare in training unless we address imbalance or use priors.

## What the baseline model is doing

- We train a **logistic regression** pipeline with scaling and one-hot encoding to maximize **standard predictive performance** (accuracy, precision, recall, F1) on a held-out test set.
- The baseline is explicitly **“accuracy first, no fairness intervention”**: it answers how well a simple linear boundary separates the proxy label, **not** whether the setup is ethically acceptable for a real hiring system.

## What “fairness checks” mean here

- Reporting **precision and recall separately by group** (e.g. by `sex`, `race`, age bin) shows whether the **costs of errors** are spread similarly across groups.
  - **Precision** for the positive class (“predicted hired”): among predicted positives, how many were correct? Low precision for a group can mean **more false alarms** for that group.
  - **Recall** for the positive class: among true positives in that group, how many did we catch? Low recall can mean **systematically missing** high-income (proxy-hired) individuals in that group.
- **Max − min gaps** across groups are a simple **disparity summary**, not a legal test of discrimination and not a full fairness taxonomy (many other definitions exist).

## What reweighting does (and does not) do

- **Inverse-frequency weights** on training intersections (here: `sex` × `race` × `age_group`) **increase the loss contribution** of rows from rarer combinations so the optimizer pays more attention to them.
- Retraining with `sample_weight` can **change** overall accuracy and group-wise precision/recall; it does **not** guarantee “fairer” outcomes in every metric or for every stakeholder definition of fairness.
- Reweighting operates on **who is emphasized during training**; it does not fix **label bias**, **missing variables**, or **misuse** of the model in deployment.

## Accuracy vs fairness (how we understand the trade-off)

- **Accuracy** averages performance over the test distribution. If some groups are small or have different **base rates** for the positive class, a model can look “accurate” overall while **failing specific groups** on precision or recall.
- **Fairness** (in this lab: more equitable error profiles across groups) often matters when **errors are not equally costly** for everyone, when **norms or law** require equitable treatment, or when **trust** depends on not systematically disadvantaging a group.
- So we do **not** treat “always maximize accuracy” or “always maximize fairness” as universal rules. The defensible stance is **contextual**: define who is affected, what errors mean in real life, and which **constraints** (e.g. minimum recall per group) belong next to the headline metric.

## Limits of the variables we call “demographics”

- **`sex`** in Adult is a **coarse binary label** (Male/Female). It is a weak stand-in for gender and does not represent non-binary or more nuanced identity.
- **`race`** categories are **dataset-specific** and historically loaded; results should be interpreted with care and domain expertise, not as neutral “ground truth.”

## What we think we learned in one sentence

**A single scalar accuracy score is insufficient when decisions (or proxies for decisions) affect different groups differently; group-wise metrics and simple mitigations like reweighting help surface trade-offs, but they do not replace careful problem formulation, governance, and domain-specific fairness criteria.**
