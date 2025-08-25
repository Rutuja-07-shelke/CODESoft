# CODSOFT Machine Learning Projects

This repository contains 4 machine learning projects as part of the **CODSOFT internship tasks**.

---

## 📌 Tasks Overview

### ✅ Task 1: Titanic Survival Prediction
- Predict survival of Titanic passengers using classification models.
- Features: Age, Gender, Ticket Class, Fare, Cabin.
- Models: Logistic Regression, Decision Tree, Random Forest.
- [Dataset Link ](C:\Users\Rutuja\Documents\Titanic-Dataset.csv)

---

### ✅ Task 2: Movie Rating Prediction
- Predict movie ratings based on Genre, Director, and Actors.
- Models: Linear Regression, Random Forest Regression.
- [Dataset Link](C:\Users\Rutuja\Documents\Movie Rating.csv)

---

### ✅ Task 3: Iris Flower Classification
- Classify Iris flowers into Setosa, Versicolor, Virginica.
- Features: Sepal length/width, Petal length/width.
- Models: Logistic Regression, KNN, SVM.
- [Dataset Link](C:\Users\Rutuja\Downloads\IRIS.csv.xlsx)

---

### ✅ Task 4: Sales Prediction / Credit Card Fraud Detection
- **Option A:** Predict future product sales.
- **Option B:** Detect fraudulent transactions.
- Models: Regression or Classification (Logistic Regression, Random Forest, SMOTE).
- [Dataset Link](C:\Users\Rutuja\Downloads\advertising.csv)

---

## ⚙️ Installation

Install dependencies:

```bash
pip install -r requirements.txt


## 📂 Project Structure

CODSOFT/
├── Task1_Titanic_Survival/
│   ├── Titanic.ipynb
│   ├── README.md
│   └── dataset.csv
├── Task2_Movie_Rating/
│   ├── MovieRating.ipynb
│   ├── README.md
│   └── dataset.csv
├── Task3_Iris_Classification/
│   ├── Iris.ipynb
│   ├── README.md
│   └── dataset.csv
├── Task4_Sales_Fraud/
│   ├── SalesFraud.ipynb
│   ├── README.md
│   └── dataset.csv
└── README.md   (main)


   ## 📊 Results
- **Titanic Survival:** Random Forest achieved 83% accuracy.
- **Movie Rating Prediction:** Random Forest RMSE = 0.65, R² = 0.81.
- **Iris Classification:** SVM achieved 97% accuracy.
- **Sales Prediction:** Linear Regression R² = 0.88.

## 🚀 Future Improvements
- Hyperparameter tuning with GridSearchCV
- Deployment using Flask/Streamlit
- Model interpretability with SHAP/Feature importance
- Larger datasets for better generalization


