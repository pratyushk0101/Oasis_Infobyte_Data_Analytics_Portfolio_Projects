# Retail Sales EDA:

# Project Overview:

This project presents an end-to-end Exploratory Data Analysis (EDA) of retail sales data with the objective of uncovering sales trends, product performance, and actionable business insights.
The analysis focuses on retail sales behavior over time, product and category performance, and supplier contribution, supported by professional visualizations and an executive summary report.

# Objectives:

Perform data cleaning and preparation for accurate analysis

Analyze retail sales trends using time-series techniques

Evaluate product, category, and supplier performance

Generate meaningful visualizations for business decision-making

Provide actionable recommendations based on analytical findings

# Dataset:

Source: Retail Sales Dataset

Granularity: Monthly sales records

Key Attributes:

Year, Month

Supplier

Item Code & Description

Item Type (Category)

Retail Sales

Warehouse Sales

Retail Transfers

# Data Preparation:

Removed duplicate records

Handled missing values in categorical and numerical fields

Converted Year & Month into a unified Date field

Standardized numeric columns for analysis

Created derived metrics such as:

Total Sales

Retail-only Sales

# Analysis Performed:
# 1️. Descriptive Statistics:

Central tendency and dispersion of sales values

Overall sales contribution by retail vs warehouse

# 2️. Time Series Analysis:

Monthly sales trends

Identification of seasonal patterns

# 3️. Product & Category Analysis:

Top-performing products by sales value

Category-wise contribution to total revenue

Concentration analysis using grouped categories

# 4️. Supplier Analysis:

Top suppliers by total sales

Supplier contribution distribution

# Visualizations:

The project includes professionally designed visualizations such as:

Monthly total sales trend

Retail vs warehouse sales comparison

Top products by combined sales

Sales share by item type (donut chart)

Supplier-wise sales comparison

Correlation heatmap of numerical features

All visual assets are stored in the /visuals directory.

# Executive Report:

An executive-level PDF report is included, summarizing:

Key metrics

Visual insights

High-level findings

Business recommendations

# Location:

reports/Retail_Sales_Executive_Report.pdf

# Project Structure:
Retail-Sales-EDA-Professional/
│
├── data/
│   ├── retail_sales_cleaned.csv
│   ├── monthly_sales.csv
│   ├── top_items.csv
│   ├── top_types.csv
│   └── top_suppliers.csv
│
├── visuals/
│   ├── monthly_total_sales.png
│   ├── top_products.png
│   ├── item_type_share_donut.png
│   └── supplier_analysis.png
│
├── notebook/
│   └── Retail_Sales_EDA.ipynb
│
├── reports/
│   └── Retail_Sales_Executive_Report.pdf
│
├── README.md
└── requirements.txt

# Key Insights:

Retail sales are highly concentrated in a few top-performing products

Seasonal trends significantly impact monthly sales volume

A small number of categories contribute the majority of revenue

Supplier performance varies widely, indicating opportunities for optimization

# Business Recommendations:

Prioritize inventory planning for top-performing SKUs

Align procurement cycles with peak demand months

Optimize supplier partnerships based on sales contribution

Regularly monitor category performance to reduce overstock and stockouts

# Tools & Technologies:

Python

Pandas & NumPy

Matplotlib

Jupyter Notebook

# How to Run:
pip install -r requirements.txt
jupyter notebook notebook/Retail_Sales_EDA.ipynb

# Author:

Pratyush Kumar
Data Analytics Portfolio Project
