# Data-Centric AI (81137) — Option 1: Data Augmentation for Imbalanced Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vigno04/dcai-project/blob/main/notebooks/notebook.ipynb)

Course project for **81137 Data-Centric AI** (Module I: Prof. M. Golfarelli, Module II: Prof. M. Francia — DISI, University of Bologna, A.A. 2026/2027).

## Project Approach (Option 1 — Algorithm Study)

1. **Algorithm-first study:** analyze mechanisms, geometric assumptions, pros/cons, and failure modes across imbalance-handling families (weighting/undersampling, uniform interpolation, boundary/adaptive oversampling, neighborhood cleaning, and hybrids).
2. **Regime-driven dataset selection:** select 3–4 datasets specifically to instantiate distinct data conditions (clean/scarce minority, high boundary overlap, mixed categoricals, extreme imbalance) and verify where each technique succeeds or fails.
3. **Model inductive bias comparison:** evaluate impact across `LogisticRegression` (linear), `KNeighborsClassifier` (distance-based), and `DecisionTreeClassifier` (axis-aligned) inside leakage-free `imblearn` pipelines.

## Repository Structure

```
dcai-project/
├── notebooks/
│   └── notebook.ipynb      # Colab-runnable experiments (2D regimes, 4 real datasets, audit & holdout)
├── paper/
│   ├── paper.tex           # 4-page IEEEtran paper (Option 1 layout)
│   ├── references.bib      # Foundational BibTeX references
│   └── figs/               # Exported plots for paper/slides
└── slides/
    ├── outline.md          # 10-12 slide (~10 min) presentation structure
    └── slides.pptx         # Final slide deck
```