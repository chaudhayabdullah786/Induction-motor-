# Induction Motor Fault Diagnosis using KNN & PCA

This repository contains the dataset, notebook implementation, and report for **Assignment 01 (Machine Learning for Data Science)**.  
The project focuses on diagnosing **induction motor faults** using **three-phase current signature data** and the **K-Nearest Neighbors (KNN)** algorithm. Dimensionality reduction is also applied using **Principal Component Analysis (PCA)**.

---

## 📌 Project Title
**Analysis of Induction Motor Current Signatures for Fault Diagnosis Using K-Nearest Neighbors**

---

## 👨‍🎓 Authors
- **Muhammad Abdullah** (Roll No: 231980077)  
- **Shawaiz Ali** (Roll No: 231980079)

---

## 📄 Abstract
This project implements a machine learning pipeline for classifying induction motor health conditions using time-domain current signals.  
The dataset includes **healthy** and **faulty motor states** under different fault severities and load conditions. A custom KNN classifier is implemented and evaluated. PCA is used to reduce feature dimensionality from **1000 to 400** to address computational complexity.

---

## 📂 Dataset Description
The dataset consists of time-domain current signatures recorded under:

### Motor Conditions
- Healthy
- Inner-race bearing faults (0.7mm to 1.7mm)
- Outer-race bearing faults (0.7mm to 1.7mm)
- Broken Rotor Bar (BRB) faults (BRB-12-4)

### Load Conditions
- 100W
- 200W
- 300W

Each CSV file represents a specific fault type, severity, and load condition.

Example filenames:
- `1.7inner-200watt.csv`
- `0.9outer-100watt.csv`
- `BRB-12-4-300watt.csv`
- `healthy.csv`

---

## ⚙️ Data Preprocessing
To prepare the dataset for classification:

- Raw time-series signals were segmented into **non-overlapping blocks of 1000 samples**
- Each block was converted into a **1×1000 feature vector**
- Labels were assigned automatically based on filenames
- All files were merged into one dataset
- Missing values were removed

Final dataset structure:
- **1000 features per sample**
- **1 label column**
- **19 unique classes**

---

## 🧠 Methodology

### K-Nearest Neighbors (KNN)
A custom KNN classifier was implemented using:
- Euclidean distance
- Majority voting mechanism

### Principal Component Analysis (PCA)
To reduce dimensionality and improve efficiency:
- Original feature size: **1000**
- Reduced feature size: **400**

---

## 📊 Train-Test Split
Dataset was divided into:
- **80% Training Data**
- **20% Testing Data**

---

## 📈 Results Summary

### KNN (Raw Data, k=5)
| Metric | Value |
|--------|-------|
| Accuracy | 28.26% |
| Precision (Weighted) | 28.82% |
| Recall (Weighted) | 28.26% |
| F1-Score (Weighted) | 27.47% |

### PCA + KNN
PCA reduced features to 400 dimensions. Accuracy remained approximately **26% – 28%**, but computation became faster.

---

## 🔍 Key Findings
- Classification accuracy is low due to strong overlap between classes in time-domain features.
- Similar fault severities and load conditions are difficult to distinguish.
- PCA improves efficiency but does not significantly increase accuracy.

---

## 🚀 Future Work
To improve classification performance:
- Extract frequency-domain features using **FFT**
- Apply **Wavelet Transform**
- Use advanced models such as:
  - SVM
  - Random Forest
  - CNN / Deep Learning

---

## 📁 Repository Contents
- Multiple CSV files (healthy, bearing faults, BRB faults)
- `Muhammad_Abdullah_231980077_Assignment_1_ML_for_Data_Science.ipynb`
- `231980077_231980079_report.pdf`

---

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/chaudhayabdullah786/Induction-motor-.git
