# Telecom Customer Churn Analysis

In this project I checked which customers leave a telecom company and why they may be leaving.

## Dataset
Telco Customer Churn (IBM sample data, downloaded from Kaggle). It has 7,043 customers and 21 columns.

## Tools
Python, Pandas, Matplotlib, Jupyter Notebook

## What I did
- Cleaned the `TotalCharges` column (11 blank values, all new customers with 0 tenure)
- Checked for duplicate rows (none found)
- Compared churn rate by contract, internet service, payment method and tech support
- Compared tenure and monthly charges of customers who left and who stayed

## Key Findings
- About 26.5% of customers left the company.
- Month-to-month customers leave the most (42.7%). Two year customers hardly leave (2.8%).
- Fiber optic users leave more (41.9%) than DSL users (19%).
- People paying by electronic check leave the most (45.3%).
- Customers without tech support leave more (41.6%) than those with it (15.2%).
- Customers who left stayed around 18 months and paid about 74 per month. Those who stayed were around 38 months and paid 61.

## What the company can do
1. Give some discount to month-to-month customers to take a yearly plan.
2. Ask electronic check users to switch to auto payment.
3. Give free tech support for new customers for some time.
4. Check fiber optic price and service, it may be the reason they leave.

## Charts
![Churn by contract](visualizations/churn_by_contract.png)
![Churn by internet service](visualizations/churn_by_internet.png)
![Churn by payment method](visualizations/churn_by_payment.png)
![Churn by tech support](visualizations/churn_by_techsupport.png)

## How to run
Keep the CSV file in the `data` folder and run all cells in `churn_analysis.ipynb`.
