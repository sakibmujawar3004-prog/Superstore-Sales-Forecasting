# Superstore Sales Forecasting using Time Series

## **Project Overview**

This project analyzes and forecasts daily sales data for a superstore using time series techniques. The goal is to uncover trends, seasonality, and patterns in the data, and to build predictive models for future sales. Methods include:

- **Exploratory Data Analysis (EDA)**
- **Statistical tests** (ADF, Shapiro-Wilk)
- **Time series decomposition**
- **SARIMA modeling**
- **Facebook Prophet**
- **XGBoost** with lag features for machine learning-based forecasting

## **Dataset**

The dataset is the [Supermarket Sales](https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales) data: 1,000 invoices from three branches, 1 Jan – 30 Mar 2019 (89 days). It is in `data/supermarket_sales.csv` and is aggregated to total sales per day for forecasting. Key columns:

- **Date**: Transaction date.
- **Total**: Total sales amount (including tax).
- **Additional features**:
  - Branch
  - City
  - Customer type
  - Gender
  - Product line
  - Payment

## **Methodology**

### **Data Preprocessing**:
- Converted **Date** to datetime format.
- Extracted features like **Day**, **Month**, **Year**, and **Weekday**.

### **Exploratory Data Analysis (EDA)**:
- Analyzed **trends**, **seasonality**, and **outliers**.
- Visualized **daily sales** and **rolling averages**.

## **Visualizations**
- **Daily sales trends:**
<img src="https://github.com/user-attachments/assets/85c5e68d-7e8d-4892-b8b6-a9ff4d784d65" width="500">



- **Decomposition plot for Seasonality:**
<img src="https://github.com/user-attachments/assets/b0d034aa-84ad-4118-be37-5cb3b1f11076" width="500">



- **SARIMA forecast plot:** 
<img src="https://github.com/user-attachments/assets/48cc0017-2263-4bc9-9b88-61d3c14842ae" width="500">



**Note:** the interpretation of each graph is written in the notebook.


### **Modeling**:
- **SARIMA**: Fitted using **auto_arima**.
- **Prophet**: Used for its ability to handle **seasonality**.
- **XGBoost**: Trained on daily sales using lag-1, lag-7, 7-day rolling mean/std and calendar features. The test days are forecast recursively (each prediction feeds the next day's lags), so no future values are used.

### **Evaluation**:
- **Metrics**: **MAE**, **RMSE**, **MAPE**.
- Analyzed **residuals** for model adequacy.

## **Results**

### **Key Findings**:
- Daily sales show high variability with **weekly seasonality** (higher sales on Tuesdays and Fridays).
- No significant **outliers** detected.
- Data confirmed **stationary** via **ADF test**.

### **Model Performance**:

All models are scored on the same last 7 days (24–30 Mar 2019), along with a seasonal naive baseline (each day predicted as the same weekday one week earlier).

| Model | MAE | RMSE | MAPE |
|---------|-----|------|------|
| Seasonal naive (baseline) | 1486.08 | 1890.07 | 58.90% |
| SARIMA | 959.09 | 1235.06 | 41.06% |
| XGBoost (lag features) | 1050.52 | 1185.69 | 42.50% |

Prophet was evaluated on a longer 23-day test window (MAE 1248.30, RMSE 1577.61, MAPE 43.31%), so it is not directly comparable to the rows above.

### **Conclusion**:

- **Trends and seasonality:** daily sales are highly variable, with weekly seasonality (higher sales on Tuesdays and Saturdays).
- **Model performance:** SARIMA and XGBoost both beat the naive baseline clearly (about 41–43% MAPE vs 59%) and perform about the same as each other. With only 89 days of history, daily error stays around 40% for every model.
- **Lesson on leakage:** an earlier version reported 1.41% MAPE for XGBoost. That model predicted each invoice's total using `Unit price`, `Quantity`, `Tax 5%`, `cogs` and `gross income`, columns that add up to the target. It was replaced with the leakage-free daily forecast above.
- **Next steps:** more history, external drivers (holidays, promotions) and rolling-origin cross-validation instead of a single 7-day test window.
