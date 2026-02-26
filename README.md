🏠 California Housing Price Prediction
📌 Project Overview

This project uses the California Housing dataset from sklearn.datasets.fetch_california_housing to build and evaluate a Linear Regression model for predicting median house values in California districts.

The goal is to:

Perform Exploratory Data Analysis (EDA)

Visualize relationships between features and house prices

Train a Linear Regression model

Evaluate model performance using regression metrics

Interpret feature importance

🎯 Target Variable:
MedHouseVal – Median house value (in $100,000s)

📈 Exploratory Data Analysis (EDA)

The following visualizations were created:

Scatter plots (Feature vs Target)

Histograms (Distribution analysis)

Boxplots (Outlier detection)

Correlation heatmap

Residual analysis

Key findings:

Median income (MedInc) has the strongest positive correlation with house value.

Some features show outliers (Population, AveOccup).

Geographic location influences price.

🤖 Model Used

Linear Regression (sklearn.linear_model.LinearRegression)

📏 Model Evaluation

The model was evaluated using:

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

Mean Absolute Error (MAE)

R² Score

Example output: