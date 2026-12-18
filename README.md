🚗 Automotive Market & Sales Intelligence Dashboard (Power BI)


📌 Project Overview

An end-to-end Business Intelligence solution analyzing 100,000+ vehicle listings across 175 attributes to uncover sales velocity, dealer channel performance, and vehicle depreciation insights.

🖼️ Dashboard Previews


Page 1: Executive Sales & Inventory Overview


Page 2: Dealer, Channel & Pricing Performance

🎥 Live Walkthrough: Click Video Project.mp4 in the file list above to watch the interactive multi-page slicer demo.

🛠️ Data Engineering & Modeling Workflow

• Schema Auditing & ETL (Power Query M): Audited 175 raw columns using Table.Profile and Table.SelectColumns to isolate 29 core business attributes, reducing memory footprint while preserving data integrity.
• Zero-Data-Loss Cleaning: Standardized text casing (Text.Proper, Text.Trim), deduplicated listing_id records, and converted technical errors to null so active unsold inventory (50K listings) remained intact alongside completed sales (35K vehicles).
• Dedicated DAX Measures (_Measures): Built centralized KPIs tracking Total Listings (100K), Sold Cars (35K), Active Inventory (50K), Total Revenue ($602M), Avg Selling Price ($18.8K), Avg Discount ($1.2K), and Avg Days to Sale (19.1 days).

💡 Key Business Insights

1. Product Mix: Petrol and Automatic vehicles drive the highest unit volume; SUVs (36.6%) and Sedans (22.8%) account for nearly 60% of total sales.
2. Channel & Financing: Authorized Dealers generate the highest revenue share, while Auto Loans (30.4%) and Cash (19.9%) lead buyer financing.
3. Condition-Based Pricing: Vehicle resale value drops sharply by condition grade—from ~$32K (Grade A) down to ~$17K (Grade B) and ~$2.5K (Grade E)—providing clear pricing benchmarks for trade-ins.
