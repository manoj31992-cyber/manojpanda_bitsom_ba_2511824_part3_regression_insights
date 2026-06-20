# Model Comparison Report
## Regression Analysis — Monthly Sales Performance

---

## Overview

This document compares the regression models built to understand what drives monthly sales across retail stores. Three models were evaluated: two simple regressions (one predictor each) and one multiple regression (many predictors together).

---

## Model 1: Simple Regression — Footfall

| Item | Detail |
|------|--------|
| **Model Name** | Simple Regression — Footfall |
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Footfall (number of visitors per month) |
| **R-squared** | **0.7363** (73.6%) |
| **Coefficient** | 35.678 |
| **P-value** | < 0.0001 |
| **Significant?** | Yes — highly significant |

**Business Usefulness:**
Footfall is the single strongest predictor of monthly sales. This makes intuitive sense — more visitors in a store generally leads to more purchases. This model alone explains over 73% of the variation in sales, which is impressive for a single variable.

**Limitations:**
- Does not consider marketing spend, staffing, inventory, or store type
- Cannot separate the effect of seasonal traffic from genuine footfall improvements
- Managers cannot directly control footfall in isolation — other factors drive footfall itself

---

## Model 2: Simple Regression — Marketing Spend

| Item | Detail |
|------|--------|
| **Model Name** | Simple Regression — Marketing Spend |
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Marketing Spend (₹ per month) |
| **R-squared** | **0.1672** (16.7%) |
| **Coefficient** | 2.1296 |
| **P-value** | < 0.0001 |
| **Significant?** | Yes — statistically significant |

**Business Usefulness:**
Marketing spend is statistically significant, meaning there is a real positive relationship between marketing spend and sales. Each ₹1 increase in marketing spend is associated with approximately ₹2.13 in additional sales. However, this model only explains 16.7% of sales variation — indicating that marketing alone is not enough to explain sales performance.

**Limitations:**
- Explains only a small portion of sales variation
- Marketing may be working *through* footfall (more ads → more visitors → more sales), which this model does not capture separately
- High marketing spend does not guarantee high sales if inventory or staff are inadequate

---

## Model 3: Multiple Regression — Full Model

| Item | Detail |
|------|--------|
| **Model Name** | Multiple Regression — Full Predictors |
| **Dependent Variable** | Monthly Sales |
| **Independent Variables** | Footfall, Marketing Spend, Inventory Availability %, Staff Count, Store Type (dummies), Region (dummies) |
| **R-squared** | **0.8296** (83.0%) |
| **P-value (overall)** | < 0.0001 |
| **Significant?** | Yes — most variables are significant |

**Significant Variables (p < 0.05):**
- Footfall ✓
- Marketing Spend ✓
- Inventory Availability % ✓
- Staff Count ✓
- Store Type: Airport ✓, Mall ✓, High Street ✓
- Region: South ✓, West ✓

**Non-significant Variables (p > 0.05):**
- Region: North (p = 0.28) — Not significantly different from East

**Business Usefulness:**
This is the most complete and useful model. It shows that sales are influenced by *multiple* controllable factors simultaneously. Leadership can use this model to prioritize actions across footfall, marketing, inventory, staffing, and store type.

**Limitations:**
- Cannot prove that increasing any variable *causes* higher sales — only association is shown
- Does not include time/seasonal effects
- Model assumes linear relationships

---

## Comparison Table

| Criteria | Model 1: Footfall | Model 2: Marketing | Model 3: Multiple |
|----------|-------------------|-------------------|-------------------|
| Variables Used | 1 (Footfall) | 1 (Marketing Spend) | 10 (numerical + dummies) |
| R-squared | 0.7363 | 0.1672 | **0.8296** |
| % Variation Explained | 73.6% | 16.7% | **83.0%** |
| Significant Variables | Footfall | Marketing | Most variables |
| P-value | < 0.0001 | < 0.0001 | < 0.0001 |
| Business Usefulness | High | Moderate | **Very High** |
| Complexity | Simple | Simple | Moderate |
| Best for Decision-Making | No | No | **Yes** |

---

## Conclusion

**Model 3 (Multiple Regression) is the recommended model** because:
1. It explains the highest proportion of sales variation (83%)
2. It identifies multiple actionable factors simultaneously
3. It controls for store type and regional differences, making comparisons fairer
4. It gives leadership a richer picture of what is driving sales

See `outputs/final_recommendation.md` for full business recommendations.
