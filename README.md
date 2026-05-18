# Nigeria Electricity DISCO Analysis (2015 – Q3 2024)

## Overview
This project analyses the electricity distribution performance of Nigeria's 
11 Distribution Companies (DISCOs) from January 2015 to Q3 2024. 
It was built as a capstone project for the Microsoft Elevate AI Developers 
Program (PL-300: Power BI Data Analyst track), delivered by Data Science 
Nigeria in partnership with Microsoft.

## Problem Statement
Nigeria generates far less electricity than it needs, and the burden is not 
shared equally across regions and distribution companies. This dashboard 
explores where the gap is most severe, which DISCOs are improving, and 
what the data reveals about the relationship between metering, energy 
supply, and revenue collection.

## Tools Used
- Microsoft Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (21 measures across 4 groups)
- Microsoft Excel (data extraction)

## Data Source
Nigerian Electricity Regulatory Commission (NERC) — DisCo Monthly 
Performance Reports, 2015–Q3 2024

## Dataset Description
Two CSV files are included:
- `Nigeria_Electricity_DISCO_2015_2024.csv` — Wide format (1,287 rows × 8 columns)
- `Nigeria_Electricity_DISCO_2015_2024_LONG.csv` — Long format (6,411 rows × 4 columns)

### Metrics Covered
- Total Customers
- Metered Customers
- Revenue Collected (₦ Million)
- Energy Billed (GWh)

### DAX Measures Built
- Core base measures (4)
- Derived measures including Metering Rate %, Revenue per Customer, 
  Energy per Customer (6)
- Time intelligence measures including YoY growth for revenue, 
  energy and customers (6)
- Ranking and comparison measures (5)

## Dashboard Pages
1. **Overview** — National picture across all DISCOs with KPI cards, 
   customer growth and energy trend charts
2. **Metering Gap** — Metering rate by DISCO, metered vs unmetered 
   customers, and metering gap trend over time
3. **Revenue & Efficiency** — Revenue per customer, YoY growth, 
   and revenue trend by DISCO
4. **Key Findings** — Written analysis of the most important discoveries 
   from the data

## Key Findings
- **IEDC (Ikeja)** leads all DISCOs in metering rate while **YEDC (Yola)** 
  consistently records the lowest
- Nationally the metering gap shows little meaningful improvement 
  between 2015 and 2024
- Customer growth is outpacing energy supply across all DISCOs
- All DISCOs show upward revenue trends with a notable acceleration 
  after 2020 likely driven by tariff adjustments
- **EKEDC (Eko)** and **IEDC (Ikeja)** generate the highest revenue per 
  customer reflecting their commercial Lagos customer base
- Northern and smaller DISCOs — Yola, Jos, Kaduna — consistently 
  rank lowest across all performance metrics

## Data Limitations
- Based on billing and customer registration data only
- Does not capture actual hours of electricity supply per day
- Revenue figures are in nominal Naira and do not account for inflation
- Generation capacity constraints and customer satisfaction are 
  not reflected in this dataset

## Program
Microsoft Elevate AI Developers Program
Cohort 1 & 2 — PL-300: Power BI Data Analyst Track
Delivered by Data Science Nigeria in partnership with Microsoft
