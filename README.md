# Student Exam Score Prediction

## Overview

This project aims to predict students' exam scores using Machine Learning techniques. The dataset contains several academic, behavioral, and environmental factors that may influence student performance.

The project includes:

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Training multiple regression models
- Evaluating model performance

---

## Dataset

The dataset used in this project contains information about students, including:

- Gender
- Course
- Attendance Percentage
- Study Hours
- Sleep Duration
- Internet Access
- Study Method
- Facility Rating
- Exam Difficulty

### Target Variable

- `exam_score`

---

## Project Workflow

### 1. Data Preprocessing

- Checked missing values
- Removed duplicates
- Handled categorical features
- Prepared data for modeling

### 2. Exploratory Data Analysis (EDA)

Performed visual and statistical analysis using:

- Histograms
- Count Plots
- Correlation Heatmaps
- Pair Plots

This helped identify patterns and relationships between features and exam scores.

### 3. Feature Engineering

Categorical variables were converted into numerical values using One-Hot Encoding.

### 4. Model Training

The dataset was split into:

- 80% Training Data
- 20% Testing Data

Several machine learning models were trained and compared.

---

## Machine Learning Models

### Linear Regression

A baseline regression model used to estimate exam scores.

### Decision Tree Regressor

A tree-based model capable of capturing nonlinear relationships.

### Random Forest Regressor

An ensemble learning model that combines multiple decision trees to improve prediction accuracy.

---

## Evaluation Metrics

The models were evaluated using:

- Mean Squared Error (MSE)
- R² Score

These metrics measure prediction performance and model accuracy.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```text
.
├── Projectfile.ipynb
├── Exam_Score_Prediction.csv
└── README.md
```

---

## Team Members

| Name |
|--------|
| Omar Mohammed Sahari | 
| Abdulelah Ali Alamri |
| Talal Khalid Alshehri |  
| Abdulaziz Alzughaibi |  

---

## Conclusion

This project demonstrates how machine learning can be used to predict student exam scores based on academic and lifestyle factors. The comparison of multiple regression models provides insights into which techniques perform best for educational data analysis.
