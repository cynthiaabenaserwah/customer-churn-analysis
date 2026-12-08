# Customer Churn Analysis

## Overview
This project explores a telecom customer dataset to find what drives customers to leave (churn). It looks at tenure, monthly charges, contract type and services, and ends with suggestions for keeping customers.

## Dataset
Telco Customer Churn (IBM sample data), downloaded from Kaggle.
- 7,043 customers and 21 columns
- Each row is one customer
- Target column: `Churn` (Yes or No)
- Main columns used: `tenure`, `MonthlyCharges`, `TotalCharges`, `Contract`, `InternetService`, `TechSupport`, `PaymentMethod`

**Data cleaning:** `TotalCharges` was stored as text and had blank values for customers with 0 months of tenure. These were converted to numbers and filled with 0.

## Key Insights
- 26.5% of customers churned (1,869 of 7,043).
- **Contract type:** month-to-month customers churn at 42.7%, compared with 11.3% for one-year and 2.8% for two-year contracts.
- **Tenure:** churn is 47.4% in the first 12 months and 9.5% after 48 months.
- **Monthly charges:** customers who left pay more (median 79.6 vs 64.4), but the difference is smaller than for tenure.
- **Internet service:** fiber optic customers churn at 41.9%, compared with 19.0% for DSL.
- **Tech support:** customers without it churn at 41.6%, compared with 15.2% for those with it.
- **Payment method:** electronic check users churn at 45.3%, while other methods range from 15.2% to 19.1%.

## Visualizations

### Churn distribution
![Churn distribution](churn_distribution.png)

### Tenure and monthly charges distribution
![Distributions](distributions_by_churn.png)

### Churn rate by contract type
![Contract](churn_by_contract.png)

### Tenure and monthly charges vs churn
![Box plots](tenure_charges_vs_churn.png)

### Churn rate by tenure group
![Tenure group](churn_by_tenure_group.png)

### Churn rate by internet service, tech support and payment method
![Services](churn_by_services.png)

### Correlation heatmap
![Heatmap](correlation_heatmap.png)

## Recommendations
- Offer incentives to move month-to-month customers onto longer contracts.
- Focus on the first 12 months with better onboarding and early check-ins.
- Promote tech support, especially to fiber optic customers.
- Look into why fiber optic customers leave more often.
- Encourage electronic check users to switch to automatic payments.

These results show patterns in the data, not proven causes.

## How to Run
1. Download the dataset from Kaggle (Telco Customer Churn) and place the CSV in the same folder as the notebook.
2. Open the notebook in Jupyter or Google Colab.
3. Run all cells.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
