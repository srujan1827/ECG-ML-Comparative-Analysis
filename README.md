# Enhancing Cardiac Diagnosis: Comparative Analysis of Machine Learning Techniques for ECG Signal Classification

This repository serves as the official project page for the research paper:

**Enhancing Cardiac Diagnosis: Comparative Analysis of Machine Learning Techniques for ECG Signal Classification**

Published in the **2025 Fourth International Conference on Power, Control and Computing Technologies (ICPC2T)**, IEEE.

---

## Abstract
Myocardial Infarction (MI), commonly referred to as a heart attack, results from interrupted blood flow to the heart muscle and requires timely and accurate diagnosis. Electrocardiograms (ECGs) are a widely used, non-invasive diagnostic tool; however, ECG interpretation is often affected by noise, signal variability, and complex waveform patterns.

This work presents a comprehensive comparative analysis of multiple machine learning algorithms for ECG signal classification aimed at improving myocardial infarction detection. ECG data are classified into five clinically relevant categories, and seven machine learning models are evaluated under a unified experimental framework. The results demonstrate that ensemble-based methods, particularly XGBoost, achieve superior performance, reaching an accuracy of 97.9%.

---

## Problem Statement
The task of myocardial infarction detection from ECG signals involves modeling ECG waveforms affected by noise and physiological variability. The objective is to learn a classification function that accurately maps extracted ECG features to predefined cardiac condition classes while minimizing classification error and improving diagnostic reliability.

---

## ECG Classification Categories
ECG signals are classified into the following five classes:
1. Normal
2. Fusion of Paced and Normal
3. Premature Ventricular Contraction
4. Atrial Premature
5. Fusion of Ventricular and Normal

---

## Datasets
- **MIT-BIH Arrhythmia Dataset**
  - Sampling frequency: 125 Hz
  - Total samples: 109,446
  - Five ECG heartbeat categories
- **PTB Diagnostic ECG Database** (used for data preparation and validation)

The datasets provide labeled ECG heartbeats representing both normal and abnormal cardiac conditions.

---

## Methodology Overview

### Data Preprocessing
To ensure data quality and robust learning, the following preprocessing steps were applied:
- Conversion of ECG signals into structured CSV format
- Duplicate handling to avoid bias
- Noise reduction using wavelet transforms and Butterworth filters
- Normalization for amplitude consistency
- Class balancing through sampling techniques
- Dataset splitting into training, validation, and testing sets

---

### Machine Learning Algorithms Evaluated
The following machine learning models were trained and evaluated using the same dataset and evaluation protocol:
- AdaBoost
- Decision Tree
- Gradient Boosting
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Random Forest
- XGBoost

Each model was assessed for its ability to accurately classify ECG signals into the predefined cardiac categories.

---

## Evaluation Metrics
Model performance was evaluated using standard statistical measures:
- Accuracy
- Precision
- Recall
- F1 Score

Confusion matrices and ROC curves were used to analyze classification behavior and class-wise performance.

---

## Results and Analysis
A detailed comparative analysis showed variation in performance across models. Ensemble-based approaches consistently outperformed simpler classifiers.

- **Best-performing model:** XGBoost  
- **Maximum accuracy achieved:** 97.9%  
- XGBoost demonstrated superior precision, recall, and F1-score across most ECG classes.
- Feature importance analysis identified clinically relevant ECG features such as:
  - QRS duration
  - ST-segment deviations
  - Heart rate variability

These results highlight the effectiveness of gradient-boosted decision trees for ECG-based cardiac diagnosis.

---

## Key Contributions
- Introduced a unified machine learning framework for ECG signal classification across five cardiac conditions.
- Performed an in-depth comparative evaluation of seven machine learning algorithms.
- Established XGBoost as the most effective model for myocardial infarction detection in the evaluated setting.
- Demonstrated the applicability of classical machine learning techniques in real-time and resource-constrained clinical environments.

---

## Implementation Status
The original experimental code is currently unavailable.

This repository will be updated with:
- Feature extraction scripts
- Model training pipelines
- Evaluation and reproducibility instructions

At present, this repository functions as a reference implementation and documentation page for the published research.

---

## Publication
**Conference:** 2025 Fourth International Conference on Power, Control and Computing Technologies (ICPC2T)  
**Publisher:** IEEE  
**DOI:** 10.1109/ICPC2T63847.2025.10958637  
**IEEE Xplore link:** To be added

---

## Citation
If you reference this work, please cite:

```bibtex
@inproceedings{ecgml2025,
  title={Enhancing Cardiac Diagnosis: Comparative Analysis of Machine Learning Techniques for ECG Signal Classification},
  booktitle={2025 Fourth International Conference on Power, Control and Computing Technologies (ICPC2T)},
  year={2025},
  publisher={IEEE}
}
