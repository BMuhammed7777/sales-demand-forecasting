# Sales Demand Forecasting

## Project Overview

This project focuses on forecasting short-term retail product sales using time series analysis and machine learning techniques.

The main objective is to identify historical sales patterns, analyze trends and seasonality, engineer meaningful time-based features, and develop predictive models to estimate future product demand.

The project uses historical daily sales data from multiple stores and products to evaluate and compare different forecasting approaches.

## Objectives

- Analyze historical retail sales data.
- Identify trends, weekly patterns, and seasonal variations.
- Perform time series exploratory data analysis (EDA).
- Engineer lag-based, rolling average, and calendar features.
- Develop and evaluate multiple machine learning models.
- Compare machine learning predictions against a Seasonal Naive baseline.
- Identify the best-performing model based on forecasting metrics.

## Dataset

- **Records:** 913,000
- **Stores:** 10
- **Products:** 50
- **Store-product combinations:** 500
- **Time period:** January 2013 – December 2017
- **Frequency:** Daily

The dataset contains four original features:

- `date` – Date of observation.
- `store` – Store identifier.
- `item` – Product identifier.
- `sales` – Number of units sold.

Sales are used as a proxy for demand in this project.

## Methodology

### 1. Exploratory Data Analysis
- Data quality assessment.
- Daily, weekly, and monthly sales analysis.
- Trend and seasonality identification.
- Store and product-level sales comparisons.

### 2. Feature Engineering
- Calendar features.
- Lag features: 7, 14, and 28 days.
- Rolling mean features: 7 and 28 days.
- Store-product time series grouping.

### 3. Model Development

The following approaches were implemented and evaluated:

- Seasonal Naive (Baseline)
- Linear Regression
- Random Forest Regressor
- HistGradientBoosting Regressor
- LightGBM Regressor

### 4. Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)

A chronological train-validation split was used to preserve the temporal order of observations.

## Results

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Seasonal Naive | 9.58 | 13.17 | 21.39% |
| Linear Regression | 7.15 | 9.54 | 15.97% |
| Random Forest | 5.84 | 7.69 | 13.05% |
| HistGradientBoosting | 5.53 | 7.19 | 12.35% |
| **LightGBM** | **5.45** | **7.07** | **12.17%** |

LightGBM achieved the best performance on the selected validation period.

It reduced WAPE by approximately **43.10%** compared with the Seasonal Naive baseline.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- Google Colab

## Key Findings

- Retail sales exhibit clear weekly seasonality.
- Sales patterns vary across months, stores, and products.
- Lag-based features, particularly the 7-day lag, provide valuable predictive information.
- Machine learning models outperform the Seasonal Naive baseline on the selected validation period.
- LightGBM achieved the lowest MAE, RMSE, and WAPE among the evaluated models.

## Limitations

- Sales are used as a proxy for actual demand.
- Inventory availability and stockout information are not included.
- Model evaluation is based on a selected validation period.
- Further time series cross-validation is needed to assess performance stability across different periods.

## Future Improvements

- Implement expanding-window time series cross-validation.
- Perform hyperparameter optimization.
- Explore additional external variables such as promotions and holidays.
- Investigate direct multi-step forecasting approaches.
- Evaluate model performance across individual stores and products.

## Author

Muhammed Bayramov -> Developed as a Data Mining final project.

**Focus:** Time Series Analysis | Demand Forecasting | Machine Learning
