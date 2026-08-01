# 🧠 Machine Learning Classification Models

## 📌 Project Overview

This project demonstrates the implementation and comparison of multiple Machine Learning Classification algorithms on a real-world dataset. The objective is to preprocess the data, train different classification models, evaluate their performance, and identify the best-performing model.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess the dataset
- Handle missing values
- Encode categorical features
- Scale numerical features
- Train multiple classification algorithms
- Evaluate model performance using various metrics
- Compare model accuracies

---

## 📂 Dataset

**Dataset Name:** Framingham Heart Disease Dataset

**Description:**
The dataset contains patient health information used to predict the likelihood of developing coronary heart disease (CHD).

### Features

- Gender
- Age
- Education
- Current Smoker
- Cigarettes Per Day
- Blood Pressure Medication
- Stroke
- Hypertension
- Diabetes
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- BMI
- Heart Rate
- Glucose Level

**Target Variable**

- TenYearCHD
  - 0 → No Heart Disease
  - 1 → Heart Disease

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset overview
- Shape of dataset
- Data types
- Missing value analysis
- Statistical summary
- Correlation matrix
- Class distribution
- Histograms
- Boxplots
- Pair plots
- Heatmap

---

## ⚙️ Data Preprocessing

The following preprocessing steps were applied:

- Missing value handling
- Duplicate removal
- Feature selection
- Label Encoding
- Feature Scaling
- Train-Test Split

---

# 🤖 Classification Models Implemented

## 1. Logistic Regression

Used as a baseline binary classification model.

### Advantages

- Simple
- Fast
- Interpretable

---

## 2. K-Nearest Neighbors (KNN)

Predicts class based on nearest neighboring samples.

### Advantages

- Easy to understand
- No training phase

---

## 3. Decision Tree Classifier

Builds a tree structure using decision rules.

### Advantages

- Easy visualization
- Handles non-linear data

---

## 4. Random Forest Classifier

Ensemble of multiple Decision Trees.

### Advantages

- High accuracy
- Reduces overfitting

---

## 5. Support Vector Machine (SVM)

Finds the optimal hyperplane separating classes.

### Advantages

- Effective for high-dimensional datasets
- Works well with small datasets

---

## 6. Naive Bayes

Probabilistic classifier based on Bayes' Theorem.

### Advantages

- Very fast
- Performs well on many datasets

---

## 7. Gradient Boosting Classifier

Boosting algorithm that improves weak learners sequentially.

### Advantages

- High predictive performance
- Handles complex datasets

---

## 8. AdaBoost Classifier

Boosting algorithm that combines multiple weak learners.

---

## 9. XGBoost (Optional)

Advanced gradient boosting algorithm with excellent performance.

---

# 📈 Model Evaluation Metrics

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

---

## 📊 Workflow

Dataset

↓

EDA

↓

Data Cleaning

↓

Feature Engineering

↓

Feature Scaling

↓

Train-Test Split

↓

Model Training

↓

Prediction

↓

Evaluation

↓

Model Comparison

---

## 📁 Project Structure

```
Machine-Learning-Classification/
│
├── dataset/
│   └── framingham.csv
│
├── notebooks/
│   └── Classification_Models.ipynb
│
├── models/
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Machine-Learning-Classification.git
```

Move into the project

```bash
cd Machine-Learning-Classification
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

---

## 📦 Required Libraries

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 📌 Results

Different classification algorithms were compared based on evaluation metrics.

The best-performing model achieved the highest accuracy while maintaining good precision, recall, and F
```
