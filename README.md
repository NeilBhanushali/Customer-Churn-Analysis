# Customer Churn Analysis | Python, SQL & Data Visualization

## 1. Project Overview

Customer churn is one of the major challenges businesses face in maintaining sustainable growth. Losing customers directly impacts revenue, customer lifetime value, and long-term business performance.

This project focuses on analyzing customer churn patterns using Python, SQL, and data visualization techniques. The objective is to understand why customers discontinue their subscriptions, identify customer segments with higher churn rates, and generate meaningful insights that can help businesses improve customer retention.

The project transforms raw customer data into meaningful business metrics and visual insights to support data-driven decision-making.

## 2. Business Importance

Understanding customer churn helps businesses:

- **Improve Customer Retention:** Identify patterns associated with customers leaving the service.
- **Reduce Revenue Loss:** Understand the financial impact of customer cancellations.
- **Identify High-Risk Segments:** Analyze churn across subscription plans, contract types, and geographical locations.
- **Improve Customer Experience:** Examine customer complaints, escalations, and satisfaction scores.
- **Support Business Decisions:** Use data-driven insights to develop better retention strategies.

## 3. Dataset Overview

The project uses an Excel workbook named `customer_churn_data_raw.xlsx`, containing three related datasets.

| Excel Sheet | Records | Description |
|---|---:|---|
| db_customer | 5,000 | Customer demographics and geographical information |
| db_subscription | 5,000 | Subscription details, charges, cancellations, and churn scores |
| db_support | 1,000 | Customer complaints, escalations, and satisfaction scores |

### Dataset Information

**1. db_customer – Customer Information**

Contains customer-related details such as customer ID, name, country, state, gender, date of birth, interests, and pincode.

**2. db_subscription – Subscription Information**

Contains subscription-related details such as subscription type, plan type, contract type, subscription dates, cancellation dates, cancellation reasons, monthly charges, customer lifetime value (CLTV), and churn scores.

**3. db_support – Customer Support Information**

Contains customer service-related details such as complaint dates, escalations, customer satisfaction scores, and comments.

The datasets are connected through the common `customerid` column.

## 4. Project Workflow

1. **Data Import:** Import Excel datasets into SQLite and load them into Pandas DataFrames.
2. **Data Cleaning:** Handle missing values, standardize categorical data, rename columns, and convert date columns into appropriate formats.
3. **Data Integration:** Merge customer, subscription, and support datasets using `customerid`.
4. **Feature Engineering:** Create additional features such as churn flags, customer tenure, complaint counts, and churn risk categories.
5. **Exploratory Data Analysis:** Calculate important business metrics and investigate customer churn patterns.
6. **Data Visualization:** Create charts and statistical visualizations using Matplotlib and Seaborn.
7. **Business Insights:** Interpret the findings to understand customer behavior and identify potential areas for improvement.

## 5. Key Business Metrics

The analysis explores the following metrics:

- **Churn Rate:** Percentage of customers who have discontinued their subscriptions.
- **Retention Rate:** Percentage of customers who continue their subscriptions.
- **Average Revenue Per User (ARPU):** Average monthly charges per customer.
- **Average Customer Tenure:** Average duration of customer subscriptions.
- **Monthly Charges Associated with Churn:** Total monthly charges recorded for churned customers.
- **Escalation Rate:** Percentage of customer records with escalated support cases.
- **Average Complaints per User:** Average number of recorded complaints per customer.
- **Churn Risk Classification:** Categorization into Low, Medium, and High risk using churn scores.

## 6. Key Analysis Results & Business Insights

The analysis was performed on 5,000 customer records.

### Overall Customer Churn

| Metric | Result |
|---|---:|
| Total Customers | 5,000 |
| Churned Customers | 1,426 |
| Churn Rate | 28.52% |
| Retention Rate | 71.48% |
| Average Monthly Charges (ARPU) | 15.19 |
| Monthly Charges Associated with Churned Customers | 19,274.38 |

**Insight:** Approximately 28.52% of customers have discontinued their subscriptions. This indicates a significant customer retention challenge and highlights the importance of identifying customers who may be at risk of leaving.

### Churn by Subscription Plan

| Plan Type | Churn Rate |
|---|---:|
| Basic | 39.10% |
| Standard | 24.88% |
| Premium | 20.27% |

**Insight:** Basic plan customers have the highest churn rate at 39.10%, significantly higher than Premium plan customers.

**Business Recommendation:** Investigate the pricing, features, and perceived value of the Basic plan. Introducing better plan benefits or targeted retention offers could help reduce churn.

### Churn by Contract Type

| Contract Type | Churn Rate |
|---|---:|
| Monthly | 38.76% |
| Annual | 17.40% |

**Insight:** Customers with monthly contracts are more likely to churn than customers with annual contracts.

**Business Recommendation:** Encourage longer-term subscriptions through annual discounts, loyalty benefits, and renewal incentives.

### Customer Cancellation Reasons

| Cancellation Reason | Number of Customers |
|---|---:|
| Switched to competitor | 417 |
| Not enough content | 278 |
| Too expensive | 273 |
| Poor streaming quality | 219 |
| No longer needed | 129 |
| Forgot to cancel trial | 63 |
| Customer service issue | 47 |

**Insight:** Switching to competitors is the most frequently recorded cancellation reason. Pricing and content availability are also major factors.

**Business Recommendation:** Focus on competitive pricing, improving content variety, and maintaining service quality to strengthen customer retention.

### Churn Risk Analysis

Customers were classified using their existing churn scores.

| Risk Category | Customers | Observed Churn Rate |
|---|---:|---:|
| Low | 3,392 | 4.48% |
| Medium | 855 | 63.27% |
| High | 753 | 97.34% |

**Insight:** Customers in the high-risk category show a substantially higher observed churn rate than those in the low-risk category.

**Business Recommendation:** Prioritize high-risk customers for targeted retention campaigns and monitor medium-risk customers to prevent further churn.

### Customer Support and Churn

| Metric | Result |
|---|---:|
| Escalation Rate | 6.64% |
| Correlation Between Escalation and Churn | 0.29 |
| Average Complaints per Customer | 0.20 |

**Insight:** The positive correlation of 0.29 indicates an association between escalated support cases and customer churn. However, correlation does not establish causation.

**Business Recommendation:** Improve complaint resolution processes, monitor escalated cases, and identify recurring customer service issues.

### Geographical Churn Patterns

The geographical analysis compares churn rates across customer states and regions.

Some of the highest observed churn rates include:

| State / Region | Churn Rate |
|---|---:|
| Pokhara | 48.21% |
| Lalitpur | 40.96% |
| Punjab | 38.06% |
| Kathmandu | 33.33% |
| Telangana | 32.97% |

**Insight:** Churn varies across geographical segments, suggesting that customer retention strategies may need to account for regional differences.

**Business Recommendation:** Investigate regional customer preferences, service availability, and customer experience before implementing location-specific retention strategies.

## 7. Data Visualization & Analysis

The project includes the following visualizations:

- Monthly Customer Churn Trends
- Churn Distribution Across Subscription Plans
- Churn Distribution Across States
- Correlation Heatmap
- Pairwise Relationships Between Numerical and Encoded Features
- Customer Segmentation Based on Churn Risk
- Pivot Table Analysis for Business Performance
- Subscription Plan and Gender Comparison Across Churn Risk Categories

## 8. Technologies Used

- **Python** – Data analysis and processing
- **Pandas & NumPy** – Data manipulation and feature engineering
- **SQLite** – Database storage and SQL operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Analysis and implementation
- **Microsoft Excel** – Raw dataset storage and exploration

## 9. Project Files

| File | Description |
|---|---|
| `Churn_Analysis.ipynb` | Complete Python-based data analysis and visualization |
| `customer_churn_data_raw.xlsx` | Original Excel workbook containing customer, subscription, and support datasets |
| `images/` | Project visualization screenshots |

## 10. Conclusion

This project demonstrates how raw customer data can be transformed into meaningful business insights using Python, SQL, and exploratory data analysis.

The analysis identifies important churn patterns, including higher churn among Basic plan and monthly contract customers, competitor switching as the leading cancellation reason, and a strong observed relationship between churn risk categories and actual customer cancellations.

These findings highlight opportunities for businesses to improve subscription offerings, strengthen customer support, introduce targeted retention strategies, and make informed business decisions.

**The project showcases the practical application of data analytics in solving a real-world business problem and converting data into actionable insights.**

## Visualisations

### Churn by Plan Type
![Churn by Plan Type](images/Churn_by_Plan.png)

### Churn by State
![Churn by State](images/Churn_by_State.png)

### Correlation Matrix HeatMap
![Correlation Matrix HeatMap](images/Correlation_Matrix_HeatMap.png)

### Monthly Churn Trend
![Monthly Churn Trend](images/Monthly_Churn_Trend.png)
