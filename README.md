# IBM SkillsBuild Hydropower Climate Optimisation Challenge

🏆 **Competition Overview**
- **Competition Name:** [IBM SkillsBuild Hydropower Climate Optimisation Challenge](https://zindi.africa/competitions/ibm-skillsbuild-hydropower-climate-optimisation-challenge)
- **Host:** Zindi Africa
- **Organizer:** IBM SkillsBuild in collaboration with Center for Intelligent Systems and Networks Research (CISNR)
- **Final Rank:** 71st out of 466 teams (Top 15%)
- **Final Score (RMSE):** 5.37072273

## Business Problem

In the remote Kalam region of Pakistan, micro-hydropower plants (MHPs) are the primary energy source for rural communities. However, energy generation faces challenges from fluctuating water flow, maintenance disruptions, and weather variations. This competition aimed to develop a forecasting model that predicts daily energy load generation (in kWh) by analyzing MHP operational data combined with climate indicators, enabling better energy distribution and system reliability for off-grid communities.

**Evaluation Metric:** The model's performance was evaluated using Root Mean Squared Error (RMSE).

## 📁 Repository Structure
```
├── Forecast.ipynb # Main solution code
├── Data.csv # Training data with operational metrics
├── SampleSubmission.csv # Submission format template
├── Climate Data/ # Directory containing climate data
│ └── Kalam Climate Data.xlsx # Climate indicators dataset
└── README.md # This file
```


## 🧠 Solution Approach

This solution implements a comprehensive time series forecasting pipeline using LightGBM to predict daily energy consumption for micro-hydropower plants.

### 1. Data Preprocessing & Feature Engineering

- **Temporal Aggregation:** Converted 5-minute interval data to daily aggregates by summing kWh and averaging voltage, current, and power factor metrics
- **Source Decomposition:** Split the Source column into consumer_device and data_user components for better feature representation
- **Date Range Expansion:** Generated a complete date range from 2024-09-24 to 2024-10-24 for consistent forecasting across all combinations
- **Climate Data Integration:** Merged daily climate indicators including temperature extremes, dew point, wind components, precipitation, and snowfall metrics

### 2. Time Series Feature Engineering

- **Lag Features:** Created lagged energy consumption features (lag-1, lag-2, lag-3) to capture temporal dependencies
- **Rolling Statistics:** Implemented rolling mean and standard deviation (3-day window) to identify trends and volatility patterns
- **Temporal Features:** Extracted day of week, month, day of year, and year components from dates
- **Calendar Features:** Added weekend indicators and Pakistan-specific holiday flags for 2023-2024

### 3. Model Architecture: LightGBM Regressor

The solution employs a LightGBM model optimized for time series forecasting with the following configuration:

- **Objective:** Mean Squared Error (MSE) for regression task
- **Iterations:** 10,000 boosting rounds with early stopping (patience=3)
- **Learning Rate:** 0.005 for stable convergence
- **Stratified Validation:** 10% validation split stratified by data source to maintain distribution

## 📈 Key Techniques and Insights

- **Phase-Aware Processing:** Recognized and handled both single-phase (v_red only) and three-phase (v_red, v_blue, v_yellow) systems appropriately
- **Feature Selection:** Systematically removed non-predictive features including certain climate variables and redundant temporal indicators
- **Missing Value Handling:** Used strategic feature dropping for columns with all NaN values while maintaining predictive power
- **Negative Value Correction:** Applied clipping to ensure non-negative energy predictions, reflecting physical constraints
- **Source-Based Grouping:** Maintained data integrity by grouping time series operations by source to prevent leakage

## 🏅 Final Result

This solution achieved an RMSE of **5.37072273** on the final leaderboard, securing **71st place** among 466 participants.

> **Disclaimer:** This code was developed for a specific competition dataset and may require modifications for use on other time series forecasting problems. The climate data integration and phase-aware feature engineering are particularly tailored to micro-hydropower plant forecasting scenarios.