# 🚗 Automotive Market & Sales Intelligence Dashboard

## 📌 Project Overview

An end-to-end Business Intelligence project developed in Power BI, analyzing 100,000 vehicle listings across 175 raw attributes to understand sales velocity, dealer channel performance, financing patterns and vehicle pricing trends.

## 🛠️ Tools Used

- Power BI
- Power Query (M)
- DAX

## 📊 Dashboard Preview

### Dashboard 1: Executive Sales & Inventory Overview

![Executive Sales and Inventory Overview](Screenshot%202026-12-15%20195033.png)

### Dashboard 2: Dealer, Channel & Pricing Performance

![Dealer, Channel and Pricing Performance](Screenshot%202026-12-15%20195050.png)

## 🎥 Project Video Walkthrough

[Watch the Automotive Dashboard Walkthrough](Video%20Project.mp4)

The video demonstrates interactive slicers and dashboard navigation across both report pages.

## 🔄 Data Preparation & Modeling

### 1. Schema Auditing & ETL

- Audited 175 raw columns using Power Query functions including Table.Profile and Table.SelectColumns.
- Selected 29 core business attributes for analytical reporting.
- Reduced unnecessary columns while preserving relevant business data.

### 2. Data Cleaning & Transformation

- Standardized text values using Text.Proper and Text.Trim.
- Handled duplicate records using listing_id.
- Converted technical errors into null values where appropriate.
- Preserved active unsold inventory (50K listings) alongside completed sales (35K vehicles).

### 3. DAX Measures & KPI Development

Created a dedicated `_Measures` table to organize DAX calculations and business KPIs.

| KPI | Value |
|---|---:|
| Total Listings | 100K |
| Sold Cars | 35K |
| Active Inventory | 50K |
| Total Revenue | $602M |
| Average Selling Price | $18.8K |
| Average Discount | $1.2K |
| Average Days to Sale | 19.1 days |

## 🔍 Key Business Insights

### 1. Product Mix Analysis

- Petrol and automatic vehicles lead their respective categories in unit volume.
- SUVs account for 36.6% of total sales.
- Sedans represent 22.8% of total sales.
- Together, SUVs and sedans account for nearly 60% of total vehicle sales.

### 2. Dealer Channel & Financing Analysis

- Authorized dealers generate the highest revenue share among the analyzed dealer channels.
- Auto loans account for 30.4% of the analyzed financing methods.
- Cash payments represent 19.9%.
- Auto loans and cash are the leading financing methods in the analysis.

### 3. Condition-Based Pricing Analysis

Average vehicle selling prices vary significantly across condition grades:

- Grade A: Approximately $32K
- Grade B: Approximately $17K
- Grade E: Approximately $2.5K

The analysis highlights the relationship between vehicle condition and selling price, providing useful pricing benchmarks for trade-in evaluations.

## 🎯 Project Outcome

Developed an interactive Power BI dashboard to analyze automotive sales performance, inventory distribution, dealer channels, financing methods and vehicle pricing.

The project covers the complete Business Intelligence workflow, from raw data profiling and transformation to DAX measure development, interactive dashboard design and business insight generation.
