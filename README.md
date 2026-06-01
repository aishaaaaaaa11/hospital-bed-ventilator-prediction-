# 🏥 Hospital Bed & Ventilator Demand Prediction

Predictive modelling for healthcare resource planning using real-world HRR Scorecard data published by the Harvard Global Health Institute.

---

## Problem Statement

During patient surges, hospitals need to know — days in advance — whether they will have enough beds and ventilators. This project builds ML models to forecast available bed capacity and ICU ventilator demand across US Hospital Referral Regions (HRRs), and classifies each region into a capacity tier to trigger proactive resource allocation.

---

## Dataset

**Source:** Harvard Global Health Institute (HGHI) — HRR Scorecard  
**Coverage:** 306 US Hospital Referral Regions under 20% / 40% / 60% infection scenarios  
**Original link:** https://docs.google.com/spreadsheets/d/1xAyBFTrlxSsTKQS7IDyr_Ah4JLBYj6_HX6ijKdm4fAY

> The CSV is not bundled in this repo. The notebook reproduces an equivalent dataset programmatically so it runs for anyone without a file download. To use the original data, download it from the link above and update the `path` variable in Section 2.

**Key columns used:**
- `Projected Hospitalized` — incoming patient load per region
- `Available Hospital Beds` — beds available for COVID patients
- `ICU Beds` — ventilators / ICU capacity

---

## What This Project Does

| Task | Models | Metric |
|---|---|---|
| Bed demand regression | Linear Regression, Random Forest Regressor | MAE, RMSE |
| Ventilator demand regression | Linear Regression, Random Forest Regressor | MAE, RMSE |
| Capacity tier classification | KNN (scaled), Random Forest Classifier | CV Accuracy, F1 |

**Capacity tiers defined:**
- 🔴 Critical — fewer than 200 beds available
- 🟡 Moderate — 200 to 500 beds available
- 🟢 Adequate — more than 500 beds available

---

## Key Techniques

- **Feature engineering** — lag features and 3/5-period rolling averages to capture temporal demand patterns
- **StandardScaler + Pipeline** — correct distance normalisation for KNN
- **GridSearchCV** — systematic hyperparameter tuning for both KNN (`n_neighbors`) and Random Forest (`n_estimators`, `max_depth`)
- **Learning curves** — bias-variance diagnosis for both classifiers
- **5-fold cross-validation** — robust model evaluation beyond a single train/test split
- **Prediction simulator** — input any patient count, get predicted beds, ventilators, and capacity tier

---

## Results

| Model | Task | Result |
|---|---|---|
| Linear Regression | Beds regression | Baseline |
| Random Forest Regressor | Beds regression | Lower RMSE than LR |
| KNN (tuned, scaled) | Capacity classification | Strong CV accuracy |
| Random Forest Classifier (tuned) | Capacity classification | Best classifier |

---

## Project Structure

```
hospital-bed-ventilator-prediction/
├── hospital ventilator.ipynb     # Main notebook — run top to bottom
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/hospital-bed-ventilator-prediction.git
cd hospital-bed-ventilator-prediction

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# 3. Open the notebook
jupyter notebook hospital ventilator.ipynb
```

---

## Skills Demonstrated

`Python` `pandas` `NumPy` `scikit-learn` `matplotlib` `seaborn`  
`Regression` `Classification` `Feature Engineering` `GridSearchCV` `Cross-Validation` `Pipeline` `Learning Curves`

---

## Author

**Aisha Neha**  
 
[GitHub](https://github.com/aishaaaaaaa11) 
[LinkedIn](https://www.linkedin.com/in/aisha-neha-685021407/)
