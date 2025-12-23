# Honda Accord Sales Forecasting

**Course:** IND ENG 242A - Homework 1, Question 3  
**Objective:** Develop and compare multiple regression models to forecast Honda Accord monthly sales

## Overview

This project analyzes Honda Accord monthly sales data from 2014–2023 and builds predictive regression models using economic indicators and seasonal factors. The analysis explores multiple modeling approaches, including OLS regression, variable selection techniques, and LASSO regression.

## Dataset

**Source:** `data/accord-sales-data.csv`  
**Size:** 119 monthly observations (January 2014 – December 2023)

### Variables

| Variable | Description |
|----------|-------------|
| **AccordSales** | Monthly Honda Accord sales (target) |
| **Unemployment** | Unemployment rate (%) |
| **AccordQueries** | Google search queries for "Honda Accord" |
| **CPIAll** | Consumer Price Index - All Items |
| **CPIEnergy** | Consumer Price Index - Energy |
| **MilesTraveled** | Total vehicle miles traveled |
| **MonthFactor** | Month name (seasonal factor) |
| **MonthNumeric** | Month number (1–12) |
| **Year** | Calendar year |

## Project Structure

```
.
├── main.ipynb                      # Primary analysis notebook
├── data/
│   └── accord-sales-data.csv      # Monthly sales dataset
├── README.md                       # This file
├── pyproject.toml                  # Project dependencies
└── examples/                       # Supporting files (if any)
```

## Methodology

### Part (a): Baseline OLS Model

- **Train/Test Split:** 2014–2018 (training), 2019–2023 (testing)
- **Initial Features:** Unemployment, AccordQueries, CPIAll, CPIEnergy, MilesTraveled
- **Approach:** Eliminate features with high variance inflation factors (VIF) and low statistical significance
- **Result:** Reduced model with Unemployment and AccordQueries as predictors

### Part (b): Seasonally-Adjusted Model

- **Features:** Month factor variables + economic indicators
- **Method:** Convert MonthFactor into indicator (dummy) variables for each month
- **Finding:** Seasonal patterns significantly improve model performance

### Part (c): Iterative Feature Selection

- **VIF Analysis:** Remove multicollinear features
- **Significance Testing:** Eliminate variables with p-values > 0.05
- **Final Model:** Unemployment + select seasonal month indicators
- **Features Removed (by iteration):**
  - CPIAll, MilesTraveled, AccordQueries (multicollinearity)
  - Statistically insignificant months: September, July, May, June, April, March, October
  - CPIEnergy (redundant)

### Part (d): LASSO Regression

- **Data:** Normalized/standardized features
- **Cross-Validation:** LassoCV for optimal regularization parameter selection
- **Advantage:** Automatic feature selection through L1 regularization
- **Comparison:** Provides an alternative to manual significance testing

## Key Findings

1. **Economic Factors:** Unemployment rate is a significant predictor of Accord sales
2. **Search Queries:** Google search interest correlates with purchase intent
3. **Seasonality:** Certain months show strong seasonal patterns in car sales
4. **Model Trade-off:** Simple models may outperform complex ones in this domain due to high noise
5. **COVID-19 Impact:** Notable disruption visible in 2020 sales data

## Running the Analysis

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   # or using uv:
   uv sync
   ```

2. **Open and run the notebook:**
   ```bash
   jupyter notebook main.ipynb
   ```

3. **Dependencies:** pandas, statsmodels, scikit-learn, matplotlib, seaborn

## Acknowledgments

AI assistance was utilized throughout this analysis. See markdown blockquotes in `main.ipynb` for specific AI citations and prompts (marked with 🤖).

## Notes

- Data covers January 2014 through December 2023
- Training period: 2014–2018 (pre-pandemic baseline)
- Test period: 2019–2023 (includes COVID-19 disruption)
- Model performance may be limited by economic shocks not captured by the variables
