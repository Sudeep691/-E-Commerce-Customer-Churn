# E-Commerce Customer Churn Analysis

## Project Overview
This project analyzes customer churn in an e-commerce business to understand customer retention, identify churn patterns, and explore customer segments that may require attention.

The analysis uses MySQL for data analysis, Python for data cleaning and exploratory data analysis, and Power BI for interactive business reporting.

## Business Problem
Customer churn can affect business growth and customer retention. The objective of this project is to analyze customer behavior and identify patterns associated with customers who leave the business.

## Project Objectives
- Calculate overall customer churn and retention rates.
- Analyze churn across customer demographics and behavior.
- Identify customer segments with higher churn rates.
- Explore the relationship between customer tenure, satisfaction, complaints, and churn.
- Identify potential high-risk customer segments.
- Present findings through a Power BI dashboard.

## Dataset
The dataset contains e-commerce customer information, including:

- Customer ID
- Churn status
- Customer tenure
- City tier
- Preferred payment mode
- Preferred login device
- Satisfaction score
- Complaint status
- Order count
- Days since last order
- Cashback amount

Churn is represented as:
- `1` = Churned
- `0` = Retained

The original dataset is not included in this repository.

## Tools and Technologies
- MySQL
- Python
- Pandas
- NumPy
- Matplotlib
- Power BI
- DAX

## Project Workflow

### 1. Data Cleaning and Preparation
- Identified missing values in customer data.
- Checked duplicate customer IDs.
- Examined invalid values and data quality issues.
- Standardized inconsistent payment categories.
- Handled missing numerical values using median imputation in Python.
- Identified potential outliers using the IQR method.

### 2. SQL Analysis
Performed customer churn analysis using MySQL, including:

- Total, churned, and retained customer counts.
- Churn rate and retention rate.
- Churn analysis by gender and city tier.
- Churn analysis by login device and payment method.
- Customer tenure segmentation.
- Satisfaction score and complaint analysis.
- Order frequency segmentation.
- Customer churn risk classification.
- Customer ranking by order count within city tiers.
- Comparison of customer order counts against city-tier averages.

### 3. Python Analysis
Used Pandas, NumPy, and Matplotlib for:

- Data exploration and summary statistics.
- Missing-value analysis.
- Data cleaning and category standardization.
- Customer churn distribution.
- Churn analysis by tenure group.
- Exploratory data visualization.

### 4. Power BI Dashboard
The Power BI dashboard is included in this repository.

Add a screenshot of your dashboard below:

![Customer Churn Dashboard](churn_dashboard.png)

## Key Findings
Add your actual findings from the SQL analysis and Power BI dashboard here.

Examples of findings to include:
- Which customer tenure group has the highest churn rate?
- How does customer satisfaction relate to churn?
- Are customers who complain more likely to churn?
- Which payment method or customer segment has a higher churn rate?
- Which customer groups may need retention attention?

## Business Recommendations
Based on the findings, suggest practical actions such as:

- Improve onboarding and engagement for new customers.
- Investigate customer complaints and satisfaction issues.
- Develop targeted retention campaigns for high-risk segments.
- Encourage repeat purchases through relevant customer engagement.

Update these recommendations according to your actual analysis results.

## Project Files
| File | Description |
|---|---|
| `Ecommerce_churn_analysis.sql` | MySQL queries for data quality checks and churn analysis |
| `customer_churn_analysis.ipynb` | Python data cleaning and exploratory analysis |
| `customer churn analysis.pbix` | Power BI dashboard |
| `churn_dashboard.png` | Dashboard screenshot |

## Author
**Sudeep Sangam**

Aspiring Data Analyst

Skills: SQL, MySQL, Python, Power BI, Excel, Tableau

[GitHub](https://github.com/Sudeep691)

[LinkedIn](YOUR_LINKEDIN_URL)

[Portfolio](https://sudeep20.github.io)

