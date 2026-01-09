# Predicting Riluzole Treatment Response in Amyotrophic Lateral Sclerosis Using Machine Learning

This repository contains the code, experiments, and results accompanying the research paper:

**“Predicting Riluzole Treatment Response in Amyotrophic Lateral Sclerosis Using Machine Learning on PRO-ACT Clinical Data.”**

The study proposes an explainable machine learning framework to predict heterogeneous patient response to riluzole therapy in ALS using longitudinal clinical features derived from the PRO-ACT dataset.

---

## 🧠 Project Overview

Amyotrophic Lateral Sclerosis (ALS) is a progressive and fatal neurodegenerative disease with limited treatment options. Riluzole, the first FDA-approved therapy for ALS, provides modest benefit with significant inter-patient variability in response.

This work formulates a binary classification task to distinguish **riluzole responders vs. non-responders** using longitudinal respiratory and motor function data, demographic variables, and derived progression metrics.

Key goals:

* Predict treatment response accurately
* Preserve clinical interpretability
* Evaluate the suitability of modern ML and deep learning models on healthcare tabular data

---

## 📊 Dataset

* **Source:** PRO-ACT (Pooled Resource Open-Access ALS Clinical Trials)
* **Samples:** 2,043 ALS patients
* **Data Type:** Longitudinal clinical trial records
* **Key Feature Categories:**

  * Respiratory function (Slow Vital Capacity, % predicted)
  * Motor strength progression (MS_Delta)
  * Demographics (age, sex, race, ethnicity)
  * Trial-level respiratory measurements

⚠️ **Note:** Due to licensing restrictions, the PRO-ACT dataset is not included in this repository.

---

## ⚙️ Models Evaluated

The following models were benchmarked using stratified train–test splits and K-fold cross-validation:

* Random Forest
* XGBoost
* LightGBM
* CatBoost
* Histogram Gradient Boosting
* Explainable Boosting Machine (EBM)
* Multi-Layer Perceptron (MLP)
* TabNet
* Tab-Transformer (AutoGluon)
* Stacking Ensemble

---

## 🏆 Key Results

* Tree-based and boosting models achieved **85–87% accuracy**
* **Histogram Gradient Boosting and EBM** achieved the best test accuracy (87%)
* **XGBoost** demonstrated the most stable cross-validation performance
* **TabNet failed catastrophically**, achieving zero recall for responders

---

## 🔍 Interpretability & Insights

* Feature importance and SHAP analyses consistently identified:

  * **Slow Vital Capacity Delta** as the strongest predictor
  * **Age** as the second most influential factor
* Longitudinal change features outperformed static clinical measurements
* Deep learning attention-based models struggled with encoded clinical tabular data

---

## 📁 Repository Structure

* `notebooks/` – End-to-end analysis and modeling pipeline
* `paper/` – Final research paper (PDF)
* `figures/` – Key plots (feature importance, SHAP, confusion matrices)
* `results/` – Model performance summaries and CSV outputs
* `data/` – Placeholder (dataset not redistributed)

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/treatment_effect_analysis.ipynb
```

---

## 📌 Citation

If you use this work, please cite:

```
Tanvi Takle, "Predicting Riluzole Treatment Response in Amyotrophic Lateral Sclerosis Using Machine Learning on PRO-ACT Clinical Data", 2026.
```

---

## 🤝 Acknowledgements

This work uses data from the PRO-ACT database. The authors acknowledge the contributors of the original clinical trials that made this research possible.

---

## 📜 License

This project is released under the MIT License.
