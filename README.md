# Bank Customer Churn Analysis

## Project Overview
An analysis of 10,000 bank customers to find which segments have higher churn (customers leaving). Originally completed as Week 3, Task 03 during an internship at Devixo Solutions.

## Tools
Power BI

## Data Preparation
- Removed `RowNumber`, `CustomerId` and `Surname`
- Created `CustomerStatus`, `AgeGroup` and `BalanceSegment`
- No missing values or duplicate rows

## Key Figures
| Measure | Result |
|---|---|
| Total customers | 10,000 |
| Churned customers | 2,037 |
| Churn rate | 20.37% |
| Retention rate | 79.63% |

## Dashboard
### Overview
![Overview](overview.png)

### Customer Analysis
![Customer Analysis](customer_analysis.png)

### Key Insights
![Key Insights](key_insights.png)

## Key Findings
- Ages 46–55 had the highest churn: 50.57%
- Germany: 32.44%, compared with about 16% in France and Spain
- Inactive members: 26.85%, compared with 14.27% for active members
- Female customers: 25.07%, compared with 16.46% for male customers
- One product: 27.71%, compared with 7.58% for two products
- Three and four products had very high churn (82.71% and 100%), but these are small groups of 266 and 60 customers

## Recommendations
- Investigate why customers aged 46–55 and customers in Germany leave
- Test outreach to inactive members
- Collect exit reasons and customer feedback

## Limitations
These are associations, not proof of why customers leave.

## Project Files
| File | Description |
|---|---|
| `Bank Customer Churn Analysis Dashboard.pbix` | Power BI dashboard |
| `Bank_Customer_Churn_Business_Report.pdf` | Business report |
| `Bank_Customer_Churn_Cleaned.csv` | Cleaned dataset |
