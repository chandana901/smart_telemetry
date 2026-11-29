# Customer Data Analysis – Smart Telemetry

**An end-to-end data analytics project using SQL and Python to understand customer behaviour, platform usage, and data consumption patterns.**

## 1. Project Overview

Customer Data Analysis – Smart Telemetry is a data analytics project that explores customer information to identify useful business insights.

The project analyzes a dataset containing **100 customer records** across different locations, platforms, usage hours, data consumption levels, and customer statuses.

Using SQL-based queries and Python data analysis, the project answers important business questions and presents the findings through visualizations and statistical analysis.

The main objective is to understand how customers use the platform and identify patterns that can help improve customer engagement and business decisions.

## 2. Business Problems

The analysis focuses on answering the following questions:

1. How many customers are active and inactive?
2. How are customers distributed across Mobile App and Web App platforms?
3. Which locations have the highest number of customers?
4. What are the minimum, maximum, average, and median usage hours and data consumption?
5. What is the relationship between customer usage hours and data consumption?

## 3. Dataset Description

The project uses the Excel dataset `smart_telemetry_100_customers.xlsx`.

**Dataset details:**

| Description | Value |
|---|---:|
| Total customer records | 100 |
| Total columns | 7 |
| Unique locations | 22 |
| Platforms | 2 |
| Customer statuses | 2 |

### Dataset Columns

| Column | Description |
|---|---|
| Customer_ID | Unique customer identification number |
| Customer_Name | Name of the customer |
| Location | Customer's city |
| Platform | Mobile App or Web App |
| Usage_Hours | Recorded customer usage hours |
| Data_Usage_MB | Data consumption in megabytes |
| Status | Active or Inactive |

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| SQL | Writing queries for business analysis |
| Python | Data analysis and processing |
| Pandas | Loading and manipulating dataset |
| NumPy | Numerical calculations |
| Matplotlib | Creating charts and visualizations |
| Seaborn | Statistical data visualization |
| SciPy | Statistical analysis and correlation |

## 5. Project Workflow

The project follows these major steps:

1. **Data Understanding:** Examined the dataset structure, columns, and records.
2. **Data Quality Assessment:** Checked missing values, duplicate records, inconsistent categories, negative values, and outliers.
3. **Data Analysis:** Applied SQL query logic and Python calculations to answer the business questions.
4. **Data Visualization:** Presented the analysis using charts and graphical representations.
5. **Insight Generation:** Interpreted the results and identified possible business improvements.

## 6. Data Quality Assessment

The dataset was checked before performing the analysis.

| Quality Check | Result |
|---|---|
| Missing values | 0 |
| Duplicate customer IDs | 0 |
| Duplicate records | 0 |
| Negative usage values | None |
| Inconsistent platform values | None found |
| Inconsistent status values | None found |
| Extreme outliers | None detected |

**Result:** The dataset was found to be clean and complete. No data-cleaning operations were required.

## 7. Key Analysis Results

### Customer Status Analysis

- Total customers: 100
- Active customers: 72 (72%)
- Inactive customers: 28 (28%)

### Platform Analysis

- Mobile App users: 50
- Web App users: 50

The dataset shows an equal distribution between the two platforms.

### Location Analysis

- Total unique locations: 22
- Hyderabad: 12 customers
- Kolkata: 11 customers
- Chennai: 9 customers

Hyderabad has the highest customer count in the dataset.

### Usage and Data Consumption Analysis

| Metric | Usage Hours | Data Usage |
|---|---:|---:|
| Minimum | 2 | 95 MB |
| Maximum | 8 | 590 MB |
| Average | 5 | 324.5 MB |
| Median | 5 | 325 MB |

### Correlation Analysis

The Pearson correlation coefficient between usage hours and data consumption is approximately **0.9994**.

This indicates a very strong positive linear relationship in the analyzed dataset: customers with higher usage hours generally have higher data consumption.

## 8. Business Insights and Recommendations

Based on the analysis, the following recommendations were identified:

- **Improve Customer Engagement:** Focus on the 28% inactive customer segment through suitable engagement activities.
- **Support Both Platforms:** Maintain a balanced experience across Mobile App and Web App.
- **Strengthen Regional Reach:** Explore opportunities in locations with lower customer representation.
- **Consider Usage-Based Plans:** Use consumption patterns to evaluate suitable data plans.
- **Monitor Usage Patterns:** Track changes in customer usage to identify possible reductions in engagement.

These are recommendations based on the analyzed dataset, not measured business outcomes.

## 9. Important Project Limitations

- The dataset contains only 100 customer records, so the findings should not automatically be generalized to a larger customer population.
- The dataset does not contain a year or date column. Therefore, year-wise usage comparisons cannot be performed.
- SQL queries and SQL logic are documented and simulated against the dataset structure; the report does not establish a live database deployment.
- Correlation indicates a relationship between two variables, not proof that one causes the other.

## 10. Conclusion

This project demonstrates how SQL and Python can be used together to analyze customer data and generate meaningful insights.

The analysis identifies customer engagement levels, platform distribution, location-wise performance, usage patterns, and the relationship between usage hours and data consumption.

It also demonstrates important data analytics skills, including data inspection, data quality assessment, SQL querying, Python-based analysis, statistical interpretation, and data visualization.

## 11. Project Category

**Domain:** Data Analytics  
**Project Type:** End-to-End Data Analysis  
**Technologies:** SQL and Python  
**Focus Areas:** Data Analysis, Exploratory Data Analysis (EDA), Statistical Analysis, Data Visualization

---

**Project:** Customer Data Analysis – Smart Telemetry  
**Purpose:** Turning customer data into meaningful business insights.
