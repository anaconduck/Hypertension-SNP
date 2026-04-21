# 📊 Dataset Documentation

## 🧾 Overview

This repository contains a high-dimensional dataset used for classification tasks. The dataset is structured for machine learning and deep learning experiments, particularly for models such as DNN, LSTM, and hybrid approaches.

---

## 📐 Dataset Dimensions

| Property       | Value           |
| -------------- | --------------- |
| Total Samples  | **2051**        |
| Total Features | **4586**        |
| Target Column  | **1**           |
| Data Shape     | **2051 × 4586** |

> The dataset consists of 2051 samples and 4586 input features, excluding the target variable.

---

## 🧩 Data Structure

* Each row represents **one sample**
* Each column represents:

  * **Features (4586 columns)** → numerical input variables
  * **1 target column** → binary classification label (0 or 1)

---

## 🎯 Target Variable

| Label | Description    |
| ----- | -------------- |
| 0     | Negative class |
| 1     | Positive class |

---

## ⚖️ Class Distribution

| Class | Samples | Percentage |
| ----- | ------- | ---------- |
| 0     | 635     | 31%        |
| 1     | 1416    | 69%        |

> The dataset is **imbalanced**, with a higher proportion of positive samples.

---

## 🔀 Data Splitting Strategy

The dataset is split using a **stratified 80:20 ratio**:

| Dataset      | Samples |
| ------------ | ------- |
| Training Set | 1641    |
| Testing Set  | 410     |

---

## ⚙️ Preprocessing

To address class imbalance:

* **SMOTE (Synthetic Minority Oversampling Technique)** is applied **only to the training set**
* After SMOTE:

| Dataset      | Class 0 | Class 1 | Total |
| ------------ | ------- | ------- | ----- |
| Training Set | 1133    | 1133    | 2266  |

> The testing set remains unchanged to ensure unbiased evaluation.

---

## 🧠 Key Characteristics

* High-dimensional feature space (**4586 features**)
* Suitable for:

  * Deep Neural Networks (DNN)
  * Long Short-Term Memory (LSTM)
  * Hybrid models (e.g., DNN + optimization)
* Requires:

  * Feature scaling (recommended)
  * Regularization to prevent overfitting

---

## 📦 Usage

```python
import pandas as pd

df = pd.read_csv("dataset.csv")

X = df.drop("target", axis=1)
y = df["target"]
```

---

## 📌 Notes

* Ensure proper **train-test split before applying SMOTE**
* Avoid applying oversampling to the test set (to prevent data leakage)
* Recommended evaluation metrics:

  * Accuracy
  * F1-score
  * ROC-AUC
  * PR-AUC

---

## 📄 License

This dataset is provided for research and academic purposes.

---

## 👨‍💻 Author

Developed as part of research in machine learning and deep learning for classification tasks.
