# Triageist — Emergency Room Triage Acuity Prediction

**Kaggle Hackathon 2026 | Prize Pool: $10,000**

[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/monsurhabib/triageist)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

---

## Problem

Emergency departments use the **Emergency Severity Index (ESI)** to prioritize patients — from ESI 1 (immediate) to ESI 5 (non-urgent). Manual triage is time-consuming and inconsistent under pressure.

**Goal:** Predict ESI triage acuity level from patient vitals and clinical features using machine learning.

---

## Approach

| Step | Action |
|------|--------|
| 1 | Generated synthetic 5,000-row clinical dataset with realistic vitals |
| 2 | Exploratory Data Analysis — distributions, correlations, class balance |
| 3 | Feature engineering — age groups, vital sign flags |
| 4 | Random Forest Classifier — multi-class ESI prediction |
| 5 | Evaluation — accuracy, classification report, confusion matrix |

---

## Results

- **Model:** Random Forest Classifier
- **Dataset:** 5,000 synthetic patient records
- **Features:** Age, heart rate, blood pressure, oxygen saturation, temperature, chief complaint
- **Target:** ESI Level (1–5)

---

## Key Files

| File | Description |
|------|-------------|
| `triageist.ipynb` | Full notebook — EDA, modeling, evaluation |
| `eda_charts.png` | Exploratory analysis charts |

---

## Honest Limitations

- Dataset is **synthetic** — real-world validation requires clinical data (e.g., MIMIC-IV-ED)
- Class imbalance exists in real ER data — SMOTE or weighted models needed for production
- Feature set is simplified — real triage uses more nuanced clinical judgment

---

## Links

- 📓 [Kaggle Notebook](https://www.kaggle.com/code/monsurhabib/triageist)
- 👤 [Kaggle Profile](https://www.kaggle.com/monsurhabib)
- 💼 [LinkedIn](https://linkedin.com/in/mdmonsurhabib)
