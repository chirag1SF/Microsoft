# Malware Family Classification — Microsoft BIG Dataset

A machine learning project that classifies malware samples into 9 distinct family types using classical ML models trained on binary-extracted features.

---

##  Overview

Malware classification is a core problem in cybersecurity. This project uses the [Microsoft BIG Malware Dataset](https://www.kaggle.com/datasets/muhammad4hmed/malwaremicrosoftbig) from Kaggle, which contains assembly and byte-level features extracted from real malware binaries. The goal is to correctly identify which malware family a given sample belongs to.

---

##  Malware Families

| Class | Family |
|---|---|
| 1 | Ramnit |
| 2 | Lollipop |
| 3 | Kelihos_v3 |
| 4 | Vundo |
| 5 | Simda |
| 6 | Tracur |
| 7 | Kelihos_v1 |
| 8 | Obfuscator.ACY |
| 9 | Gatak |

---

##  Tech Stack

- **Python** · Pandas · NumPy
- **Scikit-learn** — Random Forest, cross-validation, metrics
- **XGBoost** · **LightGBM** — gradient boosting models
- **Matplotlib** · **Seaborn** — visualization
- **Google Colab** — development environment

---

##  Pipeline

```text
Raw CSV Data
    │
    ▼
Exploratory Data Analysis (class distribution, feature audit)
    │
    ▼
Preprocessing (drop low-signal features, label encoding)
    │
    ▼
Feature Importance (Quick RF → top 200 features selected)
    │
    ▼
Model Training (Random Forest · XGBoost · LightGBM)
    │
    ▼
5-Fold Stratified Cross Validation
    │
    ▼
Soft-Voting Ensemble → Final Evaluation
```

---

## 📜 License

This project is open source under the [MIT License](LICENSE).

---

*Dataset credit: [Microsoft Malware Classification Challenge (BIG 2015)](https://www.kaggle.com/datasets/muhammad4hmed/malwaremicrosoftbig)*
