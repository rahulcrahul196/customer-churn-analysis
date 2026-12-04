Customer Churn Analysis

📌 Project Overview

This project focuses on exploring customer churn using Python and data visualization. The goal is to analyze customer data and identify patterns that may be associated with customers leaving a service.

🎯 Objectives

- Understand the dataset and its features.
- Check missing values and duplicate records.
- Analyze the overall customer churn rate.
- Explore churn patterns based on customer tenure.
- Analyze the relationship between support tickets and churn.
- Compare churn across different contract types.
- Visualize monthly charges by churn status.
- Perform basic input validation.

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

📂 Dataset Information

The dataset contains 160 customer records and 6 columns.

Column| Description
"customer_id"| Customer identifier
"tenure_months"| Number of months the customer has stayed
"monthly_charge"| Customer's monthly charge
"tickets"| Number of support tickets
"contract"| Customer's contract type
"churn"| Churn status: 1 = churned, 0 = not churned

📊 Exploratory Data Analysis

The analysis includes:

- Dataset structure and summary statistics.
- Missing-value and duplicate checks.
- Customer churn distribution.
- Churn rate by tenure.
- Churn rate by support tickets.
- Churn comparison by contract type.
- Monthly charge distribution by churn status.

🔍 Key Findings

- Total customers analyzed: 160.
- Customers who churned: 32.
- Customers who did not churn: 128.
- Overall churn rate: 20%.

Visualizations were used to explore possible relationships between churn and customer characteristics.

✅ Input Validation

Three basic validation scenarios were explored:

1. Normal input: Check whether the dataset loads with the expected dimensions and columns.
2. Empty input: Check whether an empty DataFrame is detected.
3. Constraint violation: Check whether an invalid churn value is detected.

💡 Conclusion

This project demonstrates the use of Python libraries for data cleaning, exploratory data analysis, and visualization. The results help explore customer churn patterns and provide a starting point for further investigation.

👤 Author

Created as part of a Data Science Internship Task.