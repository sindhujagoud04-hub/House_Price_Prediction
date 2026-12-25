# 🏠 California House Price Prediction using XGBoost

## 📌 Project Overview

This project predicts median house prices in California using Machine Learning. It uses the **California Housing Dataset** from Scikit-learn and the **XGBoost Regressor** algorithm to train a model and make predictions.

The project explores housing data, analyzes relationships between features, trains a regression model, and evaluates its performance using different metrics.

## 🎯 Objectives

- Understand and analyze the California Housing Dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify correlations between different housing features.
- Train an XGBoost Regression model.
- Predict median house values.
- Evaluate model performance using R² Score and Mean Absolute Error (MAE).

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Google Colab / Jupyter Notebook

## 📂 Dataset Information

**Dataset:** California Housing Dataset

**Source:** `sklearn.datasets.fetch_california_housing()`

- Total records: 20,640
- Input features: 8
- Target variable: Median House Value

### Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average rooms per household |
| AveBedrms | Average bedrooms per household |
| Population | Block group population |
| AveOccup | Average household occupancy |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |
| Price | Target variable (median house value) |

**Note:** The target price is measured in units of $100,000. For
