# Diamond Price Prediction

## Project Overview

This project focuses on predicting diamond prices using Machine Learning techniques.

The goal is to build an accurate regression model that estimates diamond prices based on different features such as carat, cut, color, clarity, depth, table, and physical dimensions.

The project covers the complete Data Science workflow, starting with Exploratory Data Analysis (EDA) and data preprocessing, followed by feature engineering, model training, evaluation, and final predictions.

## Project Objectives

- Explore and understand the diamond dataset.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Clean and preprocess the data.
- Handle missing and invalid values.
- Apply One-Hot Encoding to categorical features.
- Train and compare Machine Learning models.
- Optimize model performance.
- Generate predictions for unseen data.

## Dataset Features

| Feature | Description                |
| ------- | -------------------------- |
| carat   | Diamond weight             |
| cut     | Diamond cutting quality    |
| color   | Diamond color grade        |
| clarity | Diamond clarity grade      |
| depth   | Total depth percentage     |
| table   | Width of the diamond's top |
| x       | Length in mm               |
| y       | Width in mm                |
| z       | Depth in mm                |
| price   | Diamond price (Target)     |

## Exploratory Data Analysis (EDA)

Performed several analysis and visualization techniques:

- Statistical analysis using Pandas.
- Distribution analysis of categorical features.
- Feature relationships with diamond prices.
- Scatter plots and bar plots.
- Correlation analysis.
- Correlation heatmap.
- Identifying outliers and invalid values.

## Data Preprocessing

The preprocessing stage included:

- Checking dataset information and data types.
- Handling zero values in physical dimensions.
- Handling missing values.
- Investigating abnormal measurements.
- Replacing invalid values with appropriate statistical values.
- Encoding categorical features using One-Hot Encoding.

## Machine Learning Models

Two regression models were trained and evaluated:

1. Linear Regression
2. XGBoost Regressor

### XGBoost Hyperparameters

```python
XGBRegressor(
    subsample=0.8,
    n_estimators=500,
    max_depth=8,
    learning_rate=0.03,
    colsample_bytree=0.8
)
```

## Model Evaluation

The models were evaluated using three regression metrics:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

### Results

| Metric   | Linear Regression | XGBoost |
| -------- | ----------------: | ------: |
| RMSE     |           1120.34 |  535.18 |
| MAE      |            740.58 |  270.11 |
| R² Score |            0.9229 |  0.9824 |

### Best Model: XGBoost Regressor

XGBoost achieved the best performance:

- R² Score: 98.24%
- RMSE: 535.18
- MAE: 270.11

These results demonstrate that XGBoost significantly outperformed Linear Regression on the validation dataset.

## Final Prediction

After evaluating the models, XGBoost was trained on the complete training dataset and used to predict prices for the unseen test dataset.

The final predictions were organized into a CSV file containing:

- `id`
- `price`

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## What I Learned

Through this project, I gained practical experience in:

- Data Cleaning and Preprocessing.
- Exploratory Data Analysis.
- Data Visualization.
- Feature Engineering.
- Regression Algorithms.
- Model Evaluation and Comparison.
- Working with XGBoost.
- Making Predictions on Unseen Data.

## Author

**Essam Waleed**

Aspiring Data Scientist | Data Analyst | Machine Learning Enthusiast

