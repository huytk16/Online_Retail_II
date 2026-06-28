# Customer Analytics & Business Intelligence: Online Retail II

An end-to-end Customer Analytics and Business Intelligence project aimed at optimizing Customer Lifetime Value (LTV), performing RFM Customer Segmentation, analyzing Cohort Retention patterns, and establishing an Executive BI Dashboard for an online B2B wholesale enterprise.

---

## 📌 Project Overview

This project utilizes the **Online Retail II** dataset from the UCI Machine Learning Repository, capturing all transactions for a UK-based online wholesaler operating between **December 1, 2009, and December 9, 2011**. 

The business operates a B2B model with the following scale:
*   **Total Revenue:** £17.69M
*   **Total Customers:** 5,878 corporate clients
*   **Total Orders:** 36,969 transactions (derived from over 793k cleaned line-item records)
*   **Unique SKUs Distributed:** 4,631 products

---

## 📂 Repository Structure

The project directory is structured according to an industry-standard 8-phase data analytics pipeline:

```text
Online_Retail_II/
├── Data/
│   └── online_retail_II.xlsx                   # Raw transaction dataset (~1.07M rows)
├── docs/                                       # Detailed documentation for the 8-phase pipeline
│   ├── 01-problem-definition/
│   │   └── problem_statement.md                # Business questions, project scope, and target KPIs
│   ├── 02-data-ingestion/
│   │   └── data_source_doc.json                # Ingested schema metadata and raw field definitions
│   ├── 03-eda/
│   │   └── hypothesis_list.md                  # List of business hypotheses formulated for EDA
│   ├── 04-cleaning/
│   │   └── dq_report.json                      # Data quality report and cleaning audit log
│   ├── 05-features/
│   │   └── feature_dictionary.json             # Feature dictionary (RFM, Cohort, Date features)
│   ├── 06-analysis/
│   │   └── analysis_results.json               # Aggregated quantitative findings and model outputs
│   ├── 07-visualization/
│   │   └── dashboard.html                      # Standalone HTML/D3.js interactive dashboard
│   └── 08-recommendations/
│       └── action_plan.md                      # Prioritized recommendations and KPI monitoring framework
├── notebooks/
│   └── online_retail_analysis.ipynb            # Jupyter Notebook with end-to-end Python source code
├── power_bi/
│   ├── dashboard.pbix                          # Interactive Power BI Report (Executive Dashboard)
│   └── dax_measures.txt                        # DAX formula library for KPIs and the Cohort Matrix
├── references/                                 # Theoretical frameworks and domain knowledge guides
│   ├── comprehensive_customer_analytics_summary.md
│   ├── customer_analytics_comprehensive_guide.md
│   ├── Predictive_Analytics_Complete_Notes.md
│   └── Tong_Hop_Kien_Thuc_Prescriptive_Analytics.md
└── README.md                                   # Project documentation (this file)
```

---

## ⚙️ Methodology & Phase-by-Phase Results

### Phase 1: Problem Definition
*   **Core Objective:** Identify high-value customers, uncover growth opportunities, determine product/geographic performance drivers, and assess customer retention dynamics.
*   **Target KPIs:** Total Revenue, Average Order Value (AOV), Recency (R), Frequency (F), Monetary (M), and Month-1 Retention Rate.

### Phase 2: Data Ingestion
*   Raw dataset consists of **1,067,371 rows** across two sheets representing two fiscal years (2009-2010 and 2010-2011).
*   Detailed schema definitions are documented in [data_source_doc.json](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/docs/02-data-ingestion/data_source_doc.json).

### Phase 3: Exploratory Data Analysis (EDA)
Tested five major business hypotheses:
*   `H1 (UK Revenue Concentration)`: Domestic UK market accounts for >80% of total revenue. **Result: Validated (82.93%)**.
*   `H2 (Seasonality)`: Q4 (Oct-Dec) experiences seasonal sales peaks due to holiday buying. **Result: Validated (November is the peak revenue month)**.
*   `H3 (Pareto Principle)`: Approximately 20% of customers drive 80% of the total revenue. **Result: Validated**.
*   `H4 (Cancellations)`: High-value cancellations reflect specific B2B ordering and bulk returning habits.
*   `H5 (LTV Cohort)`: Historical customer cohorts exhibit higher lifetime values and retention compared to newer cohorts.

### Phase 4: Data Cleaning & Quality Control
The raw dataset was subjected to rigorous cleaning rules:
*   Excluded **242,257 records** lacking a valid `Customer ID`.
*   Handled **19,494 canceled orders** (identified by invoice numbers prefixed with `C`).
*   Removed **11,940 duplicate rows** and **71 records** with invalid unit prices (free items or database anomalies $\le 0$).
*   Retained **793,609 clean transactions** (Row retention rate of **74.35%**). Detailed logs are in [dq_report.json](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/docs/04-cleaning/dq_report.json).

### Phase 5: Feature Engineering
Engineered behavioral features from raw transactional logs:
*   Temporal attributes: Transaction hour (`Hour`), day of the week (`DayOfWeek`), and monthly periods (`YearMonth`).
*   **RFM Metrics** (calculated relative to the dataset snapshot date: Dec 10, 2011):
    *   `Recency`: Days elapsed since the customer's last purchase.
    *   `Frequency`: Count of unique, non-canceled invoices.
    *   `Monetary`: Total cumulative spend.
*   Scaled R, F, and M scores to a 1-5 scale to categorize corporate purchasing behavior.

### Phase 6: Advanced Analytics
#### 1. RFM Customer Segmentation
Segmented 5,878 active clients into 8 distinct customer tiers:
*   **Champions (VIP - 25.2%):** 1,482 customers. Bought recently, purchase frequently, and spent the most.
*   **Loyal Customers (20.8%):** 1,221 customers. High purchase frequency and consistent spend.
*   **Need Attention (20.0%):** 1,178 customers. Historic high-spenders who haven't purchased recently.
*   **Lost (8.7%):** 513 customers. Long-dormant accounts with low recurrence.
*   **Recent Customers (7.5%):** 443 customers. Newly acquired clients with initial transactions.
*   **At Risk (6.0%):** 353 customers. Valuable customers showing signs of imminent churn.
*   **Hibernating (5.2%) & Promising (6.6%).**

#### 2. Cohort Retention Analysis
*   Tracked monthly customer retention cohorts over the 24-month horizon.
*   Observed an average Month-1 Retention Rate of **21.2%**, indicating significant early-stage churn that requires immediate onboarding intervention.

### Phase 7: Business Intelligence & Visualizations
Deployed reporting solutions on two front-ends:
1.  **Power BI Dashboard (`dashboard.pbix`):**
    *   Features executive summary cards, dynamic RFM matrix drill-downs, and a custom Cohort Retention heatmap.
    *   Uses optimized DAX measures for real-time aggregation and cohort offset calculations. Formula definitions are stored in [dax_measures.txt](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/power_bi/dax_measures.txt).
2.  **HTML/D3.js Interactive Web Report (`dashboard.html`):** Lightweight dashboard for cross-departmental sharing.

### Phase 8: Prescriptive Actions & Monitoring
Designed strategic business plays tailored to customer segments:
*   **🔴 High Priority (0 - 30 Days):**
    *   Deploy targeted win-back email campaigns with exclusive discount codes to the **At Risk** segment (6.0%).
    *   Launch a dedicated VIP Loyalty Club for **Champions** (25.2%) to drive up Average Order Value (AOV).
    *   Implement an onboarding email sequence (Days 7, 30, and 60) to increase Month-1 retention by 8%.
*   **🟡 Medium Priority (30 - 90 Days):** Pre-build Q4 inventory to mitigate stockouts during the November seasonal peak; run export expansion campaigns focusing on the Netherlands, Germany, and France to mitigate UK geographical concentration risk.
*   **Detailed Recommendation Plan:** Refer to [action_plan.md](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/docs/08-recommendations/action_plan.md).

---

## 📈 Key Business Insights

*   **B2B Purchasing Window:** Procurement activity peaks from Monday to Thursday, specifically between **9:00 AM and 3:00 PM**. Schedule marketing updates and sales outreach within this window to optimize open rates and conversions.
*   **Geographical Risk:** Although operating internationally, **82.93% of revenue** is concentrated in the United Kingdom. Netherlands, Germany, and France represent the strongest growth markets for expansion.
*   **Q4 Seasonal Surge:** Monthly revenue peaks dramatically in Q4, with November acting as the highest-volume month (often doubling the monthly average of Q1-Q2).

---

## 🚀 Getting Started

### 1. Python Analysis (Jupyter Notebook)
To run the exploratory analysis, data cleaning, and RFM calculations:
1.  Ensure you have the required dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`.
2.  Launch the notebook environment from the root directory:
    ```bash
    jupyter notebook notebooks/online_retail_analysis.ipynb
    ```
3.  Execute the cells sequentially to reproduce the analytics pipeline.

### 2. Business Intelligence (Power BI)
1.  Download and install **Power BI Desktop**.
2.  Open the [dashboard.pbix](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/power_bi/dashboard.pbix) report file.
3.  To inspect or modify calculations, consult the DAX definitions file at [dax_measures.txt](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/power_bi/dax_measures.txt).

### 3. Reading In-Depth Documentation
Explore the `references/` directory for deep-dives into domain theory:
*   [customer_analytics_comprehensive_guide.md](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/references/customer_analytics_comprehensive_guide.md): Strategic guide on customer analytics methodologies.
*   [Predictive_Analytics_Complete_Notes.md](file:///e:/PROJECT/01_Data_Analytics/Customer%20Analytics/Online_Retail_II/references/Predictive_Analytics_Complete_Notes.md): Notes on customer lifetime value (CLV) and churn prediction models.

---
*Created under the Master Agent Data Analytics Pipeline framework.*
