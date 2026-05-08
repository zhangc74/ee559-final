# EE559 Final Project — P-wave Detection in Seismic Signals

## Overview

This project focuses on detecting **earthquake P-wave signals** from short seismic waveform windows.
We formulate the task as a **binary classification problem**:

* **1** → earthquake
* **0** → noise

We compare multiple models with increasing complexity:

* Logistic Regression (LR)
* Weighted Logistic Regression
* Multi-Layer Perceptron (MLP)
* 1D Convolutional Neural Network (CNN)

The goal is not only to improve performance, but also to understand how **model choice and decision threshold** affect results.

---

## Dataset

We use a subset of the **INSTANCE seismic dataset** (INGV) 

* Total samples: 2000
* Balanced classes: 1000 earthquake / 1000 noise
* Input shape: (400, 3) waveform
* Train/Test split: 1600 / 400

---

## Preprocessing

All models share the same preprocessing pipeline:

1. Load waveform data from HDF5
2. Match traces with labels
3. Reshape (3, T) → (T, 3)
4. Extract fixed-length windows (400)
5. Assign labels (1 = earthquake, 0 = noise)
6. Shuffle with fixed seed
7. Train/test split (80/20)
8. Normalize using training mean and std

---

## Results

| Model        | Accuracy | Precision | Recall | F1   |
| ------------ | -------- | --------- | ------ | ---- |
| Logistic Reg | 0.59     | 0.54      | 1.00   | 0.71 |
| MLP          | 0.88     | 0.81      | 1.00   | 0.89 |
| CNN          | 0.72     | 0.64      | 1.00   | 0.78 |
| Improved CNN | 0.85     | 0.77      | 1.00   | 0.87 |

---

## Key Findings

* **Logistic Regression** is too simple → predicts almost everything as earthquake
* **MLP performs best**, capturing nonlinear patterns effectively
* **CNN learns useful features**, but needs threshold tuning
* **Decision threshold matters**: adjusting it significantly improves CNN performance

---

## Run the Project

### Google Colab

1. Open `earthquake_detect.ipynb` in Colab
2. Run all cells (dataset downloads automatically)

---

## Dependencies

All dependencies are installed automatically in Google Colab.

---

## References

* INSTANCE Dataset: https://github.com/INGV/instance
* Perol et al., *CNN for earthquake detection*, Science Advances (2018)
* Kiranyaz et al., *1D CNN for signal classification*, IEEE (2016)
* Hosmer et al., *Applied Logistic Regression* (2013)

---

## Team Members

* Chengtse Yang — Logistic Regression
* Chenyang Zhang — CNN models
* Yurui Feng — MLP

---
