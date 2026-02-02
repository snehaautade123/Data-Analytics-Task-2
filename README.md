Customer Sales & Retention Insights – SQL Analysis
📊 Dataset

This project uses the Sales & Customer Insights dataset, which contains detailed transactional data including:

Customer IDs

Product IDs & Categories

Purchase Frequency & Average Order Value

Region

Churn Probability & Lifetime Value

Purchase behavior patterns (preferred times, seasonality)

Retention strategies

🎯 Objective

The goal of Task 2 is to perform SQL-based analysis on customer and sales data to generate actionable business insights. The focus areas include:

Understanding customer behavior and purchasing patterns

Identifying high-value regions and categories

Assessing churn probability and retention strategy effectiveness

Highlighting peak purchase times and seasonal trends

🛠 Work Done
1️⃣ Data Cleaning & Preparation

Verified all columns for correct data types (numeric, categorical, dates)

Standardized date formats to YYYY-MM-DD for SQL compatibility

Handled missing values in key columns:

Customer_ID, Most_Frequent_Category, Lifetime_Value, Churn_Probability, Preferred_Purchase_Times

Removed duplicates to ensure accurate aggregation and analysis

2️⃣ SQL Analysis & Queries

Performed multiple analyses using PostgreSQL:

Regional Analysis

Total Lifetime Value by Region

Average Lifetime Value per Customer by Region

Customer Count by Region

Average Churn Probability by Region

Customer Risk Analysis

Identified high-risk customers with high churn probability

Top 10 customers by Lifetime Value

Retention Strategy Analysis

Evaluated effectiveness of different retention strategies

Churn vs Retention Strategy comparison

Category & Purchase Behavior Analysis

Purchase Frequency vs Lifetime Value by Category

Average Order Value by Category

Most Popular Product Categories

Category-wise Customer Distribution by Region

Category-wise Average Churn

Time & Season Analysis

Preferred Purchase Time Distribution

Season-wise Customer Count

Season vs Lifetime Value

Region with high value but high churn

3️⃣ Key Insights

North America & Europe generate the highest customer lifetime value

South America has the highest churn risk

Electronics and Clothing are the top revenue-driving categories

Loyalty Programs are the most effective retention strategy

Evening and Afternoon are peak purchase times

🛠 Tools Used

PostgreSQL – Data analysis and querying

Excel (optional) – Pre-checking data, verification

GitHub – Project version control and documentation

✅ Outcome

This SQL analysis provides actionable business insights that can help:

Optimize retention strategies

Improve marketing campaigns for high-value customers

Identify high-risk regions and categories for targeted action

It also serves as a foundation for predictive analytics and machine learning tasks on the same dataset in future tasks.
