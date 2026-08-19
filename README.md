# 🧠 AI/ML Quick-Reference Notebook — A Beginner-Friendly Machine Learning Learning Path

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg" alt="PRs Welcome">
</p>

## 📖 Project Overview

This repository is a **structured, module-by-module Machine Learning notebook collection**, built to serve as a personal knowledge base and a **quick-revision guide** for anyone learning ML from the ground up.

Instead of scattered notes, the repository is organized into **numbered modules**, each focused on one concept — starting from **Exploratory Data Analysis (EDA)** and **Feature Engineering**, and progressing through **Regression, Classification, and Clustering algorithms**. Every module contains a hands-on Jupyter Notebook (and, for several topics, supporting slides or PDFs) that implements the concept on real or well-known datasets such as the **Titanic dataset**, **Iris**, **Wine**, and **Breast Cancer** datasets.

**Why this repository exists:**
- To keep ML concepts, code, and notes organized in one place instead of spread across random files.
- To provide a **fast revision resource** before exams, interviews, or projects.
- To help beginners see the *full pipeline* — from raw data to a trained model — rather than isolated algorithm snippets.

**How to use it as a learning resource:**
Simply open the modules in numeric order. Each notebook is self-contained, so you can also jump directly to the algorithm you want to revise (e.g., go straight to `Module 18` for Decision Trees).

---

## ✨ Features

- 📚 Modules organized in a clear **learning sequence** (EDA → Feature Engineering → Regression → Classification → Clustering)
- 🧪 Hands-on **Jupyter Notebooks** with real, runnable code
- 🎯 Implementations using **real-world datasets** (Titanic, Iris, Wine, Breast Cancer, student performance data)
- 🛠️ Covers the **full ML workflow**: cleaning, encoding, scaling, pipelines, model training, and evaluation
- 📝 Includes supporting **slides (PPTX) and PDFs** for several topics
- 🔍 At least one algorithm implemented **from scratch** (Logistic Regression) alongside its **Scikit-Learn** version — great for understanding the math behind the model
- 🌱 Beginner-friendly structure suitable for university coursework and self-study

---

## 🤖 Algorithms Included

### Regression Algorithms
- Simple Linear Regression
- Multiple Linear Regression
- SGD (Stochastic Gradient Descent) Regressor

### Classification Algorithms
- Logistic Regression (implemented **from scratch** + with Scikit-Learn)
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier (Ensemble Method)
- Support Vector Machine / Support Vector Classifier (SVC)

### Clustering Algorithms (Unsupervised Learning)
- K-Means Clustering (with an interactive visualizer)
- DBSCAN (Density-Based Spatial Clustering)

### Ensemble Methods
- Random Forest

### Supporting Topics (Data Preprocessing / Feature Engineering)
- Exploratory Data Analysis (EDA)
- Handling missing values (`SimpleImputer`)
- Outlier detection & handling (including Winsorization)
- Categorical encoding (Label, Ordinal, One-Hot)
- Feature scaling (`StandardScaler`, `MinMaxScaler`, `RobustScaler`)
- `ColumnTransformer` & `Pipeline`-based end-to-end ML workflows

---

## 📊 Algorithm Summary Table

| Algorithm | Category | Use Case | Advantages |
|---|---|---|---|
| **Simple / Multiple Linear Regression** | Regression | Predicting a continuous value from one or more input features | Easy to interpret, fast to train, good baseline model |
| **SGD Regressor** | Regression | Large-scale/linear regression trained via gradient descent | Memory-efficient, scales well to large datasets |
| **Logistic Regression** | Classification | Binary classification (e.g., survived vs. not survived) | Simple, interpretable, outputs probabilities |
| **K-Nearest Neighbors (KNN)** | Classification | Classifying data points based on nearby neighbors | Simple, no training phase, works well on small datasets |
| **Decision Tree** | Classification | Rule-based classification with clear decision paths | Easy to visualize and interpret, handles non-linear data |
| **Random Forest** | Ensemble / Classification | Robust classification using multiple decision trees | Reduces overfitting, high accuracy, handles feature importance |
| **Support Vector Machine (SVC)** | Classification | Classification with clear margin separation between classes | Effective in high-dimensional spaces, robust to overfitting |
| **K-Means Clustering** | Clustering / Unsupervised | Grouping unlabeled data into K clusters | Simple, fast, scales well to large datasets |
| **DBSCAN** | Clustering / Unsupervised | Density-based clustering, detecting outliers/noise | No need to predefine number of clusters, finds arbitrary shapes |

### 🧹 Preprocessing & Feature Engineering Techniques Summary

| Technique | Category | Use Case | Advantages |
|---|---|---|---|
| **Exploratory Data Analysis (EDA)** | Data Analysis | Understanding data distribution, missing values, and relationships before modeling | Reveals patterns, guides feature engineering, catches data quality issues early |
| **Automated EDA (ydata-profiling)** | Data Analysis | Generating a full statistical report of a dataset in seconds | Saves time, gives a complete overview in one command |
| **Missing Value Imputation (`SimpleImputer`)** | Feature Engineering | Filling missing values (mean, median, mode, constant) | Prevents data loss, keeps the full dataset usable for modeling |
| **Outlier Handling & Winsorization** | Feature Engineering | Detecting and capping/removing extreme values | Improves model stability, reduces the impact of extreme values |
| **Encoding (Label / Ordinal / One-Hot)** | Feature Engineering | Converting categorical data into numeric form | Makes categorical features usable by ML algorithms |
| **Feature Scaling (Standard / MinMax / Robust)** | Feature Engineering | Normalizing feature ranges before training | Speeds up convergence, required for distance-based & gradient-based models |
| **ColumnTransformer & Pipeline** | Feature Engineering / Workflow | Combining preprocessing + modeling into a single reusable object | Prevents data leakage, makes workflow clean, reusable, and production-ready |

---

## 🗂️ Repository Structure

```text
AI-ML-/
├── Module 01/                      # Exploratory Data Analysis (EDA) - Part 1
│   ├── EDA_P_1_.ipynb
│   └── titanic_data_updated.csv
├── Module 02/                      # Exploratory Data Analysis (EDA) - Part 2 (ydata-profiling)
│   ├── EDA_P_2.ipynb
│   └── titanic_data_updated.csv
├── Module 03/                      # Feature Engineering - Train/Test Split & Missing Values
│   ├── FE_1(_Starter,_Train_Test_and_Handling_Missing_Values)_.ipynb
│   └── titanic_data_updated.csv
├── Module 05/                      # Slides only
│   └── Module Slides.pptx
├── Module 06/                      # Feature Engineering - Outlier Handling & Winsorization
│   ├── Feature_Engineering_Outlier_Handling_.ipynb
│   ├── Outlier Detection & Handling.pptx
│   ├── Winsorization_Technique.ipynb
│   ├── marks_dataset.csv
│   └── titanic_data_updated.csv
├── Module 07/                      # Feature Engineering - Encoding Techniques
│   ├── Encoding(different section).ipynb
│   └── titanic_data_updated.csv
├── Module 08/                      # Feature Engineering - Scaling & ColumnTransformer
│   ├── Feature_Engineering.ipynb
│   ├── Robust_Scaler.ipynb
│   └── Titanic_Feature_Engineering_via columntransformer.ipynb
├── Module 09/                      # Intro to AI/ML - History, Pipeline, Slides & Reading
│   ├── Notebook/
│   │   └── Simple_Linear_Regression_first_part.ipynb
│   ├── Paper on Dartmouth AI Summer Project.pdf
│   ├── Slides/
│   │   ├── The Beginning of Artificial Intelligence.pptx
│   │   ├── The ML PipeLine.pptx
│   │   └── Types of ML .pptx
│   └── Suggested Podcast and Documentary.docx
├── Module 10/                      # Simple Linear Regression
│   ├── Important Links.docx
│   └── Simple_Linear_Regression.ipynb
├── Module 11/                      # Multiple Linear Regression + SGD Regressor
│   └── Multiple_Linear_Regression.ipynb
├── Module 12/                      # End-to-End ML Pipeline (Regression)
│   ├── ML_Pipeline.ipynb
│   └── bangladesh_student_performance_updated.csv
├── Module 14/                      # Logistic Regression from Scratch
│   └── Logistic_Regression_from_Scratch.ipynb
├── Module 15/                      # Logistic Regression with Scikit-Learn + EDA/FE recap
│   ├── EDA_P_1_.ipynb
│   ├── EDA_P_2.ipynb
│   ├── Logistic_Regression_with_Scikit_Learn.ipynb
│   ├── Titanic_Feature_Engineering_Completed.ipynb
│   └── titanic_data_updated.csv
├── Module 16/                      # K-Nearest Neighbors (KNN)
│   └── KNN.ipynb
├── Module 18/                      # Decision Tree
│   ├── Decision Tree.pdf
│   └── Decision_Tree.ipynb
├── Module 19/                      # Random Forest
│   ├── Random Forest.pdf
│   └── Random_Forest.ipynb
├── Module 20/                      # Support Vector Machine (SVC)
│   ├── Support Vector Machine.pdf
│   ├── Support Vector Regressor.docx
│   └── Support_vector_Classifier_with_Scikit_Learn.ipynb
├── Module 21/                      # K-Means Clustering
│   ├── K Means Clustering.pdf
│   ├── K_Means_Clustering_using_Scikit_Learn (1).ipynb
│   └── K_Means_Visualizer.ipynb
├── Module 22/                      # DBSCAN Clustering
│   ├── DBSCAN.pdf
│   └── DBSCAN_using_Scikit_Learn.ipynb
└── README.md
```

> 📌 Note: Module numbers 04, 13, and 17 are intentionally skipped in the original repository (reserved for future/removed content).

---

## ⚙️ Installation

Follow these steps to set up the project locally:

**1. Clone the repository**
```bash
git clone https://github.com/akibaronno/AI-ML-.git
cd AI-ML-
```

**2. (Optional but recommended) Create a virtual environment**
```bash
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate
```

**3. Install the required dependencies**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter ydata-profiling ipywidgets
```

---

## ▶️ Usage

**1. Launch Jupyter Notebook**
```bash
jupyter notebook
```

**2. Open any module folder and run the notebook**
```bash
# Example: revise K-Nearest Neighbors
cd "Module 16"
jupyter notebook KNN.ipynb
```

**3. Run all cells**
Use `Run All` from the Jupyter toolbar, or run cells sequentially with `Shift + Enter`, to reproduce the full workflow — from data loading to model evaluation.

---

## 📝 Quick Notes

### 🔎 Exploratory Data Analysis — EDA *(Modules 01, 02, 15)*
- **What it does:** Examines a dataset's structure, distributions, missing values, and relationships between features using statistics and visualizations (histograms, boxplots, heatmaps, and automated reports via `ydata-profiling`).
- **When to use:** Always — as the very first step before any cleaning or modeling.
- **Advantages:** Uncovers data quality issues, outliers, and correlations early; guides which preprocessing/feature-engineering steps are actually needed.
- **Limitations:** Purely descriptive — it doesn't fix problems by itself, and heavy datasets can make automated profiling slow.

### 🧩 Handling Missing Values *(Modules 03, 06, 08, 15)*
- **What it does:** Fills in missing entries using strategies like mean, median, mode, or a constant value (`SimpleImputer`).
- **When to use:** Whenever a dataset has `NaN`/blank values that would otherwise break model training.
- **Advantages:** Keeps rows/columns usable instead of dropping data; simple to apply via Scikit-learn.
- **Limitations:** Can introduce bias if the missingness isn't random; wrong strategy choice can distort the data.

### 📦 Outlier Detection & Handling (incl. Winsorization) *(Module 06)*
- **What it does:** Identifies extreme values (via IQR, z-score, boxplots) and treats them by capping (Winsorization), transforming, or removing them.
- **When to use:** When extreme values are skewing statistics or hurting model performance (especially for linear/distance-based models).
- **Advantages:** Makes models more robust and stable; improves accuracy of statistical summaries.
- **Limitations:** Aggressive outlier removal can delete genuinely important/rare cases.

### 🏷️ Categorical Encoding (Label, Ordinal, One-Hot) *(Module 07, 08, 15)*
- **What it does:** Converts categorical/text columns into numeric form so ML algorithms can process them.
- **When to use:** Any time a feature is categorical — e.g., `Sex`, `Embarked` in the Titanic dataset.
- **Advantages:** Unlocks the use of categorical data in almost every ML algorithm; simple, well-supported in Scikit-learn.
- **Limitations:** One-Hot Encoding can massively increase dimensionality with high-cardinality features; Label Encoding can wrongly imply order.

### 📏 Feature Scaling (Standard / MinMax / Robust Scaler) *(Module 08)*
- **What it does:** Rescales numeric features to a common range or distribution (`StandardScaler`, `MinMaxScaler`, `RobustScaler`).
- **When to use:** Before training distance-based (KNN, K-Means, SVM) or gradient-based (SGD, Logistic Regression) models.
- **Advantages:** Speeds up convergence, prevents features with large ranges from dominating the model; `RobustScaler` handles outliers well.
- **Limitations:** Must be fit only on training data to avoid data leakage; tree-based models generally don't need it.

### 🔗 ColumnTransformer & Pipeline *(Modules 08, 12, 15, 16, 20)*
- **What it does:** Bundles multiple preprocessing steps (imputing, encoding, scaling) and the final model into a single Scikit-learn object.
- **When to use:** Any real-world ML project where preprocessing and modeling need to be applied consistently to train and test data.
- **Advantages:** Prevents data leakage, keeps code clean and reusable, makes deployment/production use much easier.
- **Limitations:** Slightly more setup effort upfront; debugging intermediate steps takes a bit more care.

### 📈 Simple / Multiple Linear Regression *(Modules 09–12)*
- **What it does:** Fits a straight line (or hyperplane) to model the relationship between input features and a continuous target.
- **When to use:** Predicting numeric outcomes (prices, scores, quantities) with roughly linear relationships.
- **Advantages:** Fast, interpretable, good baseline.
- **Limitations:** Struggles with non-linear relationships and is sensitive to outliers.

### 📈 SGD Regressor *(Module 11–12)*
- **What it does:** Learns a linear model using stochastic gradient descent instead of the closed-form solution.
- **When to use:** Large datasets where computing the full solution is expensive.
- **Advantages:** Scalable, memory-efficient, supports online learning.
- **Limitations:** Sensitive to feature scaling and learning-rate tuning.

### 🎯 Logistic Regression *(Modules 14–15)*
- **What it does:** Predicts the probability of a binary outcome using the sigmoid function.
- **When to use:** Binary classification problems (e.g., survived/not survived).
- **Advantages:** Simple, interpretable, probabilistic output.
- **Limitations:** Assumes a linear decision boundary; struggles with complex patterns.

### 🎯 K-Nearest Neighbors (KNN) *(Module 16)*
- **What it does:** Classifies a point based on the majority class among its "K" closest neighbors.
- **When to use:** Small-to-medium datasets with clear local structure.
- **Advantages:** No training phase, intuitive, works for multi-class problems.
- **Limitations:** Slow on large datasets, sensitive to feature scaling and irrelevant features.

### 🌳 Decision Tree *(Module 18)*
- **What it does:** Splits data into branches based on feature thresholds to reach a decision.
- **When to use:** When interpretability and visual decision paths matter.
- **Advantages:** Easy to understand, handles non-linear data, requires little preprocessing.
- **Limitations:** Prone to overfitting on noisy data.

### 🌲 Random Forest *(Module 19)*
- **What it does:** Builds an ensemble of decision trees and combines their predictions (bagging).
- **When to use:** When you need higher accuracy and robustness than a single tree.
- **Advantages:** Reduces overfitting, handles high-dimensional data well.
- **Limitations:** Less interpretable than a single tree, slower to train and predict.

### 🧮 Support Vector Machine (SVC) *(Module 20)*
- **What it does:** Finds the optimal hyperplane that maximizes the margin between classes.
- **When to use:** Classification tasks with clear margins of separation, including high-dimensional data.
- **Advantages:** Effective in high dimensions, robust to overfitting with proper kernel/regularization.
- **Limitations:** Slower on large datasets, requires careful kernel/parameter tuning.

### 🔵 K-Means Clustering *(Module 21)*
- **What it does:** Groups data into K clusters by minimizing distance to cluster centroids.
- **When to use:** Exploratory grouping of unlabeled data, customer/data segmentation.
- **Advantages:** Simple, fast, scales well.
- **Limitations:** Requires specifying K in advance, struggles with non-spherical clusters.

### 🟣 DBSCAN *(Module 22)*
- **What it does:** Groups points based on density, marking sparse points as noise/outliers.
- **When to use:** Data with irregularly shaped clusters or when outlier detection is needed.
- **Advantages:** No need to predefine cluster count, detects noise/outliers naturally.
- **Limitations:** Sensitive to the `eps` and `min_samples` parameters, struggles with varying-density clusters.

---

## 🛠️ Technologies Used

- **Python** — core programming language
- **Jupyter Notebook** — interactive development and learning environment
- **NumPy** — numerical computing
- **Pandas** — data manipulation and analysis
- **Matplotlib** — data visualization
- **Seaborn** — statistical data visualization
- **Scikit-learn** — machine learning algorithms, preprocessing, pipelines, and metrics
- **ydata-profiling** — automated exploratory data analysis reports
- **ipywidgets** — interactive widgets (used in the K-Means visualizer)

---

## 🎓 Learning Outcomes

After going through this repository, you will be able to:

- Perform end-to-end **Exploratory Data Analysis (EDA)** on real datasets
- Apply core **Feature Engineering** techniques: handling missing values, outliers, encoding, and scaling
- Build **Scikit-Learn Pipelines** combining preprocessing and modeling steps
- Understand and implement **regression algorithms** for continuous predictions
- Understand and implement **classification algorithms**, including one built entirely **from scratch**
- Apply **ensemble methods** like Random Forest to improve model performance
- Understand and implement **clustering algorithms** for unsupervised learning
- Evaluate models using metrics such as accuracy, precision, recall, and R²/MSE
- Build the intuition and coding foundation needed for further ML/AI study or interviews

---

## 🤝 Contributing

Contributions are welcome! If you'd like to add a new algorithm, fix a bug, or improve existing notes:

1. **Fork** this repository
2. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and commit them
   ```bash
   git commit -m "Add: short description of your change"
   ```
4. **Push** to your fork
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request** describing your changes

Please keep notebooks clean, well-commented, and beginner-friendly so they stay useful as quick-reference material.

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share this repository for learning purposes.

```text
MIT License

Copyright (c) 2026 Akib Aronno

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

<p align="center">⭐ If this repository helped you revise ML concepts, consider giving it a star!</p>
