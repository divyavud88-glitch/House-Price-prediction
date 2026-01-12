# House Price Prediction Model 🏠📈

A Machine Learning regression project to predict house prices based on features like square footage, number of bedrooms/bathrooms, year built, lot size, garage size, and neighborhood quality. 

**GitHub Repository**: https://github.com/divyavud88-glitch/House-Price-prediction

## 📊 Dataset
- **Source**: Synthetic house price regression dataset (from Kaggle / public source)
- **Size**: 1000 rows
- **Features** (all numeric - no encoding needed):
  - `Square_Footage`
  - `Num_Bedrooms`
  - `Num_Bathrooms`
  - `Year_Built`
  - `Lot_Size`
  - `Garage_Size`
  - `Neighborhood_Quality`
- **Target**: `House_Price` (continuous value in USD)

The dataset is clean with no missing values or categorical columns.

## 🎯 Project Overview
This project demonstrates an end-to-end ML workflow:
1. Data loading and exploration (EDA)
2. Correlation analysis and visualizations
3. Feature selection (all features used due to strong correlations)
4. Model training and comparison:
   - Linear Regression (baseline)
   - Random Forest Regressor (advanced model)
5. Evaluation using R², MAE, and RMSE

**Key Results** 
- Linear Regression: R² ≈ 0.9984
- Random Forest: R² ≈ 0.9940 (excellent fit on this clean dataset)

## 🛠 Tech Stack
- Python
- Pandas (data manipulation)
- Matplotlib (visualizations)
- Scikit-learn (modeling & evaluation)

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/House-Price-prediction.git
   cd House-Price-prediction
