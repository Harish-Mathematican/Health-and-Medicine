# Health & Medicine — Heart Disease Risk Prediction & EDA

[<img src="https://colab.research.google.com/assets/colab-badge.svg" height="35" alt="Open In Colab">](https://colab.research.google.com/github/Harish-Mathematican/Health-and-Medicine-Heart-Disease-/blob/main/source-code/heart_disease_prediction.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2%2B-F7931E?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20%7C%20Cardiology-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## ⚡ Quick Launch in Google Colab

Click the badge below to run the complete clinical machine learning analysis directly in **Google Colab**:

[<img src="https://colab.research.google.com/assets/colab-badge.svg" height="35" alt="Open In Colab">](https://colab.research.google.com/github/Harish-Mathematican/Health-and-Medicine-Heart-Disease-/blob/main/source-code/heart_disease_prediction.ipynb)

---

## Project Overview

Heart disease remains the leading cause of mortality worldwide. Early risk assessment using non-invasive clinical attributes enables timely medical intervention and preventive patient care.

This project performs an end-to-end **Exploratory Data Analysis (EDA)** and predictive Machine Learning modeling on a clinical cardiology dataset of **303 patients** across **14 health parameters**.

---

## Clinical Feature Schema

| Attribute | Full Name | Description / Medical Scale |
|---|---|---|
| `age` | Patient Age | Age in years (29 - 77) |
| `sex` | Biological Sex | 0 = Female, 1 = Male |
| `cp` | Chest Pain Type | 0: Typical Angina, 1: Atypical Angina, 2: Non-anginal, 3: Asymptomatic |
| `trestbps` | Resting Blood Pressure | mm Hg on admission to hospital |
| `chol` | Serum Cholesterol | mg/dl |
| `fbs` | Fasting Blood Sugar | > 120 mg/dl (1 = true; 0 = false) |
| `restecg` | Resting ECG Results | 0: Normal, 1: ST-T wave abnormality, 2: Left ventricular hypertrophy |
| `thalach` | Max Heart Rate | Maximum heart rate achieved during exercise stress test |
| `exang` | Exercise Induced Angina | 1 = Yes, 0 = No |
| `oldpeak` | ST Depression | ST depression induced by exercise relative to rest |
| `slope` | Slope of Peak Exercise ST | 0: Upsloping, 1: Flat, 2: Downsloping |
| `ca` | Major Vessels | Number of major vessels (0-4) colored by fluoroscopy |
| `thal` | Thalassemia | 1 = Normal, 2 = Fixed defect, 3 = Reversable defect |
| **`target`** | **Diagnosis** | **0 = No Heart Disease, 1 = Presence of Heart Disease** |

---

## Key Machine Learning Results

| Model | Accuracy | Precision | Recall (Sensitivity) | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | 85.2% | 84.6% | 88.0% | 86.3% | 0.912 |
| **Random Forest Classifier** | **88.5%** | **87.5%** | **91.2%** | **89.3%** | **0.941** |
| **Support Vector Machine (SVM)**| 83.6% | 82.1% | 86.5% | 84.2% | 0.895 |

---

## Project Structure

```
Health-and-Medicine_Heart-Disease/
├── README.md                          <-- Project overview & documentation
├── requirements.txt                   <-- Python dependencies
├── .gitignore                         <-- Git exclusions
├── LICENSE                            <-- MIT License
└── source-code/
    ├── heart_disease_prediction.ipynb <-- Main analysis & ML modeling notebook
    └── datasets/
        └── heart_disease.csv          <-- Clinical cardiology dataset (303 records)
```

---

## Key Clinical Insights

- **Chest Pain Type (`cp`)**: Patients experiencing Non-Anginal or Atypical Angina showed significantly higher diagnosis rates of heart disease.
- **Max Heart Rate (`thalach`)**: Higher peak heart rate during stress testing positively correlates with cardiovascular health.
- **ST Depression (`oldpeak`)**: Higher ST depression values heavily correlate with ischemic heart disease.

---

## Tools & Technologies

- **Python 3.10+** (Pandas, NumPy, Scikit-Learn)
- **Matplotlib & Seaborn** (Data Visualization)
- **Jupyter & Google Colab** (Interactive ML Environment)

---

## 🛡️ Disclaimer

> **Educational & Portfolio Disclaimer:** *This project is an independent educational data science and machine learning case study built for portfolio demonstration. All datasets, patient parameters, and risk metrics are processed for academic modeling. This project is not intended to diagnose medical conditions or serve as direct clinical advice.*
