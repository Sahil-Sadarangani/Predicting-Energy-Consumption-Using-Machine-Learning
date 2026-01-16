# Energy Consumption Forecasting

## Project Overview
This project focuses on forecasting hourly energy consumption using historical data from a transmission system operator.  
The objective is to demonstrate a **clear, explainable, and time-aware machine learning approach** rather than building an enterprise-level solution.

---

## Problem Statement
Energy demand forecasting is essential for efficient power generation, grid stability, and sustainability planning.  
Given six years of hourly energy consumption data, this project aims to predict future demand using machine learning techniques.

---

## Approach
- Time series–aware data preprocessing
- Handling missing values using time interpolation
- Feature engineering using lag variables and rolling statistics
- Baseline comparison to validate model learning
- Random Forest regression model
- Detailed evaluation and error analysis

---

## Model & Evaluation
- **Model Used**: Random Forest Regressor
- **Evaluation Metrics**:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)

The model effectively captures daily and weekly seasonality patterns in energy consumption.

---

## Key Insights
- Lag-based features dominate importance, highlighting strong temporal dependency
- Higher errors occur during peak demand hours due to increased volatility
- The model performs reliably during stable demand periods

---

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

---

## How to Run
1. Clone the repository
2. Install required dependencies
3. Run the Jupyter Notebook step-by-step

---

## Author
Sahil Sadarangani
