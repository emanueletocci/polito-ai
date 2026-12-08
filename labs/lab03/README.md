# Lab 03 — Supervised vs Unsupervised Anomaly Detection

Anomaly detection lab for the *AI in Industry / PoliTo AI* course. The goal is to build a
vanilla AI-based **Intrusion Detection System (IDS)** from network connection logs, and to
study how much we need to know about *normal* traffic in order to detect attacks.

Each connection record is described by its duration, protocol, service, payload content and
traffic statistics, and is labelled as **normal** or as one of three attack families:
`dos` (Denial of Service), `probe` (Probing) and `r2l` (Remote-to-Local). The binary label
(`binary_label`) collapses all attacks into a single *anomaly* class.

The lab moves from domain-expert analysis, through shallow anomaly detectors from different
families (boundary-, density- and clustering-based), to deep anomaly detection with
Autoencoders, and finally compares different **data representations** as input to the same
detector.

**Central question:** how much do you need to know about normal traffic to detect attacks —
and do the features of an attack always look like an anomaly?

## Contents

```
lab03/
├── Lab3_Anomaly_Detection.pdf   # assignment
├── Lab3_train.csv               # labelled training set (normal + attacks)
├── Lab3_test.csv                # held-out test set
└── report/                      # report sources
```

## Notebook

The full solution is available as a Colab notebook:

<https://colab.research.google.com/drive/1q-0D0_IkbggSu5JEWF4X09OfLPw5jEbU?usp=sharing>

## Dataset

Connection-level logs from a network IDS, split for you into `Lab3_train.csv` and
`Lab3_test.csv`. Features fall in three groups:

- **Basic features** — duration, protocol type (TCP/UDP), service (HTTP, FTP, …), transport
  layer status flags.
- **Content features** — payload information, e.g. failed logins, access to sensitive files,
  commands executed in the session.
- **Traffic features** — network-level statistics, e.g. number of connections to the same
  host or service within a time window, useful to spot scanning and flooding.

The last two columns are the attack label and the binary label (`0` normal, `1` any attack).
The test set is used **only** where a task explicitly asks for it; any validation set is
carved out of `train.csv`.

## Tasks

### Task 1 — The data from a domain-expert perspective
No model is trained here.
- Explore the dataset before any preprocessing: count categorical vs numerical attributes and
  look at the distribution of attack labels and of the binary label in train and test. The
  observed anomaly fraction has direct implications on the design of an anomaly detector.
- Preprocess categorical and numerical features, stating where each preprocessing parameter is
  estimated from (train only, to avoid leakage).
- Build three heatmaps (rows = attack labels, columns = numerical features) with the **mean**,
  **standard deviation** and **median** of each feature per attack type, and use them to argue
  which features distinguish which attacks.

### Task 2 — One-Class SVM: impact of the anomalies
Train an RBF-kernel OC-SVM; labels may be used to build training subsets and to evaluate, but
never as a supervised signal.
- **Normal traffic only** — train on clean normal data with a justified `nu`, compare against
  the default `nu = 0.5`, and report training false-positive rate and macro-F1. Discuss what
  `nu` controls, whether it can be zero, and how the choice affects normal points wrongly
  flagged as anomalous.
- **Normal + anomalous traffic** — with the aggregate contamination rate known but individual
  labels hidden, build subsets containing 0 %, 10 %, 20 %, 50 % and 100 % of the available
  anomalies, choosing `nu` from the known contamination each time. For the 100 % case also fit
  a model *without* knowing the contamination rate. Plot macro-F1 per subset and discuss
  whether comparing scores across different training subsets is a fair metric.
- **Generalisation** — evaluate the models trained on normal-only, 10 % and 100 % anomalies on
  the same test set: binary macro-F1, confusion matrices and **per-attack recall**. Discuss
  whether errors are false alarms or missed attacks, and link them to Task 1's feature analysis.

### Task 3 — Local Outlier Factor (LOF)
LOF compares the local density of a point with the densities of its nearest neighbours and
flags points that are substantially less dense. Using the full training data, compare four
values of `n_neighbors`, justify the selection criterion, fit the chosen configuration and
evaluate it on the test set. Discuss whether and why attack samples really have lower local
density, and how `n_neighbors` changes detection.

### Task 4 — Anomaly detection with clustering
Clustering does not look for anomalies directly, so they must be derived from the result.
- **4.A K-Means** — fit K-Means on the full training data, justify `k`, and inspect cluster
  size, attack-label distribution and purity (measurable only because labels are known here),
  plus the silhouette score per cluster. Use the distance to the closest centroid as an anomaly
  score with a justified threshold, and see which attacks it catches or misses. Then use t-SNE
  (three values of perplexity) to visualise the training set coloured by attack label and by
  cluster ID, and discuss the overlaps.
- **4.B DBSCAN** — choose `min_points` and `ε` with justification and treat the noise cluster
  (`-1`) as anomalies. Cross-reference noise points with the true labels, count the clusters
  found, and compare the behaviour with LOF.

### Task 6 — Deep anomaly detection with Autoencoders
- **6a — Autoencoder on normal data only** — build an Autoencoder with a shrinking encoder, a bottleneck and an
  expanding decoder. Train on normal data only, using the validation set to pick the number of
  epochs and the learning rate. Use the reconstruction error as the anomaly score with an
  estimated threshold, and plot the ECDF of the errors on (i) the normal-only validation set,
  (ii) the full training set and (iii) the test set, discussing where the errors are higher and
  why.
- **6b — Autoencoder on normal data and anomalies** — train a second Autoencoder on both, compare it with the
  previous one on the test set, and explain which one wins and why.

### Task 7 — PCA vs Autoencoder bottleneck
Compare a linear (PCA) and a non-linear (Autoencoder bottleneck) representation with the same
number of dimensions:
- **7a — Autoencoder bottleneck and OC-SVM**: extract the encoder from the best Task 6 model, compute bottleneck embeddings of the normal
  training data and train an OC-SVM on them, then evaluate on the test embeddings;
- **7b — PCA and OC-SVM**: fit PCA on the normal training data only, choose the number of components from explained
  variance, and train/evaluate an OC-SVM the same way.

Finally, rank the two OC-SVMs against the best original OC-SVM from Task 2 and against the
Autoencoder reconstruction-error detector, and discuss whether the Autoencoder representation
is actually meaningful for anomaly detection.

> Note: the assignment skips from Task 4 to Task 6 (there is no Task 5).

## Experimental discipline

- **Run budget:** ~25 logged training runs for the whole lab (≈10 OC-SVM, a couple for LOF,
  ≈4 clustering, ≈5 Autoencoder, ≈3 representations). Each logged run must be justified before
  it is executed, and only *one* thing should change per run.
- **Logbook:** a required deliverable — one row per training run with *what changed*,
  the *hypothesis written before running*, the *key validation result* and *what was concluded*.
  Preprocessing and data-analysis decisions (Task 1) belong in the report text, not the logbook.
- **Validation vs test:** keep training, validation and test separate; set random seeds where
  reproducibility matters.

## Deliverables

Per the lab rules, each group submits `groupID_lab3.zip` containing:
- the report `groupID_lab3.pdf` (max 10 pages) with approach, decisions, experiments, tables
  and plots;
- the experiment logbook (appendix or separate sheet, not counted in the page limit);
- the executed notebook (`.ipynb` + HTML export) and the code.
