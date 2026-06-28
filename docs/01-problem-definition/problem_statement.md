# Phase 01 — Problem Statement

## Business Question
> "Ai là khách hàng có giá trị nhất? Đâu là cơ hội tăng doanh thu? Sản phẩm và thị trường nào đang thúc đẩy tăng trưởng?"

## Dataset
- **Source**: Online Retail II (UCI ML Repository)
- **File**: `online_retail_II.xlsx`
- **Period**: 2009-12-01 to 2011-12-09
- **Sheets**: Year 2009-2010 | Year 2010-2011

## Analysis Scope
1. Revenue & Sales Trend (time series)
2. Customer Segmentation — RFM Analysis + K-Means Clustering
3. Product Performance — Top SKUs, Market Basket Analysis
4. Geographic Analysis — Country-level revenue breakdown
5. Cohort Retention Analysis — Monthly customer retention heatmap

## Key Metrics (KPIs)
| Metric | Definition | Why it matters |
|--------|-----------|---------------|
| Total Revenue | Quantity × Price | Business top-line |
| AOV | Revenue / Orders | Pricing health |
| Recency (R) | Days since last purchase | Churn signal |
| Frequency (F) | # of orders | Loyalty indicator |
| Monetary (M) | Total spend | Customer value |
| Retention Rate | % customers returning next month | Engagement health |

## Who Uses Results
- Business Stakeholder / Manager → Strategic decisions
- Marketing team → Targeting RFM segments
- Operations team → Inventory & supply planning

## Deadline
- Immediate (single analysis run)
