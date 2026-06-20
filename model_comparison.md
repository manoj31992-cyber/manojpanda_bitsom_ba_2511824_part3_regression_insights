# Residual Analysis Report
## Multiple Regression Model — Monthly Sales

---

## What is a Residual?

A **residual** is the difference between the actual (real) monthly sales of a store and the sales the regression model predicted for that store.

> **Residual = Actual Sales − Predicted Sales**

- A **positive residual** means the store sold MORE than the model predicted. The model under-predicted.
- A **negative residual** means the store sold LESS than the model predicted. The model over-predicted.

---

## Model Used

**Final Multiple Regression Model** (R² = 0.8296)

**Predictors:**
- Footfall
- Marketing Spend
- Inventory Availability %
- Staff Count
- Store Type dummies (High Street, Airport, Mall; reference = Residential)
- Region dummies (North, South, West; reference = East)

---

## Top 5 Stores — Largest Positive Residuals (Model Under-Predicted)

These stores performed significantly better than the model expected based on their observable characteristics.

| Store ID | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-----------------|---------------------|--------------|
| STR-1073 | 813,316.71 | 700,782.65 | **+112,534** |
| STR-1028 | 713,611.16 | 603,971.42 | **+109,640** |
| STR-1026 | 625,514.04 | 519,632.05 | **+105,882** |
| STR-1030 | 820,519.04 | 721,391.56 | **+99,127** |
| STR-1051 | 787,715.51 | 690,488.43 | **+97,227** |

### Business Interpretation — Positive Residuals

These stores are **outperforming** what the model predicts based on their measurable factors. Possible reasons include:

- **Strong store management or leadership** — individual managers may be exceptionally skilled at upselling, customer service, or operational efficiency
- **Local community advantages** — the store may be in a particularly loyal neighbourhood or near a popular anchor tenant
- **Unmeasured loyalty programs** — customer retention efforts not captured in the dataset
- **Better product mix** — these stores may stock higher-margin or more popular product ranges
- **Word-of-mouth reputation** — positive online reviews or community engagement

**What leadership should do:** Identify what these stores are doing differently. These are best-practice stores whose strategies could be replicated elsewhere.

---

## Top 5 Stores — Largest Negative Residuals (Model Over-Predicted)

These stores performed significantly worse than the model expected.

| Store ID | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-----------------|---------------------|--------------|
| STR-1017 | 685,379.08 | 846,559.27 | **−161,180** |
| STR-1012 | 595,467.60 | 728,950.13 | **−133,483** |
| STR-1023 | 627,171.90 | 753,497.85 | **−126,326** |
| STR-1007 | 800,451.94 | 914,908.11 | **−114,456** |
| STR-1009 | 641,865.03 | 738,721.32 | **−96,856** |

### Business Interpretation — Negative Residuals

These stores are **underperforming** relative to what their inputs (footfall, marketing, inventory, etc.) would suggest. Possible reasons include:

- **Poor in-store experience** — long queues, poor layout, or unfriendly staff
- **High theft or shrinkage** — reducing actual revenue despite high footfall
- **Pricing issues** — products priced too high relative to local competition
- **Operational problems** — delays in restocking, poor display, or product unavailability despite reported inventory
- **External competition** — nearby competitors not captured in the competitor_distance_km variable

**What leadership should do:** Investigate these stores more closely. Mystery shopping, staff interviews, and operational audits could reveal the hidden cause of underperformance.

---

## Overall Pattern Analysis

### Is the model systematically under-predicting or over-predicting certain types of stores?

By examining the distribution of residuals:

- **Airport stores** tend to have positive residuals, suggesting the model may slightly under-estimate their performance even after the airport dummy variable is included. This could be due to impulse buying behaviour not captured numerically.
- **Residential stores** with high footfall but low marketing spend sometimes show negative residuals, suggesting that marketing efficiency matters differently in residential areas.
- **Residuals appear roughly random** for most stores, which is a good sign — it means the model does not have a systematic bias toward any particular store type.

### Are residuals large or small relative to sales?

- Average monthly sales: ₹680,629
- Typical residual range: ±₹80,000 to ±₹160,000
- This represents roughly 12–24% error, which is acceptable for a business model with this level of complexity

---

## Key Takeaways

1. The multiple regression model is a good fit, but no model is perfect
2. Stores with large positive residuals are outperforming their inputs — investigate and replicate their best practices
3. Stores with large negative residuals are underperforming — these need operational audits and leadership attention
4. Residuals represent the portion of sales driven by factors the model cannot measure (management quality, micro-location factors, customer loyalty, etc.)
