# Task 2: Movie Rating Prediction

## 📌 Project Overview
The goal of this task is to predict the rating of a movie based on its features such as genre, director, actors, etc.  
This is a regression problem where the target is the **movie rating**.

## 📊 Dataset
The dataset contains:
- Name → Movie title
- Year → Release year
- Duration → Movie runtime (minutes)
- Genre → One or more genres (e.g., "Action, Adventure, Sci-Fi")
- Rating → Target variable (user/critic rating, usually 1–10 or 0–5)
- Votes → Number of votes received
- Director → Director’s name
- Actor 1, Actor 2, Actor 3 → Main actors

**Target Variable:** `Rating`

## 🛠️ Approach
1. Handle missing values in numeric and categorical features.
2. Convert categorical variables into numeric (Label Encoding, One-Hot Encoding).
3. Transform multi-label features like `Genre`.
4. Train models such as Linear Regression, Random Forest Regressor, etc.
5. Evaluate using R² Score, RMSE, and MAE.

## 🎯 Objective
To analyze factors influencing movie ratings and predict ratings of unseen movies accurately.
