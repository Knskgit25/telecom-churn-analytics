# Telecom Customer Churn Analytics

![Dashboard](dashboard.png)

Exploratory data analysis on telecom customer churn — identifying which customer segments are most likely to churn and why, using Python and Power BI.

## Overview

- **Dataset:** IBM Telco Customer Churn (7,043 customer records, 21 features)
- **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Google Colab, Power BI, DAX
- **Focus areas:** contract type, tenure, and billing behavior as churn factors

## Approach

1. Loaded and cleaned the dataset — converted `TotalCharges` to numeric and dropped 11 records with blank values (7,032 analysed).
2. Established a baseline churn rate across the full customer base.
3. Segmented churn rate by contract type and by tenure bucket to identify where churn concentrates.
4. Compared churn by payment method and monthly charges, and sized the highest-risk segment.
5. Visualized both relationships with bar charts to make the patterns immediately clear.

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

**3. Billing behaviour matters.**
Electronic check users churn at **45.29%**, against 15-19% for other payment methods. The lowest monthly-charge quartile churns at **11.32%**, compared with 33-38% in the top two quartiles.

**4. One segment to target first.**
Month-to-month customers in their first 6 months are **20.1%** of the base but **41.7%** of churners, with a **55.20%** churn rate (overall: 26.58%). They account for **35.7%** of the monthly charges lost to churn (49,681 of 139,131).

## Recommendations

- **Incentivize contract upgrades.** Offering discounts or perks for switching from month-to-month to annual contracts could meaningfully reduce churn, given the sharp drop-off at longer commitment lengths.
- **Strengthen early-tenure onboarding.** Since churn is concentrated in the first 6 months, proactive onboarding, check-ins, or early-loyalty incentives during this window could reduce the highest-risk churn period.
- **Test an auto-pay incentive** for electronic check users and track their churn. This is an association, not proof that payment method causes churn.
- **Prioritize retention efforts by segment**, not uniformly — month-to-month customers in their first 6 months represent the highest-risk group and should be the primary target for retention campaigns.

## Repository Contents

- `telecom_churn_analysis.ipynb` — full analysis notebook with code and outputs
- `churn_dashboard.pbix` — Power BI dashboard
- `churn_charts.png` — churn rate by contract type and by tenure group

## How to Run

Download the [IBM Telco Customer Churn CSV](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv), save it next to the notebook as `WA_Fn-UseC_-Telco-Customer-Churn.csv`, and run all cells.

## Skills Demonstrated

Python (Pandas, NumPy), data cleaning, exploratory data analysis, data visualization (Matplotlib/Seaborn), business-focused insight generation.
