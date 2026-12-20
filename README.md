<p align="center">
  <img src="resources/logo_polito.jpg" alt="Politecnico di Torino"/>
</p>

<h1 align="center">Artificial Intelligence &amp; Cybersecurity</h1>
<p align="center">
  <strong>M.Sc. in Cybersecurity Engineering — Politecnico di Torino</strong><br>
  <em>Academic Year 2026/2027 — Group 9</em>
</p>

<p align="center">
  <a href="https://www.polito.it/"><img src="https://img.shields.io/badge/Institution-Politecnico%20di%20Torino-b5121b.svg" alt="PoliTO"></a>
  <a href="#"><img src="https://img.shields.io/badge/Course-AI%20%26%20Cybersecurity-003366.svg" alt="Course"></a>
  <a href="#"><img src="https://img.shields.io/badge/Degree-M.Sc.%20Cybersecurity%20Engineering-blue.svg" alt="Degree"></a>
  <a href="#"><img src="https://img.shields.io/badge/Reports-PDF%20Available-brightgreen.svg" alt="Reports"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2001-Completed-success.svg" alt="Lab 01"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2002-In%20Progress-yellow.svg" alt="Lab 02"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2003-Completed-success.svg" alt="Lab 03"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2004-In%20Progress-yellow.svg" alt="Lab 04"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/scikit--learn-ML%20Toolkit-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## 📌 Overview

Laboratory work, notebooks, datasets and technical reports for the **Artificial Intelligence and Cybersecurity** course (Group 9). Each lab studies how data representation and modelling choices affect ML models on security data.

| Lab | Topic | Status | Materials |
| :-- | :-- | :-: | :-- |
| [Lab 01](labs/lab01/) | Feed-forward networks for network intrusion detection | ✅ Done | [Report](labs/lab01/report/group09_lab1.pdf) • [Notebook](labs/lab01/notebook.html) |
| [Lab 02](labs/lab02/) | Model engineering on API-call sequences (BoW, FFNN, RNN, GNN) | 🚧 In progress | [Notes](labs/lab02/notes/Lab2_FFNN_RNN_GNN.pdf) |
| [Lab 03](labs/lab03/) | Supervised vs unsupervised anomaly detection | ✅ Done | [Report](labs/lab03/report/latex/group09_lab3.pdf) • [Notebook](labs/lab03/notebook.ipynb) |
| [Lab 04](labs/lab04/) | Language models for malicious SSH sessions (NLP) | 🚧 In progress | [Report](labs/lab04/report/latex/group09_lab4.pdf) • [Notebook](labs/lab04/notebook.ipynb) |

---

## 🔬 Labs in brief

### Lab 01 — Network Intrusion Detection
Four-class classification (`Benign`, `Brute Force`, `DoS Hulk`, `PortScan`) on 31,507 network flows (29,384 after cleaning).
* Preprocessing: `log1p + StandardScaler` fitted on train only, stratified 70/15/15 split.
* Baseline (one 64-unit hidden layer): validation macro-F1 **0.983**.
* Destination port is a shortcut feature: removing it drops macro-F1 to 0.959, mostly hurting `PortScan`.
* Class weighting raises rare-class recall but lowers precision and macro-F1.
* 24 controlled runs: data decisions mattered more than architecture; best test macro-F1 **0.964**.

### Lab 02 — API-Call Sequences *(in progress)*
Malware vs goodware on 22,830 Windows API-call sequences (Cuckoo Sandbox). Plan: Bag-of-Words baseline → FFNN → RNN → GNN, to test whether call order and transition structure matter.

### Lab 03 — Anomaly Detection
Vanilla network IDS with 41 features per connection; classes `normal`, `dos`, `probe`, `r2l`. Compares One-Class SVM, LOF, K-Means, DBSCAN, autoencoders and PCA/AE representations (21 logged runs). Labels are never used for fitting.
* Training on **clean normal traffic** gives the best results; both OC-SVM and autoencoder **collapse when attacks contaminate** the training set.
* Knowing the contamination rate helps only partly: it fixes *how many* points are flagged, not *which*.
* Attacks don't always look like anomalies: repetitive DoS/probe traffic forms dense regions learned as normal, and **R2L** imitates normal FTP and is missed even with clean data.
* The autoencoder is only slightly better than the OC-SVM, which trains ~800× faster (0.05 s vs 40.7 s).

### Lab 04 — NLP on SSH Sessions *(in progress)*
Word-level classification of attacker commands into 7 tactics on 251 training and 108 test SSH sessions. Compares a pre-trained BERT, a randomly initialised model, a code-specific model (UniXcoder) and partial fine-tuning, with 11 logged runs.
* Pre-training is what makes ~200 labelled sessions enough (+0.12 macro-F1, robust on test).
* Code pre-training helps on code-heavy tactics, but the advantage is only tentative on the small test set.
* The best model (R7) reaches test macro-F1 **0.780**; predictions need to be read against collection and annotation artefacts.

---

## 📂 Repository Structure

```text
polito-ai/
├── README.md
├── resources/                 # Logo
├── docs/                      # Course material
└── labs/
    ├── lab01/                 # notebook, dataset, report/ (PDF + LaTeX), notes/
    ├── lab02/                 # notes/, train.json, test.json
    ├── lab03/                 # notebook, datasets, figures/, report/latex (PDF + sources)
    └── lab04/                 # notebook, datasets/, report/latex (PDF + sources)
```

---

## ⚙️ Environment

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install numpy pandas matplotlib scikit-learn torch jupyter ipykernel
```

All experiments use a fixed seed (`SEED = 42`). Each lab notebook is self-contained once its dataset is in the same folder.

---

## 👥 Authors

| Member | Student ID |
| :--- | :---: |
| **Antonio Amendolara** | s364109 |
| **Andrea Bruno** | s359688 |
| **Alberto Mercurelli** | s360214 |
| **Emanuele Tocci** | s363290 |

---

## 📜 Academic Integrity

Educational artifacts for the course at **Politecnico di Torino**, produced on academic datasets for study purposes only. Please do not reuse reports or notebooks in violation of the course's academic-integrity rules.
