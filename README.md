# Retail & FMCG Analytics Platform

## Overview

An end-to-end Retail, FMCG, Customer and Marketing Analytics Platform developed using Python, SQL-style analytics, Business Intelligence principles, and Retail Measurement concepts.

This platform demonstrates how modern analytics can be applied to retail sales data to enable data-driven decision-making through customer analytics, demand forecasting, marketing analytics, retail measurement, and AI-powered business insights.

The project simulates real-world Retail and FMCG analytics use cases inspired by Retail Measurement Services (RMS), omnichannel analytics, category management, sales forecasting, and business performance monitoring.

---

## Portfolio Highlights

- End-to-End Retail Analytics Platform
- FMCG Analytics Use Cases
- Marketing Analytics & KPI Monitoring
- Demand Forecasting & Trend Analysis
- Customer Analytics & Churn Monitoring
- AI Powered Retail Insights
- Power BI Dashboard Integration
- Production Ready Python Scripts
- NIQ/RMS Inspired Retail Measurement Framework

---

## Key Capabilities

### Retail Analytics
- Sales Performance Analytics
- Product Performance Analytics
- Store Performance Analytics
- Category Analytics
- Revenue Analytics
- Profitability Analytics

### Customer Analytics
- RFM Segmentation
- Customer Behavior Analytics
- Customer Churn Analytics
- Customer Retention Monitoring

### Forecasting Analytics
- Demand Forecasting
- Inventory Planning Support
- Seasonal Trend Analysis
- Forecast Performance Monitoring

### Marketing Analytics
- Product Performance Analytics
- Category Performance Analytics
- Marketing ROI Analytics
- Product Mix Analytics
- Consumer Purchase Behavior Analytics
- Marketing KPI Monitoring

### AI Powered Analytics
- AI Retail Insights
- Automated KPI Analysis
- Business Recommendations
- Executive Decision Support

### Retail Measurement Analytics
- Market Measurement
- Store Performance Monitoring
- Promotion Effectiveness
- Category Performance Analysis
- Pricing Analytics
- Omnichannel Retail Analytics

---

## Business Objectives

This platform answers key business questions such as:

- Which products generate the highest revenue?
- Which categories contribute most to total sales?
- Which stores are top performers?
- Which products require demand forecasting?
- How can customer churn be reduced?
- What are the primary drivers of retail revenue?
- How effective are marketing activities?
- How can AI assist retail decision-making?

---

## Project Roadmap

### Phase 1 – Retail Data Exploration ✅
- Data Profiling
- Data Quality Assessment
- Descriptive Analytics

### Phase 2 – Retail Data Cleaning & Preparation ✅
- Data Standardization
- Data Validation
- Business Rule Implementation

### Phase 3 – Executive Dashboard Data Preparation ✅
- KPI Dataset Creation
- Dashboard Data Model
- Aggregated Summary Tables

### Phase 4 – Customer Segmentation (RFM) ✅
- Recency Analysis
- Frequency Analysis
- Monetary Analysis
- Customer Segmentation

### Phase 5 – Customer Churn Analytics ✅
- Churn Identification
- Customer Risk Assessment
- Retention Insights

### Phase 6 – Demand Forecasting ✅
- Sales Forecasting
- Trend Analysis
- Forecast Performance Monitoring

### Phase 7 – AI Retail Insights ✅
- AI Driven Business Insights
- KPI Monitoring
- Retail Recommendations

### Phase 8 – Marketing Analytics ✅
- Product Performance Analytics
- Category Performance Analytics
- Store Performance Analytics
- Marketing ROI Analytics
- Product Mix Analytics
- Consumer Purchase Behavior Analytics

### Phase 9 – A/B Testing & Promotion Analytics ✅
- Test vs Control Analysis
- Promotion Lift Analytics
- Revenue Uplift Analysis
- Conversion Analytics
- Statistical Significance Testing

### Phase 10 – Budget Forecasting & Business Planning ✅
- Revenue Forecasting
- Budget Forecasting
- Variance Analysis
- Scenario Modelling
- Strategic Planning Analytics

### Phase 11 - Retail Measurement Analytics ✅

- Canada RMS Lakehouse
- StoreMaster Generation
- Retail Universe Estimation
- Sample Design
- Projection Factors
- Store Weighting
- Numeric Distribution
- Weighted Distribution
- ACV Analytics
- Share Change Analytics
- Weekly RMS Mart
- Executive KPI Layer

---

## Generated Analytics Outputs

### Customer Analytics
- rfm_customer_segmentation.csv
- rfm_segment_summary.csv
- churn_analysis.csv
- churn_summary.csv

### Forecasting Analytics
- demand_forecast.csv
- forecast_summary.csv

### Dashboard Analytics
- kpi_summary.csv
- monthly_sales.csv

### Retail Performance Analytics
- category_summary.csv
- product_summary.csv
- store_summary.csv

### Marketing Analytics
- marketing_category_summary.csv
- marketing_product_summary.csv
- marketing_store_summary.csv
- marketing_roi.csv
- marketing_kpi_summary.csv

---

## Technology Stack

### Programming
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

### Analytics
- RFM Analytics
- Forecasting Analytics
- Marketing Analytics
- Retail Measurement Analytics

### Reporting
- Power BI
- CSV Reporting
- Executive KPI Dashboards

### AI
- AI Assisted Business Insights
- Retail Recommendation Engine

---
## Repository Structure

```text

Retail-Analytics-Platform/
│
├── data/
│   ├── raw/
│   ├── processed/
│   │   ├── category_summary.csv
│   │   ├── churn_analysis.csv
│   │   ├── churn_summary.csv
│   │   ├── demand_forecast.csv
│   │   ├── forecast_summary.csv
│   │   ├── kpi_summary.csv
│   │   ├── monthly_sales.csv
│   │   ├── product_summary.csv
│   │   ├── rfm_customer_segmentation.csv
│   │   ├── rfm_segment_summary.csv
│   │   ├── store_summary.csv
│   │   ├── marketing_category_summary.csv
│   │   ├── marketing_product_summary.csv
│   │   ├── marketing_store_summary.csv
│   │   ├── marketing_roi.csv
│   │   └── marketing_kpi_summary.csv
│   │
│   └── sample_data/
│       └── retail_sales.csv
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Retail_EDA_Clean.ipynb
│   ├── 03_Executive_Dashboard_Data_Prep.ipynb
│   ├── 04_Customer_Segmentation_RFM.ipynb
│   ├── 05_Customer_Churn_Analytics.ipynb
│   ├── 06_Demand_Forecasting.ipynb
│   ├── 07_AI_Retail_Insights.ipynb
│   ├── 08_Marketing_Analytics.ipynb
│   ├── 09_AB_Testing.ipynb
│   ├── 10_Budget_Forecasting.ipynb
│   ├── 11_Retail_Measurement_Analytics.ipynb
│   └── Retail Analytics Agent.ipynb
│
├── Scripts/
│   ├── 01_Data_Exploration.py
│   ├── 02_Retail_EDA_Clean.py
│   ├── 03_Executive_Dashboard_Data_Prep.py
│   ├── 04_Customer_Segmentation_RFM.py
│   ├── 05_Customer_Churn_Analytics.py
│   ├── 06_Demand_Forecasting.py
│   ├── 07_AI_Retail_Insights.py
│   ├── 08_Marketing_Analytics.py
│   ├── 09_AB_Testing.py
│   ├── 10_Budget_Forecasting.py
│   └── 11_Retail_Measurement_Analytics.py
│
├── powerBI/
│
├── docs/
│
├── screenshots/
│
├── src/
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```
---

## Project Progress Snapshot

| Phase | Module | Status |
|---------|---------|---------|
| Phase 1 | Data Exploration | ✅ Completed |
| Phase 2 | Data Cleaning & EDA | ✅ Completed |
| Phase 3 | Executive Dashboard Data Prep | ✅ Completed |
| Phase 4 | Customer Segmentation (RFM) | ✅ Completed |
| Phase 5 | Customer Churn Analytics | ✅ Completed |
| Phase 6 | Demand Forecasting | ✅ Completed |
| Phase 7 | AI Retail Insights | ✅ Completed |
| Phase 8 | Marketing Analytics | ✅ Completed |
| Phase 9 | A/B Testing & Promotion Analytics | ✅ Completed |
| Phase 10 | Budget Forecasting & Business Planning | ✅ Completed |
| Phase 11 | Retail Measurement Analytics | ✅ Completed |

---

## Future Enhancements

- RMS Enterprise Platform
- Retail AI Copilot
- Executive Decision Intelligence Layer

---

## Author

Umesh Zure

Retail Analytics | Marketing Analytics | Business Analytics | Banking Analytics | Data Science | AI-Powered Analytics
