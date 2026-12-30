# Workora Data Analytics — Task 2
## Customer Churn Analysis

A reproducible Python/Pandas analysis of 5,000 synthetic broadband accounts from the fictional Zephyrlink Fibre company, as of 30 November 2026. The project identifies retention risks, calculates churn and subscription revenue metrics, and proposes measurable retention experiments.

## Deliverables

- [Analytics report (PDF)](Workora_Task_2_Churn_Report.pdf)
- [Executed Jupyter Notebook](Workora_Task_2_Churn_Analysis.ipynb)
- [Original synthetic dataset](zephyrlink_customers_nov2026.csv)

## Results

| Metric | Result |
|---|---:|
| Total customers | 5,000 |
| Accounts churned | 1,057 |
| Overall churn share | 21.14% |
| Weighted monthly churn baseline | 1.80% |
| Monthly recurring revenue | INR 3,759,785 |
| MRR lost, Dec 2025–Nov 2026 | INR 640,954 |
| Average revenue per user | INR 953.53 |
| Estimated customer lifetime value | INR 31,733.20 |

## Key findings

- Month-to-month contracts have a 30.48% historical churn share, versus 5.98% for two-year contracts.
- Customers with recorded tenure of 0–6 months have a 31.27% historical churn share.
- Month-to-month customers paying cash at a store have the highest combined contract/payment churn share (37.95%).

The report includes six visualisations, segment sizes, monthly working, validation checks, four actionable recommendations and limitations.

## Reproduce

1. Download the repository and open the notebook in Jupyter or Google Colab.
2. Place the original CSV in the notebook's working directory.
3. Install pandas, numpy and matplotlib 3.10+ if needed.
4. Run all cells to reproduce the metrics and charts.

The dataset is fictional. Group differences are observational associations, rather than causal effects. CLV is an illustrative estimate using a 60% gross margin and a constant churn assumption.
