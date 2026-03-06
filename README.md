# breast-cancer-classification-
Breast Cancer Classification 
# 🎗️ Breast Cancer Tumour Classification — Machine Learning Pipeline

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3-F7931E?style=flat-square&logo=scikit-learn)
![Accuracy](https://img.shields.io/badge/Accuracy-~97%25-brightgreen?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-Breast%20Cancer%20Wisconsin-pink?style=flat-square)
![Module](https://img.shields.io/badge/Module-Data%20Science%20for%20Applied%20AI-purple?style=flat-square)

> **University of Bradford** — Data Science for Applied AI | Sep 2024 – Jan 2025

A machine learning pipeline for classifying breast tumours as **benign or malignant** using the UCI Breast Cancer Wisconsin dataset — achieving **~97% classification accuracy** with a Random Forest model.

---

## 🎯 Objective

Early detection of breast cancer dramatically improves patient outcomes. This project explores how machine learning can assist clinical diagnosis by automatically classifying tumours based on biopsy features — reducing dependency on manual interpretation and enabling faster, more consistent diagnoses.

---

## 📊 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 94.7% | 94.2% | 93.8% | 94.0% |
| Decision Tree | 92.1% | 91.5% | 91.9% | 91.7% |
| **Random Forest** | **~97%** | **96.8%** | **96.5%** | **96.6%** |
| SVM | 96.5% | 96.1% | 96.3% | 96.2% |

✅ **Random Forest** selected as the final model based on accuracy, robustness, and interpretability.

---

## 🗂️ Dataset

- **Source**: [UCI Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic))
- **Samples**: 569 instances
- **Features**: 30 numeric features (radius, texture, perimeter, area, smoothness, etc.)
- **Classes**: Malignant (212) / Benign (357)

---

## 🔬 Methodology

### 1. Data Preprocessing
- Handled missing values and removed irrelevant ID columns
- Applied **StandardScaler** normalisation for distance-based models
- Encoded target labels (M=1, B=0)

### 2. Feature Selection
- Used **feature importance scores** from Random Forest to identify top predictors
- Top features: `worst concave points`, `worst perimeter`, `mean concave points`

### 3. Model Training & Evaluation
- **Train/Test Split**: 80/20 stratified split
- **Cross-Validation**: 5-fold CV to prevent overfitting
- Metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix

### 4. Visualisations
- Correlation heatmap
- Feature importance bar chart
- ROC curve comparison across models
- Confusion matrix for final model

---

## 🛠️ Tech Stack

| Tool | Usage |
|------|-------|
| Python 3.10+ | Core language |
| Scikit-Learn | ML models, preprocessing, evaluation |
| Pandas / NumPy | Data manipulation |
| Matplotlib / Seaborn | Visualisation |
| Google Colab | Development environment |

---

## 📁 Repository Structure

```
breast-cancer-classification/
├── notebooks/
│   └── breast_cancer_classification.ipynb  # Full pipeline notebook
├── data/
│   └── breast_cancer_wisconsin.csv         # Dataset
├── outputs/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── feature_importance.png
├── report/
│   └── BREAST_CANCER_REPORT.pdf
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/ayushacharya/breast-cancer-classification
cd breast-cancer-classification
pip install -r requirements.txt
jupyter notebook notebooks/breast_cancer_classification.ipynb
```

Or open directly in **Google Colab**:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)

---

## 🔮 Future Improvements

- [ ] Integrate XGBoost and deep learning models for comparison
- [ ] Build an interactive prediction web app (Streamlit/Gradio)
- [ ] Add SHAP explainability for clinical interpretability
- [ ] Explore transfer learning on medical imaging datasets

---

## 📬 Contact

**Ayush Acharya** | ayush15acharya@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/ayushacharya-96ab09243) | 🌐 [Portfolio](https://gamma.app/docs/Ayush-Acharyauy2x9ksx9a2o771)
