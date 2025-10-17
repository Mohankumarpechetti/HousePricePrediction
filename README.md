# House Price Prediction

Predicting house prices using machine learning techniques on the Kaggle House Prices dataset.

## Dataset
- Source: [Kaggle House Prices](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
- Features: 79 features including house size, quality, year built, garage, basement, and neighborhood.

## Project Overview
1. **EDA & Data Cleaning**: Explored data distribution, missing values, and correlation.
2. **Feature Engineering**: Log-transformed SalePrice, handled missing values, encoded categorical features, created new features like TotalSF and HouseAge.
3. **Modeling & Evaluation**:
   - Models: Linear, Ridge, Lasso, Random Forest
   - Hyperparameter Tuning using GridSearchCV
   - Metrics: MAE, MSE, RMSE, R² Score
4. **Feature Importance**: Identified top features driving house prices.
5. **Residual Analysis**: Checked prediction errors and model bias.

## Top Features
- OverallQual, GrLivArea, TotalBsmtSF, GarageCars, YearBuilt, etc.
![Feature Importance](images/feature_importance.png)

## Model Performance (Tuned)
| Model               | MAE     | MSE      | RMSE    | R2 Score |
|---------------------|--------|---------|--------|----------|
| Ridge Regression    | 0.11   | 0.019   | 0.138  | 0.92     |
| Lasso Regression    | 0.12   | 0.020   | 0.142  | 0.91     |
| Random Forest       | 0.12   | 0.022   | 0.146  | 0.90     |

## Residual Analysis
![Residuals](images/residuals.png)

## Installation
```bash
git clone <your_repo_url>
cd HousePricePrediction
pip install -r requirements.txt
