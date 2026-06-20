# Retail Sales Regression Analysis
## Part 3: Regression-Based Business Insights & Model Interpretation

---

## Business Problem Summary

A retail chain leadership team wants to understand what factors are driving monthly sales performance across their stores. They are considering business actions such as:
- Increasing marketing spend
- Improving inventory availability
- Changing discounting strategy
- Reallocating staff
- Prioritising certain store types or regions

This project uses **linear regression analysis** to identify which factors are most strongly associated with monthly sales and provides a data-driven business recommendation.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Rows:** 320 store-month observations  
**Columns:** 14 variables  
**Time Period:** January 2025 – April 2025  
**Stores:** Multiple stores across 4 regions and 4 store types

### Column Descriptions

| Column | Type | Description |
|--------|------|-------------|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of observation |
| region | Categorical | East, North, South, West |
| store_type | Categorical | Residential, High Street, Airport, Mall |
| marketing_spend | Numerical | Monthly marketing expenditure (₹) |
| footfall | Numerical | Number of customer visits per month |
| avg_discount_pct | Numerical | Average discount percentage applied |
| staff_count | Numerical | Number of staff members in the store |
| inventory_availability_pct | Numerical | % of products available in stock |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) — 6 missing values |
| holiday_flag | Binary | 1 if a major holiday occurred in that month |
| customer_rating | Numerical | Average customer satisfaction rating — 8 missing values |
| monthly_sales | Numerical | Total monthly sales revenue (₹) — **DEPENDENT VARIABLE** |
| monthly_profit | Numerical | Total monthly profit (₹) — excluded from regression (outcome variable) |

---

## Dependent Variable

**Monthly Sales (₹)** — the variable we are trying to predict and explain.

---

## Independent Variables Used in Regression

### Numerical Variables (used directly)
- `footfall` — strongest predictor (correlation: 0.86 with sales)
- `marketing_spend` — moderate predictor (correlation: 0.41)
- `inventory_availability_pct` — mild predictor (correlation: 0.11)
- `staff_count` — moderate predictor (correlation: 0.81)

### Categorical Variables Converted to Dummy Variables
- `store_type` → 3 dummies (High Street, Airport, Mall; reference = Residential)
- `region` → 3 dummies (North, South, West; reference = East)

### Variables Excluded and Why
- `store_id` — identifier, not a predictor
- `month` — limited time range; not used as numeric predictor
- `monthly_profit` — outcome variable like sales; would cause circular logic
- `avg_discount_pct` — very weak correlation (−0.09); not included in final model
- `competitor_distance_km` — weak correlation (−0.11); had 6 missing values
- `holiday_flag` — weak correlation (0.20); not included in final model
- `customer_rating` — near-zero correlation (−0.03); not a useful predictor here

---

## Regression Approach

Three regression models were built:

### Model 1 — Simple Regression: Footfall
- Single predictor: Footfall
- R-squared: 0.7363 (explains 73.6% of sales variation)
- Strong, significant predictor

### Model 2 — Simple Regression: Marketing Spend
- Single predictor: Marketing Spend
- R-squared: 0.1672 (explains 16.7% of sales variation)
- Significant but weaker predictor

### Model 3 — Multiple Regression (Final Model)
- 10 predictors: Footfall, Marketing Spend, Inventory Availability %, Staff Count, and 6 dummy variables
- R-squared: 0.8296 (explains 83.0% of sales variation)
- Most comprehensive and actionable model

---

## Dummy Variable Approach

Categorical variables cannot be used directly in regression because they are not numerical. We converted them into **binary (0/1) dummy variables**:

### Store Type (Reference: Residential)
- `st_highstreet` = 1 if High Street, else 0
- `st_airport` = 1 if Airport, else 0
- `st_mall` = 1 if Mall, else 0

### Region (Reference: East)
- `reg_north` = 1 if North, else 0
- `reg_south` = 1 if South, else 0
- `reg_west` = 1 if West, else 0

**Why exclude one category?** To avoid the "dummy variable trap" (perfect multicollinearity). The excluded category becomes the reference — all other categories are interpreted relative to it.

See `outputs/model_equations.md` for detailed explanation.

---

## Model Comparison Summary

| Model | Predictors | R-squared | Recommended? |
|-------|-----------|-----------|--------------|
| Model 1: Footfall | 1 | 0.7363 | No — incomplete |
| Model 2: Marketing | 1 | 0.1672 | No — too weak |
| Model 3: Multiple Regression | 10 | 0.8296 | **YES** |

---

## Final Model Selected

**Model 3 — Multiple Regression** is the selected final model.

**Equation:**
```
Monthly Sales = 86,436 + 28.83×Footfall + 1.17×Marketing_Spend 
              + 3,003×Inventory_Avail% + 2,790×Staff_Count
              + 17,402×HighStreet + 39,934×Airport + 29,594×Mall
              + 7,601×North + 20,901×South + 18,893×West
```

---

## Business Recommendation

Based on the regression analysis, leadership should:

1. **Prioritise footfall improvement** — the single most powerful driver (₹28.83 per additional visitor)
2. **Ensure inventory availability ≥ 90%** — each 1% improvement adds ₹3,003 in sales
3. **Maintain marketing spend** — positive ROI (₹1.17 per ₹1 spent), but not the primary lever
4. **Review staffing at underperforming stores** — each staff member adds ~₹2,790 in sales
5. **Focus expansion on Airport and Mall locations** — these significantly outperform Residential stores
6. **Investigate South and West region success factors** — these regions outperform East region stores

See `outputs/final_recommendation.md` for full details.

---

## Assumptions and Limitations

- Regression shows **association, not causation** — these are correlations, not proven cause-effect relationships
- The model assumes **linear relationships** between predictors and sales
- Time period is limited (4 months) — seasonal effects may not be captured
- 17% of sales variation is still **unexplained** — factors like management quality, local demographics, and product mix are not in the dataset
- Missing values in `competitor_distance_km` (6) and `customer_rating` (8) were filled with median values

---

## Screenshots Included

| Screenshot | Description |
|-----------|-------------|
| `screenshots/simple_regression_output.png` | Simple regression output: Footfall vs Monthly Sales scatter plot and statistics table |
| `screenshots/multiple_regression_output.png` | Multiple regression coefficient plot and output statistics table |
| `screenshots/residuals_preview.png` | Residual plot and table of top 5 positive and negative residuals |
| `screenshots/model_comparison_preview.png` | R-squared bar chart and model comparison table across all 3 models |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx    # Original dataset
├── analysis/
│   ├── regression_workbook.xlsx         # Full regression workbook (8 sheets)
│   ├── model_comparison.md              # Detailed model comparison
│   └── residual_analysis.md             # Residual analysis and interpretation
├── outputs/
│   ├── regression_summary.xlsx          # Clean model comparison table
│   ├── final_recommendation.md          # Business recommendation
│   └── model_equations.md              # Equations, coefficients, and dummy variables
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
