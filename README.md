# Adult dataset: fairness notebook

This folder contains a hands-on exercise for the [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult): exploratory analysis of representation, a baseline logistic regression model, group-wise precision/recall, a simple **reweighting** mitigation, and a short discussion of **accuracy vs fairness**.

For a concise write-up of how we interpret this work (data limits, metrics, mitigation, trade-offs), see [OBSERVATIONS.md](OBSERVATIONS.md).

## Setup

```bash
cd ethics
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

The notebook downloads `adult.data` from the UCI repository on first run (requires network).

## Run

```bash
jupyter notebook adult_fairness_analysis.ipynb
```

Run **Kernel → Restart & Run All** so cells execute in order.

## What the notebook does

| Step | Content |
|------|--------|
| **EDA** | Counts and percentages by `sex`, `race`, and age bins; highlights smallest groups. |
| **Baseline** | `income >50K` → binary “hired” proxy; logistic regression; overall accuracy, precision, recall, F1. |
| **Fairness checks** | Precision and recall **per group** on the held-out test set; max−min gaps. |
| **Mitigation** | Training `sample_weight` inversely proportional to frequency of `(sex, race, age_group)` intersections; retrain and compare. |
| **Discussion** | When to prioritize fairness vs accuracy (normative + practical framing). |

## Interpretation notes

- **`sex`** in Adult is a coarse label (Male/Female); treat it as a **gender-related proxy**, not a full gender identity representation.
- **Reweighting** can move overall accuracy and group-wise metrics in either direction; always inspect **your** before/after tables rather than assuming gaps always shrink.
- For **deployment** in sensitive domains, you often **should not** use protected attributes as model inputs unless legally required; the notebook keeps them in `X` for the assigned “accuracy-first” baseline—see the discussion cell for alternatives.
