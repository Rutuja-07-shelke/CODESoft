# Task 1: Titanic Survival Prediction

## 📌 Project Overview
The goal of this task is to predict whether a passenger survived the Titanic disaster or not.  
This is a beginner-friendly classification problem widely used in machine learning practice.

## 📊 Dataset
The dataset contains details of Titanic passengers such as:

PassengerId: ID of passenger
Pclass: Ticket class (1st, 2nd, 3rd)
Name: Name of passenger
Sex: Gender (male/female)
Age: Age in years
SibSp: Number of siblings/spouses aboard
Parch: Number of parents/children aboard
Fare: Ticket fare
Cabin: Cabin number (many missing values)
Embarked: Port of Embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)
Survived: (Target Variable) 0 = No, 1 = Yes

**Target Variable:** `Survived`

## 🛠️ Approach
1. Load and explore the dataset.
2. Handle missing values (Age, Cabin, etc.).
3. Encode categorical features (Sex, Embarked).
4. Build models such as Logistic Regression, Random Forest, etc.
5. Evaluate using Accuracy, Precision, Recall, and F1-score.

## 🎯 Objective
To build a model that can accurately classify passengers as **survived** or **not survived**.
