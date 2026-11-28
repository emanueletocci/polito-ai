<p align="center">
  <img src="resources/logo_polito.jpg" alt="Politecnico di Torino"/>
</p>

<h1 align="center">Artificial Intelligence &amp; Cybersecurity</h1>
<p align="center">
  <strong>M.Sc. in Cybersecurity Engineering — Politecnico di Torino</strong><br>
  <em>Academic Year 2025/2026 — Group 9</em>
</p>

<p align="center">
  <a href="https://www.polito.it/"><img src="https://img.shields.io/badge/Institution-Politecnico%20di%20Torino-b5121b.svg" alt="PoliTO"></a>
  <a href="#"><img src="https://img.shields.io/badge/Course-AI%20%26%20Cybersecurity-003366.svg" alt="Course"></a>
  <a href="#"><img src="https://img.shields.io/badge/Degree-M.Sc.%20Cybersecurity%20Engineering-blue.svg" alt="Degree"></a>
  <a href="#"><img src="https://img.shields.io/badge/Reports-PDF%20Available-brightgreen.svg" alt="Reports"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2001-Completed-success.svg" alt="Lab 01"></a>
  <a href="#"><img src="https://img.shields.io/badge/Lab%2002-In%20Progress-yellow.svg" alt="Lab 02"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/scikit--learn-ML%20Toolkit-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## 📌 Executive Summary

This repository contains the laboratory activities, executed notebooks, datasets, automation code and technical reports developed for the **Artificial Intelligence and Cybersecurity** course at **Politecnico di Torino**, Group 9.

The work explores how data representation, model architecture and training choices affect the performance of machine-learning models on security-related data:

1. **Network Intrusion Detection (Lab 01)**: A four-class classification task on network flows, comparing feed-forward neural network configurations, preprocessing strategies, feature bias and class-imbalance countermeasures.
2. **Model Engineering on API-Call Sequences (Lab 02)**: A malware-vs-goodware classification task on Windows API call sequences, moving from Bag-of-Words baselines to Feed-Forward, Recurrent and Graph Neural Networks.

---

## 📑 Technical Reports (Quick Access)

The complete laboratory reports, including methodology, experimental logbooks, tables and plots, are available below:

| Lab Module | Technical Topic | Format | Direct Link |
| :--- | :--- | :---: | :---: |
| **Lab 01** | **Feed-Forward Networks for Network Intrusion Detection** | PDF | [📄 View Report](labs/lab01/report/group09_lab1.pdf) |
| **Lab 01** | **Executed Notebook & Source Code** | HTML / IPYNB | [🌐 View Notebook](labs/lab01/notebook.html) • [💻 Download IPYNB](labs/lab01/notebook.ipynb) |
| **Lab 01** | **Packaged Submission (Group 9)** | ZIP | [📦 Download Archive](labs/lab01/group09_lab1.zip) |
| **Lab 02** | **Model Engineering: BoW, FFNN, RNN and GNN** | Notes / Dataset | [📘 View Lab Notes](labs/lab02/notes/Lab2_FFNN_RNN_GNN.pdf) |

---

## 🔬 Laboratory Modules Overview

### [Lab 01: Feed-Forward Networks for Network Intrusion Detection](labs/lab01/)

* **Testbed**: 31,507 network flows with 16 numerical features, labelled `Benign`, `Brute Force`, `DoS Hulk` and `PortScan`; PyTorch and scikit-learn pipelines executed on CPU.
* **Investigation**:
  * **Data Quality**: Identified 27 flows with infinite or missing values, 2 flows with negative durations/rates and 2,111 exact duplicates. After cleaning, 29,384 flows remain, with `Brute Force` still the minority class (4.9%).
  * **Preprocessing**: Compared `StandardScaler`, `RobustScaler` and `log1p + StandardScaler`; the last option, fitted on the training split only, was selected. The 70/15/15 split is stratified to preserve the class proportions.
  * **Baseline Model**: A single 64-unit ReLU hidden layer trained with AdamW reached a validation macro-F1 of **0.983** and accuracy of **0.992**.
  * **Feature Bias**: Counterfactual tests and a port-free dataset (`D2`) showed that the destination port carries a strong shortcut signal; removing it lowered validation macro-F1 from 0.983 to 0.959, with `PortScan` suffering the largest loss.
  * **Class Imbalance**: Class-weighted cross-entropy increased rare-class recall (`PortScan` recall 0.977) but reduced precision and overall macro-F1, showing that reweighting buys recall rather than balanced performance on this dataset.
  * **Model Engineering**: Across 24 controlled runs covering depth, width, batch size, optimizer, learning rate, early stopping, weight decay, dropout and batch normalization, data decisions consistently mattered more than architecture. The best test macro-F1 was **0.964**.
* 👉 **Read more**: [Lab 01 Report (PDF)](labs/lab01/report/group09_lab1.pdf) • [Executed Notebook](labs/lab01/notebook.html)

---

### [Lab 02: Model Engineering — BoW, FFNN, RNN and GNN](labs/lab02/)

* **Status**: _In progress_ — dataset and course material are available; notebook and report will be added as the lab advances.
* **Testbed**: 22,830 sequences of Windows API calls collected through a Cuckoo Sandbox (16,325 training / 6,505 test sequences), each labelled as malware or goodware.
* **Investigation**:
  * **Bag-of-Words Baseline**: Represent each sequence through unigram and bigram frequencies, and evaluate shallow classifiers to test whether local call order matters.
  * **Feed-Forward Networks**: Encode variable-length sequences into fixed-length inputs and study how the encoding affects the information available to the model.
  * **Recurrent Networks**: Process API calls sequentially to capture short-term and long-term dependencies between calls.
  * **Graph Neural Networks**: Represent each sequence as a directed API-call graph, comparing what the graph representation preserves and what it discards.
  * **Central Question**: Do call order and transition structure actually matter for malware classification on this dataset?
* 👉 **Read more**: [Lab 02 Notes (PDF)](labs/lab02/notes/Lab2_FFNN_RNN_GNN.pdf)

---

## 📂 Repository Structure

```text
polito-ai/
├── README.md                                         # Main Project Overview & Navigation
├── .gitignore                                        # Standardized git ignore rules
├── resources/
│   └── logo_polito.jpg                               # Politecnico di Torino emblem
└── labs/
    ├── lab01/
    │   ├── notebook.ipynb                            # Lab 01 source notebook
    │   ├── notebook.html                             # Executed notebook export
    │   ├── dataset_lab_1.csv                         # Network-flow dataset
    │   ├── group09_lab1.zip                          # Packaged submission archive
    │   ├── notes/                                    # Course slides & FFNN examples
    │   └── report/
    │       ├── group09_lab1.pdf                      # Complete Lab 01 Technical Report
    │       └── latex/                                # LaTeX sources and figures
    │
    └── lab02/
        ├── notes/
        │   └── Lab2_FFNN_RNN_GNN.pdf                 # Lab 02 assignment & guidelines
        ├── train.json                                # API-call sequences (training split)
        └── test.json                                 # API-call sequences (test split)
```

---

## ⚙️ Environment & Reproducibility

The notebooks are written in Python and rely on PyTorch, scikit-learn, pandas, NumPy and Matplotlib. A virtual environment is recommended:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

python -m pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn torch jupyter ipykernel

python -m ipykernel install --user --name=polito-ai --display-name="Python (PoliTO AI)"
```

All experiments set a fixed seed (`SEED = 42`) so that runs are reproducible. The Lab 01 notebook is self-contained once `dataset_lab_1.csv` is present in the same directory; the HTML export contains the executed outputs.

---

## 👥 Authors & Research Team

This laboratory work was conducted by students of the **M.Sc. in Cybersecurity Engineering** at **Politecnico di Torino**:

| Member | Student ID | Lab Contributions | GitHub Profile |
| :--- | :---: | :--- | :---: |
| **Antonio Amendolara** | s364109 | Lab 01, Lab 02 | [@AntonioAmendolara](https://github.com/AntonioAmendolara) |
| **Andrea Bruno** | s359688 | Lab 01, Lab 02 | — |
| **Alberto Mercurelli** | s360214 | Lab 01, Lab 02 | [@AlbertoMercurelli](https://github.com/AlbertoMercurelli) |
| **Emanuele Tocci** | s363290 | Lab 01, Lab 02 | [@emanueletocci](https://github.com/emanueletocci) |

---

## 📜 Academic Integrity & License

This repository contains educational and research artifacts produced for the **Artificial Intelligence and Cybersecurity** course at **Politecnico di Torino**. The experiments were conducted on academic datasets in a controlled setting, for study and model-evaluation purposes only. Please do not reuse the reports or notebooks in violation of the course's academic-integrity rules.
