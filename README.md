# Customer Shopping Behavior Analysis

![Customer Behavior Dashboard](customerdashboard.png)

## Overview
An end-to-end analytics project examining 3,900 customer transactions to identify purchasing patterns across demographics, product categories and subscription status. The workflow covers data preparation in Python, business analysis in PostgreSQL and reporting in Power BI.

## Methodology

### 1. Data Preparation (Python, Pandas)
- Performed exploratory analysis to assess data structure and quality
- Standardised column names and treated missing review ratings
- Engineered `age_group` and `purchase_frequency_days` features
- Removed the redundant `promo_code_used` field

### 2. Data Integration (PostgreSQL)
- Loaded the prepared dataset into PostgreSQL using SQLAlchemy

### 3. Business Analysis (SQL)
- Evaluated revenue by gender and age group
- Identified top-rated and most frequently purchased products
- Assessed discount usage, shipping preferences and subscriber spending
- Segmented customers into New, Returning and Loyal groups

### 4. Visualisation (Power BI)
- Designed an interactive dashboard with KPI cards, category and age group charts, and filters

## Key Findings

| Metric | Result |
|---|---|
| Total revenue | ~$233K |
| Average purchase amount | $59.76 |
| Average review rating | 3.75 |
| Leading category | Clothing (~45% of revenue) |
| Subscribed customers | 27% |

## Tech Stack
Python · Pandas · Jupyter Notebook · PostgreSQL · pgAdmin · Power BI
