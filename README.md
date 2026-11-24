# BrightCoffee-Case-Study
# ☕ BrightCoffee Shop Data Analysis

## 1. Project Overview

The **BrightCoffee Shop Case Study** is a data analytics project focused on analysing coffee shop transaction data to evaluate sales performance, revenue trends, product performance and purchasing patterns.

The project involves working with a dataset containing **149,116 transaction records**. The objective is to transform raw transactional data into meaningful business information through data cleaning, transformation, analysis and visualisation.

Using a combination of SQL, Databricks, Microsoft Excel, Power BI, Looker Studio and Lovable, the project explores different aspects of the coffee shop's operations to identify trends, uncover insights and support data-driven business decisions.

The project follows an end-to-end data analytics approach, from understanding business requirements and preparing the data to analysing results and communicating findings through interactive dashboards and visual reports.

---

## 2. Business Objective

The primary objective of this case study is to investigate the coffee shop's transactional data to understand its overall business performance and identify opportunities for improvement.

The analysis focuses on answering the following business questions:

- Which products generate the highest sales volumes and revenue?
- Which product categories contribute the most to overall revenue?
- How does revenue change from month to month?
- Which store location generates the highest revenue?
- What are the busiest periods of the day?
- Which days of the week generate the highest sales?
- How does purchasing activity vary across different time periods?
- Are the most frequently purchased products also the highest revenue-generating products?
- What business opportunities can be identified from the analysis?

---

## 3. Dataset Overview

The project uses a coffee shop transactional dataset containing **149,116 records** covering January to June 2023.

The dataset includes information relating to:

- Transaction dates and times
- Transaction identifiers
- Product names and categories
- Product types
- Quantity purchased
- Unit prices
- Total transaction amounts
- Store identifiers and locations

**Data Source:** `brightcoffee.default.shop_analysis`

The dataset provides an opportunity to investigate sales performance at different levels, including individual products, product categories, store locations and time periods.

---

## 4. Tools and Technologies

The project uses several tools throughout the data analytics process, each serving a different purpose.

| Tool | Application |
|---|---|
| Databricks | Data exploration, cleaning, transformation and SQL analysis |
| SQL | Data manipulation, querying, calculations and analysis |
| Microsoft Excel | Data inspection, analysis, calculations and supporting visualisations |
| Power BI | Developing interactive dashboards and visualising business performance |
| Looker Studio | Creating interactive reports and exploring business metrics |
| Lovable | Developing an interactive, web-based business analytics dashboard |

---

## 5. Data Analytics Process

The project follows a structured data analytics workflow, moving from understanding the business requirements to preparing the data, conducting analysis and interpreting the results.

### Step 1: Understanding Business Requirements

The first stage involved understanding the business objectives and identifying the information needed to evaluate the coffee shop's performance.

Key areas of interest included sales, revenue, product performance, store performance and transaction activity.

Business questions were developed to guide the investigation and ensure that the analysis addressed relevant business needs.

### Step 2: Data Inspection and Exploration

The raw dataset was loaded into Databricks and explored to understand its structure, available columns and data types.

The initial exploration involved:

- Reviewing the dataset structure and available records.
- Examining column names and data types.
- Identifying fields relevant to sales and revenue analysis.
- Reviewing transaction dates and time formats.
- Examining product and store information.
- Identifying potential data quality issues.

This stage helped establish the necessary data preparation and transformation requirements.

### Step 3: Data Cleaning and Transformation

Data cleaning and transformation were performed using SQL in Databricks to prepare the dataset for analysis.

The process involved:

- Reviewing and preparing the available data fields.
- Working with transaction date and time values.
- Extracting relevant date components for time-based analysis.
- Creating additional fields to support monthly and daily comparisons.
- Preparing transaction time fields for further analysis.
- Organising sales-related information.
- Structuring the data for aggregation and analytical queries.

These transformations provided a consistent foundation for conducting the analysis and answering the business questions.

### Step 4: SQL Analysis

SQL was used to investigate the dataset, calculate business metrics and identify patterns in the coffee shop's performance.

Different SQL techniques were applied, including:

- Aggregate functions such as `SUM()`, `COUNT()` and `AVG()`.
- Filtering records using `WHERE`.
- Grouping data using `GROUP BY`.
- Sorting results using `ORDER BY`.
- Conditional calculations using `CASE WHEN`.
- Common Table Expressions (CTEs) to organise queries into manageable steps.
- Date and time functions for time-based analysis.

The analysis focused on product performance, revenue generation, transaction volumes, store performance and purchasing patterns.

### Step 5: Time-Based Analysis

An important part of the project involved investigating how transaction activity varied throughout the day, week and month.

Three-hour time intervals were used to group transactions into broader periods. This made it easier to compare transaction volumes and revenue across different times of the day.

Monthly and daily comparisons were also conducted to investigate changes in sales performance and identify periods of increased or decreased activity.

### Step 6: Data Visualisation and Dashboard Development

Different visualisation and business intelligence tools are being used to communicate the findings of the analysis.

**Microsoft Excel** is used for supporting data analysis, calculations and visualisation.

**Power BI** is used to develop interactive dashboards that allow users to explore business performance through KPIs, charts and filters.

**Looker Studio** is used to create visual reports that communicate important business metrics and trends.

**Lovable** is used to develop a web-based interactive dashboard that presents the analytical findings in an accessible and engaging format.

The visualisations focus on revenue performance, product sales, store comparisons and time-based purchasing patterns.

### Step 7: Interpreting Results and Identifying Insights

The results from the analysis are examined to identify meaningful patterns and trends that relate to the original business questions.

Rather than simply presenting numerical results, the focus is on understanding what the findings reveal about the coffee shop's operations.

This includes identifying high-performing products and categories, comparing revenue across store locations, understanding peak transaction periods and examining monthly sales performance.

The findings provide a basis for identifying business opportunities and supporting informed decision-making.

---

## 6. Key Business Findings

The initial analysis of the dataset revealed several interesting findings:

**Overall Performance**
- Total revenue: $698,812.33
- Total transactions: 149,116
- Total quantity sold: 214,470
- Number of product categories: 9
- Highest single transaction amount: $360

**Monthly Revenue Performance**

June recorded the highest revenue at $166,485.88, followed by May at $156,727.76. January recorded the lowest revenue at $81,677.74.

**Store Performance**

Hell's Kitchen generated the highest revenue at $236,511.17, followed by Astoria at $232,243.91 and Lower Manhattan at $230,057.25.

**Product Category Performance**

Coffee was the leading revenue-generating category, contributing $269,952.45, followed by Tea at $196,405.95.

**Transaction Activity**

The 09:00–11:59 time interval recorded the highest transaction volume, with 46,075 transactions. This highlights the importance of understanding peak operating periods.

These findings provide an initial overview of the business and form the basis for further investigation through the different analytical tools.

---

## 7. Skills Demonstrated

This case study demonstrates the practical application of data analytics skills, including:

- Data cleaning and preparation
- Data transformation
- SQL querying and analysis
- Databricks
- Aggregate functions and CTEs
- Exploratory data analysis
- Date and time manipulation
- Time-based analysis
- Sales and revenue analysis
- Product and store performance analysis
- Business question development
- Identifying patterns and trends
- Data visualisation
- Interactive dashboard development
- Interpreting data for business decision-making

---

## 8. Project Outcome

The BrightCoffee case study demonstrates how raw transactional data can be transformed into meaningful business information through a structured data analytics process.

By combining data preparation, SQL analysis, data visualisation and interactive dashboard development, the project provides a deeper understanding of the coffee shop's sales performance, product demand, revenue generation and transaction patterns.

Working with multiple analytical and visualisation tools also provides practical experience in selecting appropriate technologies for different stages of a data analytics project.

Ultimately, the project highlights the importance of using data to uncover business insights, understand operational performance and support informed, data-driven decisions.

---

## 9. Project Links

**Lovable Interactive Dashboard:** https://id-preview--b7956e74-ef63-432b-9fec-668e6b9ecc85.lovable.app/?__lovable_receipt=mat_66hc9dd5fs8nebdpv3df6t7yvm

---

## Author

**Boitumelo Tsotetsi**

Aspiring Data Analyst

