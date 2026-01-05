# Machine Learning From Scratch

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

> **Core Philosophy:** Avoid treating libraries as black boxes.

This repository contains implementations of core machine learning concepts and algorithms written **from scratch** using Python. The purpose of this project is to build a strong understanding of how machine learning works internally, starting from data understanding and feature engineering, moving through optimization, model training, and evaluation.

This repository is maintained as a structured learning log and a long-term reference.

## 🎯 Goals

- **First Principles:** Understand machine learning algorithms from the ground up.
- **Math to Code:** Connect mathematical intuition directly with Python implementation.
- **Clean Code:** Write clear, readable, and documented code.
- **Deep Dive:** Move beyond `model.fit()` to understand the underlying mechanics.

## 🛠️ Tech Stack

- **Core Logic:** Python, NumPy
- **Data Handling:** Pandas
- **Visualization:** Matplotlib
- **Environment:** Google Colab / Jupyter Notebooks
- **Benchmarking/Data:** scikit-learn *(Used for dataset loading and verifying results against standard implementations)*

## 📂 Repository Structure

The project is organized by topic. Each algorithm folder typically includes a README explaining the intuition/mathematics, the Python implementation, and notebooks for experiments.

```text
├── 00_foundations/             # Data understanding and exploratory analysis
├── 01_feature_engineering/     # Scaling, encoding, imputation, transformations
├── 02_dimensionality_reduction/# PCA and related techniques
├── 03_regression/              # Linear, polynomial, and regularized regression
├── 04_classification/          # Classification algorithms and metrics
├── 05_tree_based_models/       # Decision trees and random forests
├── 06_ensemble_learning/       # Bagging, boosting, stacking, and voting
├── 07_unsupervised_learning/   # Clustering algorithms
├── 08_advanced_models/         # XGBoost and advanced ensembles
├── datasets/                   # Small datasets used for experiments
```

## 📚 Module Details

| Module | Description |
| --- | --- |
| **00_foundations** | Basics of data handling and exploratory data analysis (EDA). |
| **01_feature_engineering** | Techniques for normalization, standardization, categorical encoding, and handling missing values. |
| **02_dimensionality_reduction** | Reducing feature space using Principal Component Analysis (PCA) and SVD. |
| **03_regression** | Implementation of Linear Regression (OLS), Polynomial features, Ridge (L2), and Lasso (L1). |
| **04_classification** | Logistic Regression, KNN, SVM, and performance metrics (Precision, Recall, ROC-AUC). |
| **05_tree_based_models** | ID3/CART algorithms for Decision Trees and building Random Forests from scratch. |
| **06_ensemble_learning** | Implementing Bagging, Boosting (AdaBoost), Stacking, and Voting classifiers. |
| **07_unsupervised_learning** | K-Means clustering, Hierarchical clustering, and Gaussian Mixture Models. |
| **08_advanced_models** | Gradient Boosting Machines (GBM) and XGBoost implementations. |

## 🚀 Getting Started

1. **Clone the repository:**

git clone [https://github.com/DeshwalX/ml-from-scratch.git](https://github.com/DeshwalX/ml-from-scratch.git)


2. **Install dependencies:**

pip install numpy pandas matplotlib scikit-learn


3. **Run the experiments:**

Navigate to a module and run the notebook or script to see the algorithm in action.

## 🤝 Contribution

Contributions are welcome! If you find a bug in the math implementation or want to optimize the NumPy vectorization, feel free to open a Pull Request.

---

*Created by Abhijeet Deshwal*

```

```
