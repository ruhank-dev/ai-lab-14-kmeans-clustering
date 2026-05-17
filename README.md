<div align="center">
<img src="assets/banner.svg" width="100%" alt="AI LAB 14"/>
</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Setup](#setup) &nbsp;·&nbsp; [How to Run](#how-to-run)

---

## Overview

**Lab 14** implements K-Means clustering on the Pumpkin Seeds Dataset — an unsupervised learning task where the model groups data without any labels. The full analysis covers optimal K selection, cluster fitting, dimensionality reduction for visualisation, and quantitative evaluation.

---

## What Was Built

**Task 1 — Full K-Means Analysis**
Loads `Pumpkin_Seeds_Dataset.xlsx`. Separates numeric features, encodes the class label, scales with `StandardScaler`.

**Part (a) — Elbow Method + Silhouette Score:** Runs K-Means for K = 2 to 10. Plots inertia (within-cluster sum of squares) to find the elbow. Computes Silhouette Score for each K to find the best-separated clustering.

**Part (b) — Fit K-Means:** Fits the model with the optimal K found above.

**Part (c) — PCA Visualisation:** Reduces to 2 principal components with `PCA`. Plots clusters in 2D — each point coloured by cluster assignment.

**Part (d) — Confusion Matrix & Adjusted Rand Index:** Compares cluster assignments to the true class labels. Computes `adjusted_rand_score` to measure how well the unsupervised clusters align with the ground truth. Plots the confusion matrix.

**Part (e) — Accuracy:** Computes accuracy after aligning cluster labels to ground truth via majority vote mapping.

**Part (f) — Conclusion:** Markdown cell discussing K-Means effectiveness, what the metrics revealed, and one evident limitation (e.g. sensitivity to initialisation, assumption of spherical clusters).

---

## Setup

```bash
pip install jupyter pandas numpy matplotlib scikit-learn openpyxl
```

---

## How to Run

```bash
jupyter notebook i230062_A_LAB14.ipynb
```

Requires `Pumpkin_Seeds_Dataset.xlsx` in the same directory.

---

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |

**CS3105 — Artificial Intelligence · Spring 2026 · FAST NUCES Islamabad**

</div>

---

<div align="center"><sub>github.com/ruhank-dev</sub></div>
