# 🎓 Student Exam Score Prediction

## 📌 Project Overview

This project focuses on predicting students' exam scores using Machine Learning techniques.

The dataset contains academic, behavioral, and environmental factors that may influence student performance. The goal is to identify the most important factors affecting exam results and build predictive models capable of estimating student exam scores.

---

## 📊 Dataset

The dataset contains information about students, including:

- 📚 Study Hours
- 📅 Attendance Percentage
- 😴 Sleep Duration
- 🌐 Internet Access
- 📝 Study Method
- 🏫 Facility Rating
- 📖 Exam Difficulty
- 👨‍🎓 Course
- 👤 Gender

### 🎯 Target Variable

- `exam_score`

---

## 🔍 Exploratory Data Analysis (EDA)

Before building the models, the dataset was explored to understand its characteristics and identify relationships between variables.

### Analysis Included

- 📈 Histograms
- 🔥 Correlation Heatmaps
- 📊 Pair Plots
- 📋 Count Plots

### Purpose

- Understand feature distributions
- Detect potential patterns
- Identify relationships with exam scores
- Support feature selection

---

## 🧹 Data Preprocessing

Several preprocessing steps were performed to prepare the dataset for machine learning.

### Steps

- Checking missing values
- Detecting duplicate records
- Inspecting data structure
- Cleaning and preparing features

### Result

✅ Clean and structured dataset

✅ Ready for model training

---

## ⚙️ Feature Engineering

Categorical variables were transformed into numerical values using:

```python
pd.get_dummies()
```

The data was then divided into:

- Features (`X`)
- Target (`y`)

---

## 🤖 Machine Learning Models

The dataset was split into:

- 🟢 80% Training Data
- 🔵 20% Testing Data

Three regression models were trained and evaluated.

### 1️⃣ Linear Regression

A baseline model used to estimate the relationship between input variables and exam scores.

### 2️⃣ Decision Tree Regressor

A tree-based model capable of learning nonlinear relationships between features and the target variable.

### 3️⃣ Random Forest Regressor

An ensemble learning model that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## 📏 Evaluation Metrics

The models were evaluated using:

- Mean Squared Error (**MSE**)
- R² Score (**R²**)

These metrics measure how accurately the models predict student exam scores.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 📂 Project Structure

```text
.
├── Projectfile2.ipynb
├── Exam_Score_Prediction.csv
└── README.md
```

---

## 👥 Team Members

| Name | 
|--------|------------|
| Omar Mohammed Sahari |
| Abdulelah Ali Alamri | 
| Talal Khalid Alshehri |
| Abdulaziz Alzughaibi | 

---

## 🎯 Conclusion

This project demonstrates how machine learning can be applied to educational data in order to predict student exam performance.

By comparing multiple regression algorithms, the project provides insights into the factors that influence academic achievement and highlights the effectiveness of machine learning models in educational analytics.
