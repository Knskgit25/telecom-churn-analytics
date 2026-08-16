# Telecom Customer Churn Analytics

Exploratory data analysis on telecom customer churn — identifying which customer segments are most likely to churn and why, using Python.

## Overview

- **Dataset:** IBM Telco Customer Churn (7,043 customer records, 21 features)
- **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Google Colab
- **Focus areas:** contract type, tenure, and billing behavior as churn drivers

## Approach

1. Loaded and cleaned the dataset — handled 11 records with missing `TotalCharges` values (blank strings converted to proper numeric type).
2. Established a baseline churn rate across the full customer base.
3. Segmented churn rate by contract type and by tenure bucket to identify where churn concentrates.
4. Visualized both relationships with bar charts to make the patterns immediately clear.

## Key Findings

**1. Contract type is a major churn driver.**
Month-to-month customers churn at **42.71%**, compared to **11.28%** for one-year contracts and just **2.85%** for two-year contracts — a roughly **3.8x** higher churn rate for month-to-month vs. annual customers.

**2. Churn is heavily front-loaded in the first 6 months.**
| Tenure | Churn Rate |
|---|---|
| 0–6 months | 53.33% |
| 7–12 months | 35.89% |
| 13–24 months | 28.71% |
| 25–48 months | 20.39% |
| 49–72 months | 9.51% |

Customers in their first 6 months churn at nearly **6x** the rate of customers who've stayed 4+ years — retention risk drops sharply and steadily the longer a customer stays.

## Recommendations

- **Incentivize contract upgrades.** Offering discounts or perks for switching from month-to-month to annual contracts could meaningfully reduce churn, given the sharp drop-off at longer commitment lengths.
- **Strengthen early-tenure onboarding.** Since churn is concentrated in the first 6 months, proactive onboarding, check-ins, or early-loyalty incentives during this window could reduce the highest-risk churn period.
- **Prioritize retention efforts by segment**, not uniformly — month-to-month customers in their first 6 months represent the highest-risk group and should be the primary target for retention campaigns.

## Repository Contents

- `Telecom_Churn_Analysis.ipynb` — full analysis notebook with code and outputs
- `churn_charts.png` — churn rate by contract type and by tenure group

## Skills Demonstrated

Python (Pandas, NumPy), data cleaning, exploratory data analysis, data visualization (Matplotlib/Seaborn), business-focused insight generation.
