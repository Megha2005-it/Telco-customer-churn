# Telco Customer Churn: Who Leaves, Why, and What To Do

End-to-end churn analysis on 7,043 telecom customers: SQL and Python analysis, an explainable churn model, customer risk scoring, and a 3-page Power BI dashboard with retention recommendations.

> **Data note:** This project uses the IBM Telco Customer Churn sample dataset, not real company data. Findings describe patterns in this sample.

## Business question

How many customers churn, who are they, why do they leave, and what should the company do about it?

## Key findings

| Finding | Evidence |
|---|---|
| Overall churn | 26.54% (1,869 of 7,043 customers) |
| Month-to-month contracts drive churn | 55% of customers but 89% of churn; 42.71% churn vs 2.83% on two-year contracts |
| The first year is the riskiest | 47.44% churn in months 0-12; 51.35% for month-to-month customers in that window |
| Tech support is linked to lower churn | Within month-to-month: 50.37% without vs 30.70% with tech support |
| Fiber customers without extra services | Fiber customers with a bill under 80 churn at 56.81%, and only 4% of them have tech support |
| Electronic check looks risky | 45.29% churn, but the gap shrinks after controlling for contract and Fiber |
| Seniors look risky | 41.68% vs 23.61% churn, but the gap shrinks from about 18 to 5 points after controlling for contract and Fiber |
| Gender | No meaningful relationship with churn (26.16% vs 26.92%) |

Every segment finding was checked against likely confounders (mainly contract type and internet service) before being treated as a driver. All findings are associations, not proven causes.

## Approach

1. **Cleaning (Python):** Converted `Total Charges` to numeric (11 hidden blanks were new customers with zero tenure, filled with 0), dropped constant, duplicate and leakage columns (`Churn Score`, `CLTV`), checked duplicates, standardized column names.
2. **Analysis (SQL on SQLite + Python):** Churn rate by contract, tenure band, services, payment method, senior status and dependents, always separating share from rate and controlling for confounders.
3. **Modeling (scikit-learn):** Stratified train/test split, one-hot encoding, logistic regression baseline compared with Random Forest (ROC-AUC 0.849 vs 0.853, so the simpler model was kept). Excluded the target and `churn_reason` to avoid leakage.
4. **Threshold selection:** Compared thresholds against a retention budget. A threshold of 0.4 flags 435 of 1,409 test customers with 67% recall.
5. **Explainability:** SHAP showed tenure, contract type, Fiber and dependents as the strongest drivers, matching the SQL findings.
6. **Risk scoring:** Out-of-fold probabilities (5-fold cross-validation) for every customer, grouped into High, Medium and Low tiers.
7. **Dashboard (Power BI):** Overview, drivers, and an action list of active high-risk customers. KPI values were reconciled with the SQL and Python results.
8. **Insight summaries:** Plain-language summaries were written from computed statistics only, and each number was traced back to a query or table.

## Model results

| Metric | Logistic regression |
|---|---|
| Accuracy | 80.2% |
| Recall | 57.0% (at threshold 0.5) |
| Precision | 64.4% (at threshold 0.5) |
| ROC-AUC | 0.849 |

| Risk tier | Customers | Actual churn |
|---|---|---|
| High | 1,126 | 72.47% |
| Medium | 1,510 | 41.72% |
| Low | 4,407 | 9.60% |

Accuracy alone is misleading here: predicting "no churn" for everyone would score 73.46%. Recall and the cost of a missed churner were used to choose the threshold.

## Recommendation

Target new month-to-month customers, especially on Fiber:
- Offer a discount to move to a one-year plan.
- Offer a free tech support and online security bundle (test 3 and 6 month versions).
- Test a small incentive to switch from electronic check to automatic payment.
- Run everything as a randomized test with a control group before rolling out.

## Business impact (scenario, not a result)

- 310 high-risk customers are still active, with 24.88K in monthly billing.
- The probability-weighted expected monthly loss is 17.14K.
- At an **assumed** offer success rate of 10% to 30%, the saving is about 1.7K to 5.1K per month (20.6K to 61.7K per year, assuming saved customers stay 12 months and before offer costs).
- The success rate is an assumption and should be replaced by the result of a controlled test.

## Limitations

- Sample dataset, not real company data.
- Some small groups show exactly 0% churn, which would need verification with a data owner.
- Relationships are associations, not causes. Contract lock-in means low churn on long contracts does not prove customers are satisfied.
- Offer success rates and offer costs are assumptions.


## Tools

Python (pandas, scikit-learn, SHAP, matplotlib), SQL (SQLite), Power BI.

