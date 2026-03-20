# ames-house-price-prediction
MSc project — predicting house sale prices in Ames, Iowa using multiple linear regression in R. 5 iterative models, 6 hypothesis tests. Queen's University Belfast 2024.
# Ames House Price Prediction — Statistics for Business

**Author:** Pradyuman Kumar (Student ID: 40425764)  
**Institution:** Queen's University Belfast — MSc Business Analytics  
**Module:** Statistics for Business (Assignment 1)  
**Supervisor:** Professor Byron Graham

---

## Project Overview

This project conducts a full statistical analysis of the **Ames Housing Dataset** — a well-known real-world dataset covering residential property sales in Ames, Iowa (2006–2010) — to understand and predict house sale prices using multiple linear regression in R.

The study tests six hypotheses about the key drivers of sale price, builds and iteratively refines five regression models, and identifies the best-performing model using RMSE, R-squared and diagnostic testing.

---

## Dataset

- **Source:** Ames Housing Dataset (ames 2.xlsx)
- **Size:** 2,880 rows × 78 variables
- **Variable types:** 22 nominal, 20 ordinal, 14 discrete, 20 continuous
- **Target variable:** `sale_price` — residential property sale price in USD
- **Period:** 2006–2010, Ames, Iowa

*Note: The dataset was provided as part of the MSc programme at Queen's University Belfast and is not included in this repository. The code and analysis are original work.*

---

## Hypotheses Tested

| # | Hypothesis | Result |
|---|---|---|
| H1 | Positive relationship between sale price and house quality | ✅ Supported (r = 0.801) |
| H2 | Positive relationship between sale price and number of bedrooms | ✅ Supported (r = 0.145) |
| H3 | Positive relationship between sale price and lot area | ✅ Supported (r = 0.328) |
| H4 | Positive relationship between sale price and year built | ✅ Supported (r = 0.565) |
| H5 | Negative relationship between sale price and house condition | ✅ Supported (r = -0.102) |
| H6 | Positive relationship between sale price and year remodified | ✅ Supported (r = 0.541) |

All six hypotheses were confirmed. Notably, house condition showed a negative correlation with price — an unexpected finding suggesting buyers prioritise quality over condition rating.

---

## What This Project Does

### 1. Data Preprocessing & EDA
- Loads and inspects the dataset (2,880 rows × 78 variables)
- Visualises sale price distribution using boxplots and histograms
- Removes outliers: houses with quality score outside 0–10, bedrooms = 0, lot area > 100,000
- Calculates skewness and kurtosis (lot area skewness = 3.77, sale price = 1.64 — right-skewed)
- Produces scatter plots and boxplots for all six predictor variables vs sale price

### 2. Hypothesis Testing
- Applies **Pearson's correlation** to test all six hypotheses
- Reports correlation coefficients, p-values and 95% confidence intervals for each pair

### 3. Model Building — Five Iterative Regression Models
Data split: 80% train / 20% test using `createDataPartition`

| Model | Key Variables | R² | RMSE |
|---|---|---|---|
| Model 1 | lot_area, house_quality, bedroom, year_built, year_remod, house_condition, garage_cars, garage_area | 0.7426 | 47,566 |
| Model 2 | Removed garage_cars and garage_area (not significant) | 0.7179 | 49,664 |
| Model 3 | Replaced lot_area with floor1_sf, floor2_sf | 0.8002 | 38,194 |
| Model 4 | Removed bedroom (negative estimate), added bathroom variables | 0.8083 | 37,743 |
| Model 5 | Removed full_bath (negative estimate), added kitchen, rooms_tot | **0.8137** | **36,760** |

**Model 5 was the best performing model** with the highest R² and lowest RMSE.

### 4. Model Diagnostics (Model 5)
- **Multicollinearity:** VIF values all below 3 — no problematic collinearity
- **Homoscedasticity:** Residuals vs Fitted plot shows well-distributed residuals
- **Normality:** Q-Q plot shows slight deviation at tails
- **Independence:** Durbin-Watson test DW = 2.054, p = 0.9024 — residuals are independent
- **Influence:** Cook's Distance used to identify influential observations

---

## Technologies Used

- **Language:** R
- **Key Libraries:** `ggplot2`, `dplyr`, `caret`, `psych`, `car`, `lmtest`, `readxl`, `tidyverse`

---

## Key Findings

- **House quality** was the strongest predictor of sale price (r = 0.801) — buyers pay a significant premium for higher quality ratings
- **House condition** showed a surprising negative correlation — condition rating appears less important than quality in price determination
- **Floor area** (floor1_sf, floor2_sf) significantly improved model accuracy when substituted for lot area
- **Model 5** explained 81.4% of the variance in sale price with an RMSE of approximately $36,760
- The Durbin-Watson result confirmed model residuals are independent, validating the regression assumptions

---

## Project Context

Completed as Assignment 1 of the Statistics for Business module at Queen's University Belfast (MSc Business Analytics, 2023–2024). The project demonstrates hypothesis-driven statistical analysis, iterative regression model development, and full diagnostic testing — applied to a real-world property dataset.
