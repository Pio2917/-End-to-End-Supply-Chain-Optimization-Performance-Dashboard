🚀 End-to-End Supply Chain Optimization & Performance Dashboard

This project demonstrates the complete data analysis lifecycle, from Python-based ETL and statistical modeling to the final delivery of an interactive Power BI performance dashboard for executive decision-making.

Goal: Identify key operational bottlenecks, optimize logistics costs, and measure supplier reliability to drive strategic improvements in the global supply chain.

Analyst: Stephen Chinenye Anyalewechi | www.linkedin.com/in/stephen-anyalewechi

🛠️ Technology Stack

The table below shows the technical skills demonstrated across the project's lifecycle:

| Phase | Tools Used | Skills Demonstrated |
| :--- | :--- | :--- |
| **Data Engineering & Analysis** | **Python**, **Pandas**, **Seaborn** (for Visualization), **Scikit-learn** (for modeling), **Jupyter Notebook** | ETL, Data Cleaning, Feature Engineering, Regression Analysis, Statistical Modeling. |
| **Business Intelligence** | **Power BI Desktop**, **Power Query (M)**, **DAX** | Data Modeling, Custom KPI Creation, Data Visualization, Performance Dashboards. |


🐍 Phase 1: Python-Driven ETL & Predictive Analysis

The initial phase involved advanced data preparation and statistical analysis to uncover relationships hidden in the raw data.

Key Python Outcomes (See Supply Chain Optimisation and Performance Analysis.ipynb):

Data Cleaning & Feature Engineering: Handled missing values, standardized categorical data, and engineered high-value features such as Profit Margin (%) and Lead time category (Fast, Medium, Slow).

Statistical Modeling: A Linear Regression Model was built to analyze the correlation between logistics variables (e.g., Shipping costs, Lead times) and the key business outcome (Revenue generated). This validated which inputs are the most critical drivers of financial performance.

Data Output: The cleaned and modeled data was exported to supply_chain_data_cleaned.csv for seamless ingestion into Power BI.

📊 Phase 2: Power BI Modeling and Actionable KPIs

The cleaned data was modeled in Power BI to create targeted, actionable visualizations.

Core DAX Measures (Demonstrated Analytical Depth)

This table shows the complex DAX and modeling logic that powers the final report:

| Metric Type | Example DAX Formula / Query Step | Business Insight |
| :--- | :--- | :--- |
| **Cost Efficiency** | `Avg Cost per Product = DIVIDE(SUM([Shipping costs]), SUM([Number of products sold]))` | Benchmarks carrier and route profitability by showing the true cost per unit shipped. |
| **Risk Quantification** | `Total Revenue from Slow Shipments = CALCULATE(SUM([Revenue generated]), 'Data'[Lead time category] = "Slow")` | Quantifies the specific revenue amount tied up in underperforming (slow) logistics streams. |
| **Operational Bottleneck** | **Volume vs. Speed Scatter Chart** | Plots total volume against average lead time to instantly identify high-demand products that are slow to fulfill, prioritizing intervention. |
| **Quality Control** | **Supplier Defect Rate Scorecard** | Ranks suppliers by average defect rates to inform procurement strategy and quality risk management. |


Dashboard Pages (Actionable Insights):

Executive Summary: High-level performance and a Logistics Efficiency Scatter Chart (Volume vs. Lead Time).

Logistics & Velocity Deep Dive: Detailed scorecards comparing Carriers, Routes, and Transportation Modes based on speed and cost.

Inventory and Production Insights: Focus on Supplier Quality and Defect Rates for risk management.

🌐 Next Steps: View and Interact

To fully appreciate the scope of this project, download and review the files:

Code Analysis: Open Supply Chain Optimisation and Performance Analysis.ipynb to see the Python cleaning and statistical modeling process.

Final Dashboard: Open SUPPLY CHAIN POWER BI DASHBOARD.pbix in Power BI Desktop to interact with the visualizations and review the DAX data model.
