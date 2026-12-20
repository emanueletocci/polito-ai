# Lab 03 — Supervised vs Unsupervised Anomaly Detection

Vanilla network **Intrusion Detection System (IDS)** built from connection logs. Each record has 41 features and is labelled `normal` or as one of three attack families: `dos`, `probe`, `r2l`. The binary label (`binary_label`) collapses all attacks into a single *anomaly* class.

**Central question:** how much do you need to know about normal traffic to detect attacks, and do attacks always look like anomalies?

## Contents

```
lab03/
├── notebook.ipynb               # full solution (code, results, answers, logbook)
├── Lab3_train.csv               # labelled training set
├── Lab3_test.csv                # held-out test set
├── Lab3_Anomaly_Detection.pdf   # assignment
├── figures/                     # figures exported by the notebook
└── report/latex/                # report sources and compiled PDF (group09_lab3.pdf)
```

## Approach

| Task | Method |
| :-- | :-- |
| 1 | Domain-expert analysis: preprocessing and per-attack heatmaps |
| 2 | One-Class SVM: normal-only vs contaminated training, generalisation to the test set |
| 3 | Local Outlier Factor |
| 4 | Clustering-based detection: K-Means and DBSCAN |
| 6 | Autoencoders: normal-only vs normal + anomalies |
| 7 | PCA vs Autoencoder bottleneck as input to an OC-SVM |

The assignment has no Task 5. Labels are never used to fit a model, only to build training subsets and to evaluate. Each training run (R1–R21) is recorded in the logbook at the end of the notebook and in the report appendix.

## Main findings

- Training on **clean normal traffic** gives the best results; OC-SVM and autoencoder both degrade sharply when attacks contaminate the training set.
- Knowing the contamination rate fixes *how many* points are flagged, not *which* ones.
- Repetitive DoS and probe traffic forms dense regions learned as normal, while **R2L** imitates normal FTP and is missed even with clean data.
- The autoencoder is only slightly better than the OC-SVM, which trains about 800× faster.

## Reproducing

Run `notebook.ipynb` from this folder, with the two CSV files in the same directory (seed 42). The report is built from `report/latex/group09_lab3.tex`.
