# Pattern Recognition Project
### Comparative Study of Parametric and Non-Parametric Classifiers on the Two Moons Dataset

Full implementation of the assignment: MLE, Bayesian MAP parameter estimation, EM (Gaussian
Mixture Model), Parzen-window KDE, and k-NN density estimation — each paired with a Bayes
**MAP classifier** and a decision-boundary plot — all implemented **from scratch** with
`numpy`/`scipy`/`matplotlib`/`pandas` only. `scikit-learn` is used *exclusively* to generate
the `make_moons` dataset, exactly as specified in the brief; no `GaussianMixture`,
`KernelDensity`, or `KNeighborsClassifier` is used anywhere.

## Contents

```
repo/
├── README.md
├── requirements.txt
├── notebooks/
│   └── Two_Moons_Pattern_Recognition.ipynb   # fully executed, all outputs/plots embedded
└── figures/                                  # PNG exports of every plot in the notebook
```

## Tasks implemented

| Task | Method | Section |
|---|---|---|
| 1 | MLE — single Gaussian per class | `Task 1` |
| 2 | Bayesian MAP parameter estimation (Gaussian prior on the mean) | `Task 2` |
| 3 | EM algorithm — Gaussian Mixture Model (K=3) per class | `Task 3` |
| 4 | Parzen-window (Gaussian-kernel KDE) per class | `Task 4` |
| 5 | k-NN density estimation per class | `Task 5` |
| 6 | Comparative analysis (accuracy, boundary shape, hyperparameter sensitivity, complexity) | `Task 6` |

Every task uses the same MAP decision rule:

$$\hat y(x) = \arg\max_{i} \; \hat p(x \mid \omega_i)\,\hat P(\omega_i)$$

## Results summary (test set, 150 held-out points)

| Method | Test Accuracy |
|---|---|
| MLE (single Gaussian) | ~0.87 |
| Bayesian MAP (single Gaussian) | ~0.87 |
| EM — GMM (K=3) | ~0.93 |
| Parzen-window KDE (h=0.25) | ~0.95 |
| k-NN density (k=10) | ~0.94 |

Non-parametric / mixture methods clearly outperform the single-Gaussian parametric methods on
this non-linearly-separable dataset — see `Task 6` in the notebook for the full discussion of
accuracy, boundary smoothness, hyperparameter sensitivity, and computational cost.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Two_Moons_Pattern_Recognition.ipynb
```

The notebook is already fully executed — you can also just read it top to bottom, or re-run
`Kernel > Restart & Run All` to regenerate everything from scratch (deterministic, seeded with
`random_state=42` throughout).

## What's still on you

The assignment also asks for a **25–30 minute video walkthrough** explaining the math and
demonstrating the code — that has to be recorded by you personally; it can't be generated here.
Everything else (code, math write-ups in markdown cells, plots, comparative analysis) is done.

Deadline noted in the brief: **20 July 2026**.
