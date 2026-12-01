# SWYNEX – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on a cleaned Retail Store Sales dataset. The objective is to understand sales performance, identify patterns and trends, analyse customer purchasing behaviour across different categories and payment methods, and investigate potential outliers.

## Dataset Information
- Dataset: Retail Store Sales
- Total transactions: 12,575
- Number of columns: 11
- Source: Cleaned dataset prepared during SWYNEX Task 1.

## Tools Used
- Microsoft Excel
- PivotTables
- PivotCharts
- Excel formulas and statistical functions

## Analysis Performed

### 1. Descriptive Statistics
Calculated the following statistical measures for Total Spent:
- Mean
- Median
- Minimum
- Maximum
- Standard Deviation

### 2. Category-wise Sales Analysis
Compared total sales, transaction counts and average transaction values across product categories.

### 3. Payment Method Analysis
Analysed transaction counts, total sales and average transaction values for:
- Cash
- Credit Card
- Digital Wallet

### 4. Location-wise Sales Analysis
Compared online and in-store sales based on transaction count, total sales and average transaction value.

### 5. Time-based Sales Analysis
- Annual sales comparison from 2022 to 2025.
- Monthly sales trends for 2022, 2023 and 2024.

### 6. Outlier Detection
Applied the Interquartile Range (IQR) method to identify potential outliers in transaction values.

- Q1: 51
- Q3: 192
- IQR: 141
- Lower boundary: -160.5
- Upper boundary: 403.5
- Potential upper outliers: 60

The 60 identified transactions had a Total Spent value of 410. Their price and quantity calculations were consistent (41 × 10 = 410). These transactions were retained after investigation.

## Key Findings
1. Butchers recorded the highest category-wise sales at 208,118.
2. Milk Products recorded the lowest category-wise sales at 180,112.
3. Cash recorded the highest transaction count and total sales among payment methods.
4. Online sales were slightly higher than in-store sales.
5. 2024 recorded the highest annual sales among the complete years analysed.
6. Monthly sales fluctuated across 2022–2024 without a consistent upward or downward pattern.
7. The IQR method identified 60 potential upper outliers, which were investigated and retained because their calculations were consistent.

## Visualizations
The Excel workbook includes:
- Annual Sales Comparison (2022–2025) – Column Chart
- Monthly Sales Trend by Year (2022–2024) – Line Chart

## Files Included
- `SWYNEX_Retail_Sales_EDA.xlsx` – Excel workbook containing the cleaned dataset, statistical analysis, PivotTables, charts and written insights.

## Conclusion
The EDA process helped identify important sales patterns, category performance differences, payment method trends, location-based sales variations and potential outliers. The analysis provided a clearer understanding of the retail sales dataset through statistical calculations and visualizations.

**Task:** SWYNEX Task 2 – Exploratory Data Analysis (EDA)
